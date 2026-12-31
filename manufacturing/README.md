# 제조·스마트팩토리 데이터 흐름도 정리

2027-01-01

## 한눈에 보기

제조 데이터 아키텍처는 설비 신호를 공장 안에서 바로 쓰고, 맥락을 붙여 위로 올리고, 분석 결과를 다시 설비와 생산 계획으로 내려보내는 구조입니다. 광고가 많이·대략, 증권이 한 건씩·정확히, 의료가 누가 봐도 되는지가 중심이라면, 제조는 멈추지 않는 것과 결과가 다시 설비를 움직인다는 점이 설계의 중심에 옵니다.

데이터는 ISA-95 계층을 따라 올라갑니다. 센서와 PLC(레벨 0~2)가 만든 시계열 신호는 SCADA와 히스토리언에 쌓이고, MES(레벨 3)는 이를 작업지시·로트·검사 기록과 묶고, ERP(레벨 4)는 실적과 재고를 계획과 돈으로 바꿉니다. 요즘은 이 계층을 한 칸씩 거치지 않고 MQTT 브로커 하나에 모두 발행하는 통합 네임스페이스(UNS)로 잇는 공장이 늘고 있습니다.

| 지연 계층 | 대략의 목표 | 이 계층에 있는 것 |
| --- | --- | --- |
| 제어 | 밀리초 | PLC 제어 루프, 안전 인터록 |
| 감시 | 초 이하 | SCADA·HMI 화면, 설비 알람, 비전 검사 합격·불합격 판정 |
| 운영 | 분~교대 | MES 작업지시와 실적, OEE, SPC 관리도 |
| 계획 | 일~주 | ERP 생산계획과 자재 소요, 예지보전 모델 재학습 |

수치는 업계에서 흔히 쓰는 대략적인 범위이고 공장마다 다릅니다. ISA-95 표준 자체는 레벨별 시간 단위를 정하지 않습니다.

국내 중소 제조기업은 대부분 아직 데이터를 모으는 단계에 있습니다. 2021년 말 기준 보급된 스마트공장 3만 개 가운데 76.8%가 기초 단계, 고도화 2단계는 1.4%였고 ([뉴시스, 2023년 1월 23일](https://mobile.newsis.com/view/NISX20230118_0002163472)), 2025년 실태조사에서도 공장을 가진 중소·중견 제조기업 16만3273곳 중 19.5%만 스마트공장을 도입했습니다 ([디지털데일리, 2025년 4월 28일](https://www.ddaily.co.kr/page/view/2025042816294926205)). 중기부는 2026년 10월 2030년까지 5조 원 넘게 들여 중소 제조기업 AI 도입률을 1%에서 10%로 올리는 전략을 내놓았습니다 ([머니투데이방송, 2026년 10월 29일](https://news.mtn.co.kr/article/2026102910330530867)).

## 전체 흐름도

```mermaid
flowchart LR
    subgraph 수집
        SEN[센서·계측기<br/>레벨 0] --> PLC[PLC·DCS<br/>레벨 1~2]
        PLC --> SCADA[SCADA·HMI<br/>레벨 2]
        PLC -->|OPC UA·Modbus| EDGE[엣지 게이트웨이<br/>프로토콜 변환·버퍼]
        CAM[비전 카메라] --> EDGE
    end
    subgraph 저장
        EDGE -->|MQTT Sparkplug B| UNS((UNS<br/>MQTT 브로커))
        SCADA --> HIS[(히스토리언<br/>태그 시계열)]
        UNS --> HIS
        MESDB[(MES DB<br/>작업지시·로트·검사)]
        UNS --> LAKE[(데이터 레이크하우스)]
        HIS -->|복제| LAKE
        MESDB --> LAKE
    end
    subgraph 처리
        UNS --> ALM[스트림 처리<br/>알람·이상 감지]
        EDGE --> VIS[비전 검사 추론]
        HIS --> KPI[OEE·SPC 계산]
        MESDB --> KPI
        LAKE --> PDM[예지보전 모델 학습]
    end
    subgraph 서빙
        ALM --> OP[운전원 HMI·알람]
        VIS -->|합격·불합격| MESDB
        KPI --> DASH[MES 대시보드]
        PDM --> CMMS[정비 작업지시]
        LAKE --> TWIN[디지털 트윈]
        MESDB -->|실적·자재 소비| ERP[ERP]
        ERP -->|생산계획| MESDB
        MESDB -->|레시피·작업지시| PLC
    end
```

*제조 데이터 흐름 · 위로 올라가는 신호와 아래로 내려가는 지시*

위로 가는 갈래는 센서 신호가 엣지 게이트웨이와 UNS를 거쳐 히스토리언과 레이크하우스에 쌓이고, 알람·검사·효율 지표로 바뀌는 길입니다. 아래로 가는 갈래는 ERP의 생산계획이 MES 작업지시가 되고, 다시 PLC의 레시피와 설정값이 되는 길입니다. 이 되돌아오는 화살표가 광고·증권·의료에는 없는 제조만의 특징입니다.

## 1단계 수집: 설비 신호와 산업 프로토콜

수집의 핵심은 만든 회사도, 나온 시기도 다른 설비에서 신호를 끊김 없이, 뜻이 붙은 채로 꺼내는 것입니다. 한 공장 안에 수십 년 된 PLC와 최신 센서가 섞여 있고, 쓰는 프로토콜도 제각각입니다.

- **ISA-95 계층:** 레벨 0은 물리 공정, 레벨 1은 공정을 감지하고 움직이는 장치, 레벨 2는 PLC·DCS 같은 감시·제어 시스템, 레벨 3은 MES 같은 생산 운영 시스템, 레벨 4는 ERP 같은 경영 시스템입니다 ([Siemens, ISA-95 계층](https://www.siemens.com/en-us/technology/isa-95-framework-layers/)).
- **Modbus:** 1979년 Modicon이 만든 프로토콜로, 마스터가 묻고 슬레이브가 답합니다. 값은 1비트 코일과 16비트 레지스터의 번지로만 주고받고, Modbus TCP는 같은 프레임을 TCP/IP 패킷에 담습니다 ([Modbus.org](https://modbus.org/introduction-to-modbus)). 번지에는 뜻이 없어서 40001번이 어느 설비의 온도인지는 별도 문서로 알아야 합니다.
- **OPC UA:** 플랫폼과 상관없이 장치와 시스템이 안전하게 통신하도록 만든 표준입니다. 서버의 주소 공간을 노드와 참조로 표현해 값에 타입과 관계를 붙이고, 클라이언트-서버 구독 외에 MQTT 같은 메시징 위의 PubSub도 지원하며, 인증·암호화·무결성 검사를 표준 안에 갖췄습니다 ([OPC Foundation, OPC UA Part 1](https://reference.opcfoundation.org/specs/OPC-10000-1/4)).
- **MQTT와 Sparkplug B:** MQTT는 브로커를 가운데 둔 발행·구독 프로토콜이고, Sparkplug B는 그 위에 `spBv1.0/{group_id}/{message_type}/{edge_node_id}/{device_id}` 토픽 규칙과 Protocol Buffers 페이로드를 정합니다 ([FlowFuse, Sparkplug B](https://flowfuse.com/blog/2024/08/using-mqtt-sparkplugb-with-node-red/)). 장치는 접속할 때 NBIRTH·DBIRTH로 전체 지표를 알린 뒤 DDATA로 값을 보내고, 비정상으로 끊기면 MQTT 유언 메시지(LWT)를 바탕으로 한 NDEATH가 나가 받는 쪽이 장치 상태를 늘 압니다 ([HiveMQ, Sparkplug 세션 관리](https://hivemq.com/blog/mqtt-sparkplug-session-management-iiot)).
- **엣지 게이트웨이:** 공장 안에서 OPC UA·Modbus로 설비를 읽어 MQTT로 내보내고, 클라우드로 보내기 전에 현장에서 먼저 처리합니다. 예를 들어 AWS IoT SiteWise Edge 게이트웨이 하나는 최대 100개의 OPC UA 서버에 연결할 수 있습니다 ([AWS, IoT SiteWise](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/what-is-sitewise.html)).

| 컴포넌트 | 하는 일 | 예시 기술 |
| --- | --- | --- |
| 센서·계측기 | 온도·압력·진동·전류 측정 | 아날로그·디지털 입출력 |
| PLC·DCS | 신호를 읽어 제어 명령으로 바꿈 | 래더 로직, Modbus·OPC UA 서버 |
| SCADA·HMI | 여러 PLC 값을 모아 화면과 알람으로 보여 줌 | 태그 기반 감시 소프트웨어 |
| 비전 카메라 | 제품 표면·치수 영상 촬영 | 산업용 카메라, 엣지 GPU |
| 엣지 게이트웨이 | 프로토콜 변환, 설비 계층·단위 같은 맥락 부여, 끊김 대비 버퍼 | OPC UA·Modbus → MQTT Sparkplug B |

수집에서 가장 흔한 문제는 유실보다 맥락 없는 숫자입니다. 레지스터 값 712는 어느 라인, 어느 설비, 어떤 단위인지 붙여야 쓸 수 있어서, 엣지에서 설비 계층과 단위를 태그 이름과 메타데이터에 붙여 올립니다.

## 2단계 저장: 히스토리언, UNS, MES DB, 레이크하우스

저장은 성격이 다른 네 곳으로 나뉩니다. 히스토리언은 태그별 시계열을, UNS는 지금 상태를, MES DB는 작업지시·로트 같은 생산 기록을, 레이크하우스는 이 셋을 모아 오래 분석할 데이터를 담습니다.

- **히스토리언:** 태그(설비 신호 하나)마다 시간·값·품질을 쌓는 시계열 저장소입니다. 거의 바뀌지 않는 신호를 다 저장하면 낭비라서, 수집기 압축은 변화가 정해진 폭(데드밴드) 안이면 값을 버리고, 아카이브 압축은 점들을 잇는 선의 기울기에 데드밴드를 두어 필요한 점만 디스크에 씁니다. 저장된 값과 타임스탬프는 바꾸거나 보간하지 않습니다 ([GE Proficy Historian, 저장 방식](https://www.ge.com/digital/documentation/historian/version91/storage.html)). AVEVA PI도 같은 역할을 하는 예외(exception)·압축(compression) 필터를 두고, 설정에 따라 시스템 성능이 크게 달라집니다 ([AVEVA, Exception과 Compression](https://www.aveva.com/en/perspectives/presentations/2023/exception--compression--and-their-impacts-on-aveva--pi-system--performance/)).
- **UNS(통합 네임스페이스):** 모든 시스템이 브로커 하나에 맥락이 붙은 데이터를 발행하고 필요한 것을 구독하는 허브-스포크 구조로, 사업의 현재 상태와 이벤트에 대한 단일 진실 공급원 역할을 합니다. 값이 바뀔 때만 보내고(report by exception), retained 메시지 덕분에 새로 붙은 소비자도 최신 값을 바로 봅니다. 토픽 계층은 ISA-95 같은 구조로 시작하길 권합니다 ([HiveMQ, UNS 아키텍처](https://hivemq.com/blog/foundations-of-unified-namespace-architecture-iiot)). 보통 `회사/공장/구역/라인/설비/신호` 순서로 짓습니다.
- **MES DB:** 작업지시, 로트·시리얼, 공정별 실적, 검사 결과를 관계형 DB에 트랜잭션으로 둡니다. 레벨 3은 사람·설비·자재를 조정해 제품을 만드는 흐름이라 ([Siemens](https://www.siemens.com/en-us/technology/isa-95-framework-layers/)), 어떤 로트에 어떤 원자재·설비·조건이 쓰였는지 거슬러 찾는 추적의 기준 기록이 여기 있습니다.
- **레이크하우스:** 히스토리언·MES·ERP와 검사 영상을 모아 장기 분석과 모델 학습에 씁니다. AWS IoT SiteWise는 실시간용 hot, 분석용 warm, S3 기반 cold 세 계층을 두고, 보존 정책에 따라 오래된 데이터를 아래 계층으로 옮깁니다 ([AWS, IoT SiteWise](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/what-is-sitewise.html)).

| 저장소 | 담는 것 | 모양 | 보관 |
| --- | --- | --- | --- |
| 히스토리언 | 센서·설비 태그 값 | 태그 × 시간 시계열, 압축 저장 | 수년, 공장 정책 |
| UNS(MQTT 브로커) | 태그·설비의 최신 값과 상태 | 계층형 토픽 + retained 메시지 | 최신 값 위주, 이력은 구독자가 남김 |
| MES DB | 작업지시, 로트, 실적, 검사 | 정규화된 관계형 테이블 | 제품 추적·보증에 필요한 기간 |
| 레이크하우스 | 위 전부 + 영상·정비 이력 | 열 지향 파일, 계층형 스토리지 | 장기, hot에서 cold로 이동 |

광고 로그가 이벤트 한 건씩 쌓인다면, 제조 신호는 같은 태그가 끊임없이 값을 내는 연속 신호입니다. 그래서 바뀐 것만 남기는 압축이 저장 설계의 기본이고, 이 점이 한 건도 버리지 않는 증권 틱 저장소와 가장 다릅니다.

## 3단계 처리: 알람, 품질, 설비 효율

처리의 핵심은 연속 신호를 사람이나 설비가 행동할 수 있는 판정으로 바꾸는 것입니다. 이상하면 알람을, 불량이면 불합격을, 효율이 떨어지면 어느 손실인지를 내야 합니다.

- **스트림 처리와 알람:** UNS나 엣지에서 들어오는 값을 상하한·변화율 규칙으로 바로 판정합니다. 알람이 너무 많으면 운전원이 무시하게 되므로 우선순위와 억제 규칙을 함께 둡니다.
- **SPC(통계적 공정 관리):** 슈하트 관리도는 표본 평균을 중심선과 ±3σ 관리한계 위에 그리고, 한 점이 3σ를 넘거나 8점이 연속으로 중심선 한쪽에 있는 것 같은 Western Electric 규칙으로 공정 변화를 잡습니다. 규칙을 더하면 오경보도 늘어, 3σ만 쓸 때 평균 371점에 한 번이던 오경보가 약 92점에 한 번이 됩니다 ([NIST, 관리도](https://itl.nist.gov/div898/handbook/pmc/section3/pmc32.htm)).
- **OEE(설비 종합 효율):** 가용성(실가동 시간 / 계획 시간) × 성능(실제 속도 / 계획 속도) × 품질(양품 수 / 전체 생산 수)입니다. 85%면 좋은 수준으로 보고, 그러려면 세 요소가 각각 약 95%를 넘어야 합니다 ([Fluke, OEE](https://www.fluke.com/en-us/learn/blog/predictive-maintenance/oee)). 가동·정지 신호는 설비에서, 생산 수량은 PLC 카운터에서, 양품 수는 검사에서 와서 MES가 세 출처를 합쳐야 계산할 수 있습니다.
- **예지보전:** 진동·전류·온도 시계열에서 고장 징후를 미리 찾습니다. 모델은 레이크하우스의 몇 달치 데이터와 정비 이력으로 학습하고, 추론은 엣지나 스트림에서 돌립니다.
- **비전 검사:** 카메라 영상을 엣지에서 추론해 라인 속도에 맞춰 합격·불합격을 내고, 결과는 MES의 로트·시리얼에 붙입니다. 2026년 1월 WEF 등대공장에서 미슐랭 선양 공장은 AI·머신비전·빅데이터로 불량률을 36% 줄였고, 포레시아 연청 공장은 머신러닝·생성형 AI 품질관리로 고객 불만을 94% 줄였습니다 ([WEF, 2026년 1월](https://www.weforum.org/press/2026/01/global-lighthouse-network-recognizes-23-new-sites-launches-ai-platform-for-industrial-transformation/)).

| 처리 | 입력 → 출력 | 주기 | 틀리면 생기는 일 |
| --- | --- | --- | --- |
| 알람 | 태그 값 → 알람 이벤트 | 초 | 설비 손상·사고, 또는 알람 피로 |
| 비전 검사 | 영상 → 합격·불합격 | 제품마다 | 불량 유출, 또는 양품 폐기 |
| SPC | 측정값 → 관리 이탈 신호 | 표본마다 | 공정 변화를 놓치거나 오경보 |
| OEE | 가동 신호·수량·양품 수 → 효율 % | 교대·일 | 개선 우선순위를 잘못 잡음 |
| 예지보전 | 진동·전류 시계열 → 고장 위험 점수 | 학습은 주·월, 추론은 분 | 돌발 정지, 또는 불필요한 정비 |

처리는 엣지와 중앙으로 갈립니다. 즉시 판정해야 하는 알람과 비전 검사는 공장 안에서, 몇 달치 데이터가 필요한 모델 학습은 중앙에서 합니다. 광고처럼 실시간과 배치가 함께 있지만, 실시간 쪽이 네트워크가 끊겨도 돌아가야 해서 현장에 있다는 점이 다릅니다.

## 4단계 서빙: 현장 화면, MES, 디지털 트윈, ERP, 설비로 되돌림

제조 서빙의 특징은 결과가 화면에서 끝나지 않고 다시 설비와 계획을 바꾼다는 점입니다. 운전원은 초 단위로, 관리자는 교대 단위로, ERP는 일 단위로 결과를 받고, 그 끝에 PLC가 새 작업지시와 레시피를 받습니다.

- **운전원 HMI·알람:** 설비 상태와 알람을 초 단위로 보여 줍니다. 누가 언제 알람을 확인했는지도 기록으로 남깁니다.
- **MES 대시보드:** 라인별 OEE, 계획 대비 실적, 불량 유형을 분·교대 단위로 보여 주고, 불량이 나오면 로트를 따라 원자재·설비·조건을 거슬러 찾습니다.
- **정비:** 예지보전 점수가 기준을 넘으면 정비 관리 시스템(CMMS)에 작업지시를 만들어, 생산이 멈추기 전에 계획 정비로 돌립니다.
- **디지털 트윈:** 실제 데이터로 상태를 맞춘 가상 모델에서 조건 변경을 먼저 시험합니다. ISO 23247은 사람·설비·자재 같은 관측 가능한 제조 요소의 디지털 트윈을 위한 참조 아키텍처를 정하고, ISO/IEC 30141 IoT 참조 아키텍처를 바탕으로 합니다 ([BSI, ISO 23247-2](https://knowledge.bsigroup.com/products/automation-systems-and-integration-digital-twin-framework-for-manufacturing-reference-architecture/standard)).
- **ERP:** MES는 생산 실적·자재 소비·재고를 ERP로 올리고, ERP는 생산계획을 MES로 내려 작업지시가 됩니다. 레벨 3과 4 사이의 이 교환이 ISA-95가 다루는 중심 주제입니다.
- **설비로 되돌림:** MES가 레시피와 설정값을 PLC로 내립니다. 모델이 설정값을 스스로 바꾸는 완전 자동 루프는 위험해서, 보통 사람의 승인을 거치거나 정해진 상하한 안에서만 허용합니다.
- **국내 사례:** LS일렉트릭 청주 공장은 2021년 9월 포스코(2019년)에 이어 국내 두 번째 WEF 등대공장이 됐습니다. IoT 기반 자동 모델 체인지, 머신러닝 소음·진동 검사, 협력사 원자재·생산·품질 데이터의 실시간 공유, 자체 에너지 관리 솔루션(EMS)을 인정받았습니다 ([아시아경제, 2021년 9월 29일](https://view.asiae.co.kr/en/article/2021092909432318073)).

| 소비자 | 필요한 속도 | 받는 데이터 | 통제 |
| --- | --- | --- | --- |
| 운전원 | 초 | 알람, 설비 상태 | 알람 우선순위, HMI 권한 |
| 생산·품질 관리자 | 분~교대 | OEE, 실적, 불량, 로트 추적 | MES 권한 |
| 정비팀 | 시간~일 | 고장 위험, 정비 작업지시 | CMMS 승인 |
| 기획·경영 | 일~주 | 실적, 재고, 원가 | ERP 권한 |
| 설비(PLC) | 작업 단위 | 레시피, 작업지시 | 변경 승인, 상하한 |

마지막 줄의 소비자가 사람이 아니라 설비라는 점이 핵심입니다. 그래서 서빙 설계는 누가 보느냐보다, 무엇을 설비에 내려도 되는지와 누가 그것을 승인하는지를 먼저 정합니다.

## IT/OT 융합과 보안: 퍼듀 모델

제조 보안은 정보 유출보다 설비가 멈추거나 잘못 움직이는 것을 먼저 막는 일입니다. 그래서 공장 네트워크를 층으로 나누고, 층 사이 통로를 좁힙니다.

| 레벨 | 영역 | 들어 있는 것 |
| --- | --- | --- |
| 0 | 물리 공정 | 센서, 액추에이터, 현장 기기 |
| 1 | 기본 제어 | PLC, 컨트롤러 |
| 2 | 감시 제어 | SCADA, HMI |
| 3 | 생산 운영 | MES, 히스토리언 |
| 3.5 | 산업용 DMZ | 방화벽 두 개 사이의 복제 히스토리언, 점프 서버 |
| 4~5 | 기업 IT | 업무 시스템, ERP, 인터넷 연결 |

- **DMZ 규칙:** IT 경계와 OT 경계에 방화벽을 하나씩 두고, DMZ 호스트가 OT 쪽으로 먼저 연결을 열지 못하게 합니다. 외부 업체의 원격 접속은 DMZ의 점프 서버에서 끝나고, 히스토리언 복제에는 한 방향으로만 흐르는 데이터 다이오드를 씁니다 ([Fortinet, 퍼듀 모델](https://www.fortinet.com/resources/cyberglossary/purdue-model)).
- **표준:** 퍼듀 구조는 산업 제어 보안 표준인 IEC 62443, NIST SP 800-82와 맞물려 쓰입니다 ([Fortinet](https://www.fortinet.com/resources/cyberglossary/purdue-model)).
- **오래된 프로토콜:** Modbus 같은 프로토콜은 인증이나 암호화를 따로 두지 않아, 네트워크를 나누는 것이 사실상 유일한 보호 수단인 경우가 많습니다. OPC UA와 TLS 위의 MQTT는 인증과 암호화를 갖추고 있습니다.

IT/OT 융합은 이 층 구조와 부딪힙니다. UNS와 클라우드 분석은 데이터를 바로 위로 보내고 싶고, 퍼듀 모델은 층마다 막습니다. 그래서 OT 쪽 엣지 게이트웨이가 바깥으로만 연결을 열어 브로커에 발행하고, 바깥에서 공장 안으로 들어오는 연결은 열지 않는 구성이 흔합니다.

## 광고·증권·의료와 무엇이 다른가

가장 큰 차이는 데이터가 물리 세계에서 나오고, 처리 결과가 다시 물리 세계를 움직인다는 점입니다. 세 도메인에서는 데이터가 사람의 판단으로 끝나지만, 제조에서는 설비가 마지막 소비자이고, 그래서 보안도 기밀성보다 멈추지 않는 것을 먼저 봅니다.

| 관점 | 광고 | 증권 | 의료 | 제조 |
| --- | --- | --- | --- | --- |
| 핵심 단위 | 노출·클릭 이벤트 | 주문·체결 한 건 | 환자 한 명의 진료 기록 | 설비 태그의 연속 신호와 로트 |
| 정확성 | 근사 집계 허용 | 누락·중복 불가 | 누락 불가, 환자 불일치는 사고 | 신호는 압축 허용, 로트 추적은 누락 불가 |
| 표준 | 회사마다 자체 스키마 | FIX, 거래소 규격 | HL7 v2, FHIR, DICOM | ISA-95, OPC UA, MQTT Sparkplug B |
| 지연 계층 | 입찰 밀리초, 집계는 배치 | 마이크로초 매칭부터 결제까지 | 진료 화면은 초, 청구는 월 | 제어 밀리초, MES 분, ERP 일 |
| 데이터 모양 | 추가만 되는 로그 | 원장 상태 + 체결 이벤트 | 구조화 기록 + 자유 서술 + 영상 | 시계열 신호 + 생산 기록 + 검사 영상 |
| 대표 저장소 | HDFS, Hive, Presto | 원장 RDBMS, kdb+ | EMR RDBMS, PACS·VNA, CDW, OMOP | 히스토리언, MQTT 브로커(UNS), MES DB, 레이크하우스 |
| 보안의 우선 | 사용자 식별자 보호 | 금융 규제, 부정거래 방지 | 민감정보, 가명처리 | 가용성, 네트워크 분리(퍼듀) |
| 결과가 가는 곳 | 광고주 리포트, 입찰 | 고객 화면, 청산·결제 | 의사, 심평원, 연구자, 환자 | 사람, 그리고 다시 설비 |

네 도메인 모두 운영 시스템(광고 서버, 원장, EMR, MES)과 분석 시스템(Hive, HDB, CDW, 레이크하우스)을 나누고 운영 쪽 데이터를 분석 쪽으로 옮깁니다. 증권의 틱 저장소와 제조의 히스토리언은 둘 다 시간 순 시계열이지만, 틱은 한 건도 버리지 않고 히스토리언은 바뀐 것만 남깁니다.

## 셀프 체크 퀴즈

답을 먼저 떠올린 뒤 펼쳐 보세요.

<details>
<summary>1. ISA-95 레벨 2, 3, 4의 대표 시스템은?</summary>

레벨 2는 PLC·DCS 같은 감시·제어 시스템, 레벨 3은 MES 같은 생산 운영 시스템, 레벨 4는 ERP 같은 경영 시스템입니다.
</details>

<details>
<summary>2. Modbus와 OPC UA의 가장 큰 차이는?</summary>

Modbus는 코일·레지스터 번지로 값만 주고받아 뜻을 따로 알아야 하고, OPC UA는 노드와 참조로 값에 타입과 관계를 붙이며 인증·암호화를 표준에 담았습니다.
</details>

<details>
<summary>3. Sparkplug B에서 장치가 갑자기 끊기면 받는 쪽은 어떻게 알까요?</summary>

접속 때 등록해 둔 MQTT 유언 메시지(LWT)를 바탕으로 NDEATH가 발행되어, 구독자는 그 노드의 값을 더 믿지 않습니다. 다시 접속하면 NBIRTH로 전체 지표를 다시 알립니다.
</details>

<details>
<summary>4. UNS는 시스템끼리 직접 잇는 점대점 연동과 무엇이 다른가요?</summary>

모든 시스템이 브로커 하나에 발행하고 구독하는 허브-스포크 구조라, 새 시스템은 연동을 하나씩 만들지 않고 브로커에만 붙으면 됩니다. retained 메시지로 붙자마자 최신 상태를 봅니다.
</details>

<details>
<summary>5. 히스토리언이 모든 값을 저장하지 않는 방법과, 증권 틱 저장소와 다른 점은?</summary>

변화가 데드밴드 안이면 값을 버리는 수집기 압축과, 선의 기울기 기준으로 필요한 점만 쓰는 아카이브 압축을 씁니다. 틱 저장소는 체결 한 건도 버리면 안 되지만, 히스토리언은 바뀐 것만 남깁니다.
</details>

<details>
<summary>6. 가용성 90%, 성능 95%, 품질 99%인 설비의 OEE는?</summary>

0.90 × 0.95 × 0.99 = 약 84.6%입니다. 좋은 수준으로 보는 85%에 조금 못 미치고, 가용성이 가장 큰 손실입니다.
</details>

<details>
<summary>7. SPC 관리도에 Western Electric 규칙을 더하면 무엇을 얻고 무엇을 잃나요?</summary>

작은 공정 변화를 더 빨리 잡지만, 오경보가 평균 371점에 한 번에서 약 92점에 한 번으로 늘어납니다.
</details>

<details>
<summary>8. 퍼듀 모델의 산업용 DMZ(레벨 3.5)에서 지키는 규칙 두 가지는?</summary>

DMZ 호스트가 OT 쪽으로 먼저 연결을 열지 못하게 하고, 원격 접속은 DMZ의 점프 서버에서 끝냅니다. 히스토리언 복제에는 한 방향 데이터 다이오드를 쓰기도 합니다.
</details>

## 출처

- [Siemens, ISA-95 계층](https://www.siemens.com/en-us/technology/isa-95-framework-layers/)
- [Modbus.org, Modbus 소개](https://modbus.org/introduction-to-modbus)
- [OPC Foundation, OPC UA Part 1 개요](https://reference.opcfoundation.org/specs/OPC-10000-1/4)
- [FlowFuse, MQTT Sparkplug B](https://flowfuse.com/blog/2024/08/using-mqtt-sparkplugb-with-node-red/)
- [HiveMQ, Sparkplug 세션 관리](https://hivemq.com/blog/mqtt-sparkplug-session-management-iiot)
- [HiveMQ, UNS 아키텍처의 기초](https://hivemq.com/blog/foundations-of-unified-namespace-architecture-iiot)
- [GE Proficy Historian, 저장 방식](https://www.ge.com/digital/documentation/historian/version91/storage.html)
- [AVEVA, PI System의 Exception과 Compression](https://www.aveva.com/en/perspectives/presentations/2023/exception--compression--and-their-impacts-on-aveva--pi-system--performance/)
- [AWS, IoT SiteWise 개요](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/what-is-sitewise.html)
- [NIST, 슈하트 관리도와 Western Electric 규칙](https://itl.nist.gov/div898/handbook/pmc/section3/pmc32.htm)
- [Fluke, OEE 계산과 기준](https://www.fluke.com/en-us/learn/blog/predictive-maintenance/oee)
- [BSI, ISO 23247-2 디지털 트윈 참조 아키텍처](https://knowledge.bsigroup.com/products/automation-systems-and-integration-digital-twin-framework-for-manufacturing-reference-architecture/standard)
- [Fortinet, 퍼듀 모델](https://www.fortinet.com/resources/cyberglossary/purdue-model)
- [WEF, 등대공장 23곳 신규 선정 (2026년 1월)](https://www.weforum.org/press/2026/01/global-lighthouse-network-recognizes-23-new-sites-launches-ai-platform-for-industrial-transformation/)
- [아시아경제, LS일렉트릭 청주 등대공장 선정 (2021년 9월 29일)](https://view.asiae.co.kr/en/article/2021092909432318073)
- [뉴시스, 스마트공장 3만 개와 고도화 1.4% (2023년 1월 23일)](https://mobile.newsis.com/view/NISX20230118_0002163472)
- [디지털데일리, 스마트공장 도입 19.5% (2025년 4월 28일)](https://www.ddaily.co.kr/page/view/2025042816294926205)
- [머니투데이방송, 중소제조 피지컬 AI 확산 전략 (2026년 10월 29일)](https://news.mtn.co.kr/article/2026102910330530867)
