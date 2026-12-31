# 증권 데이터 흐름도 정리

2026-12-31

## 한눈에 보기

증권 데이터 아키텍처는 주문 한 건을 빠르게, 틀림없이, 나중에 증명할 수 있게 처리하는 구조입니다. 광고가 대량의 이벤트를 대략 집계하는 데 무게를 둔다면, 증권은 이벤트 하나하나가 돈이자 법적 기록입니다.

데이터는 두 갈래로 흐릅니다. 시세(market data)는 거래소에서 고객 쪽으로 한 방향으로 대량 흐르고, 주문과 체결(order flow)은 고객에서 거래소로 갔다가 체결 통보로 돌아와 원장에 남습니다.

| 지연 계층 | 대략의 목표 | 이 계층에 있는 것 |
|---|---|---|
| 초저지연 | 마이크로초 | 거래소 매칭 엔진 (KRX EXTURE+ 평균 30~50μs, [KRX](https://global.krx.co.kr/contents/GLB/04/0402/0402020000/GLB0402020000.jsp)), 고빈도 매매 |
| 실시간 | 밀리초~초 | 사전 리스크 체크, 주문 접수와 체결 통보, MTS/HTS 시세 푸시, 실시간 증거금 |
| 준실시간 | 초~분 | 이상거래 감시, 장중 포지션·손익 집계, 분봉 생성 |
| 배치 | 시간~일 | 청산·결제(국내 주식 T+2), 규제 보고, 일별 틱 적재, 백테스트, VaR |

초저지연 외 계층의 수치는 업계에서 흔히 쓰는 대략적인 범위이고, 회사마다 다릅니다.

## 전체 흐름도

```mermaid
flowchart LR
    subgraph 시세
        EX1[거래소 시세 피드] --> FH[피드 핸들러]
        FH --> BUS[메시지 버스]
        BUS --> TP[티커플랜트 로그]
        TP --> RDB[(장중 메모리 DB)]
        BUS --> MKT[시세 가공<br/>호가창·분봉]
        MKT --> PUSH[소켓 서빙]
        PUSH --> CL1[MTS/HTS 고객]
    end
    subgraph 주문
        CL2[MTS/HTS/WTS·FIX 주문] --> GW[채널계·주문 게이트웨이]
        GW --> RISK[사전 리스크 체크]
        RISK --> OMS[OMS/EMS]
        OMS --> FEP[대외계 FEP]
        FEP --> ME[거래소 매칭 엔진]
    end
    subgraph 체결
        ME --> EXEC[체결 통보]
        EXEC --> LEDGER[(원장 DB)]
        LEDGER --> POS[포지션·손익 엔진]
        POS --> CL3[고객 잔고·체결 조회]
        EXEC --> SURV[감시 엔진]
    end
    subgraph 배치
        RDB -->|장 마감| HDB[(과거 틱 저장소 HDB·레이크)]
        LEDGER --> CS[청산·결제 배치]
        LEDGER --> RB[리스크 배치 VaR]
        LEDGER --> REG[(규제 보관소 WORM)]
    end
```

*증권 데이터 흐름 · 시세·주문·체결 3갈래와 배치*

시세는 거래소에서 고객까지 한 방향으로 가고, 주문은 고객에서 거래소로 거꾸로 가며, 체결은 원장을 거쳐 고객에게 돌아옵니다. 장이 끝나면 하루치 틱과 원장 데이터가 배치 계층으로 넘어갑니다.

## 1단계 수집: 시세 피드와 주문 유입

수집은 방향이 반대인 두 흐름입니다. 시세는 거래소에서 들어오고, 주문은 고객에게서 들어옵니다.

- **시세:** 한국거래소 시세는 코스콤이 운영하는 서비스로 증권사와 정보벤더에 배포되고, 호가·체결은 실시간으로, 종가 같은 일별 정보는 배치로 나갑니다. 직접 받거나 벤더를 거쳐 받습니다 ([KRX Data](https://data.krx.co.kr/contents/RDC/DATAINFO/sub/realtime.jsp)). 증권사는 대외계(FEP)로 거래소와 연결해 시세를 받습니다 ([AWS 기술 블로그](https://aws.amazon.com/ko/blogs/tech/aws-mts-scalability-mobile-trading-system)).
- **주문 단위 시세:** 미국 Nasdaq TotalView-ITCH는 주문 추가·체결·취소·정정 메시지를 하나씩 보내 호가창 전체를 재구성하게 하고, 메시지마다 나노초 타임스탬프가 붙습니다 ([Databento](https://databento.com/docs/venues-and-datasets/xnas-itch.md)).
- **주문:** MTS·HTS·WTS 주문은 채널계로 모여 주문가능금액과 증거금을 확인한 뒤 거래소로 갑니다 ([AWS 기술 블로그](https://aws.amazon.com/ko/blogs/tech/aws-mts-scalability-mobile-trading-system)). 기관·알고리즘 주문은 보통 FIX로 들어와 NewOrderSingle(35=D)로 주문하고 Execution Report(35=8)로 접수·체결·취소를 돌려받습니다 ([Cboe FIX 명세](https://www.cboe.com/document/tech-spec/content/technical-specifications/cboe-titanium-cboe-futures-exchange-fix-specification/fix-messages/order-protocol---cfe-to-tph/execution-report)).

| 컴포넌트 | 하는 일 | 예시 기술 |
|---|---|---|
| 피드 핸들러 | 거래소 원시 패킷을 내부 포맷으로 정규화, 순번 끊김 감지와 재요청 | C++·Java, 멀티캐스트 수신 |
| 대외계(FEP) | 거래소·코스콤 회선 연결, 주문 송신과 체결 수신 | 전용선, FIX/FAST |
| 채널계·주문 게이트웨이 | MTS/HTS 접속 통합, 주문 접수와 순번 부여 | MCI, 로드밸런서 |
| 메시지 버스 | 시세·체결 이벤트를 여러 소비자에게 분배 | Kafka, 저지연 메시징 |

시세와 체결은 유실을 대하는 방식이 다릅니다. 토스증권 미국 옵션 파이프라인에서는 호가가 데이터의 약 95%이고, 장중에는 속도를 위해 Kafka ack=0으로 보내되 체결은 ack=all로 한 번 더 보내 복구용으로 남깁니다 ([AWS 기술 블로그, 토스증권 사례](https://aws.amazon.com/ko/blogs/tech/toss-securities-nasdaq-options-realtime-pipeline)). 호가는 최신 값으로 덮어써도 되지만, 체결은 빠짐없이 순서대로 있어야 합니다.

## 2단계 저장: 원장과 틱 저장소

저장의 중심은 성격이 정반대인 두 곳입니다. 원장은 지금의 상태를 틀림없이 담고, 틱 저장소는 지나간 시장을 빠짐없이 담아 빨리 꺼내 쓰게 합니다.

- **원장(계정계):** 계좌, 입출금, 주문, 체결, 잔고, 신용을 다루는 기준 기록입니다. 체결 한 건이 주문 상태, 잔고, 예수금을 한 트랜잭션으로 함께 바꿔야 하므로 보통 관계형 DB에 둡니다. 틀린 기록은 지우지 않고 반대 거래를 더해 고치는 방식이 일반적이라 이력이 그대로 남습니다.
- **틱 저장소:** kdb+ 구조가 대표적입니다. 피드 핸들러가 넣은 데이터를 티커플랜트가 로그에 먼저 쓰고 구독자에게 다시 뿌리며, RDB는 당일 데이터를 메모리에 두고, 장 마감 때 날짜별로 나뉜 HDB(컬럼마다 파일 하나)로 옮깁니다. 게이트웨이는 실시간과 과거 데이터를 한 쿼리로 합쳐 줍니다 ([KX 문서](https://code.kx.com/q/architecture)).

| 저장소 | 담는 데이터 | 특성 | 예시 기술 |
|---|---|---|---|
| 원장 DB | 계좌, 잔고, 주문, 체결 | 강한 일관성, 감사 이력 | Oracle, PostgreSQL 같은 RDBMS |
| 티커플랜트 로그 | 당일 받은 메시지 전부 | 재시작하면 다시 재생해 복구 | kdb+ tick 로그, Kafka 토픽 |
| 장중 메모리 DB | 당일 틱, 최신 호가 | 장중 빠른 조회 | kdb+ RDB, Redis |
| 과거 틱 저장소 | 과거 틱과 호가 | 날짜 파티션, 컬럼형 | kdb+ HDB, Parquet·Iceberg 레이크 |
| 규제 보관소 | 주문, 체결, 통신 기록 | 수정 불가, 장기 보관 | WORM 스토리지 |

광고 도메인의 HDFS·Hive 레이크는 이 표에서 과거 틱 저장소 자리와 비슷하고, 원장에 해당하는 것은 광고에서는 과금 정산 DB 정도입니다.

## 3단계 처리: 리스크, 체결, 사후 처리

처리는 주문 경로 안에서 기다리게 하는 동기 처리와, 그 옆에서 따라가는 비동기 처리로 나뉩니다. 주문 경로 안에 넣는 단계가 늘수록 주문이 느려지므로, 꼭 막아야 하는 검사만 그 안에 둡니다.

1. **사전 리스크 체크(주문 경로 안):** 미국 SEC Rule 15c3-5는 신용·자본 한도를 넘는 주문, 가격·수량이 비정상인 주문, 중복으로 보이는 주문을 거래소에 닿기 전에 자동으로 막도록 요구합니다. 보낸 뒤 쫓아가 취소하는 방식은 인정되지 않습니다 ([SEC FAQ](https://www.sec.gov/files/faq-15c-5-risk-management-controls-bd.htm)).
2. **매칭·체결(거래소):** KRX EXTURE+는 메모리 기반 호가창으로 평균 30~50μs, 초당 10만 건 이상을 처리하고 단일가 매매와 접속 매매를 지원합니다 ([KRX](https://global.krx.co.kr/contents/GLB/04/0402/0402020000/GLB0402020000.jsp)).
3. **체결 반영(실시간):** 체결 통보가 오면 원장의 주문 상태, 잔고, 예수금을 갱신하고 평가손익과 증거금을 다시 계산합니다.
4. **감시(준실시간):** 한국거래소는 2026년 2월부터 온라인 게시글, 스팸문자, 유튜브, 주가 데이터를 학습한 AI로 이상거래 의심 종목에 점수를 매겨 적출합니다 ([금융위원회](https://fsc.go.kr/po010101/86186)).
5. **청산·결제(배치):** 국내 주식은 T+2 결제이고, 거래소와 예탁결제원이 2026년 11월 T+1 단축 로드맵 초안을 냈으며 2028년 시행이 목표입니다 ([서울신문](https://m.seoul.co.kr/news/economy/2026/11/02/20261102500159)).

| 컴포넌트 | 하는 일 | 지연 계층 |
|---|---|---|
| 사전 리스크 엔진 | 한도, 증거금, 이상 주문 차단 | 실시간, 주문 경로 안 |
| OMS/EMS | 주문 상태 관리, 분할 주문과 라우팅 | 실시간 |
| 거래소 매칭 엔진 | 호가창에서 매수와 매도를 맞춰 체결 | 초저지연 |
| 포지션·손익 엔진 | 체결 반영, 실시간 평가손익과 증거금 | 실시간 |
| 시세 가공 | 호가창 재구성, 분봉·일봉, 지표 계산 | 실시간~준실시간 |
| 감시 엔진 | 시세조종, 통정매매 같은 패턴 탐지 | 준실시간 |
| 청산·결제 배치 | 차감 결제 금액 계산, 예탁결제원과 정산 | 배치 |
| 리스크 배치 | VaR, 스트레스 테스트 | 배치 |

## 4단계 서빙: 실시간 시세, 조회, 분석

서빙에서 가장 어려운 일은 개장 직후처럼 접속이 한꺼번에 몰리는 순간에 시세를 끊김 없이 밀어 주는 것입니다. 국내 증권사는 개장 직후 접속 지연과 IPO 같은 대형 이벤트를 확장성의 핵심 과제로 꼽습니다 ([AWS 기술 블로그](https://aws.amazon.com/ko/blogs/tech/aws-mts-scalability-mobile-trading-system)).

- **실시간 시세:** 토스증권은 시세 수신 서비스와 소켓 서빙 서비스를 나눠 따로 확장하고, 종목마다 초당 보내는 갱신 횟수를 제한해 폭주를 막습니다 (예시 코드 기준 옵션 1개당 초당 3회). 장 시작 때 초당 200만~300만 건의 이벤트가 들어옵니다 ([AWS 기술 블로그, 토스증권 사례](https://aws.amazon.com/ko/blogs/tech/toss-securities-nasdaq-options-realtime-pipeline)).
- **조회:** 잔고와 체결 내역은 원장이나 그 읽기 전용 복제본에서 꺼내 줍니다.
- **분석:** 백테스트, 리서치, 규제 보고는 과거 틱 저장소와 레이크에서 돌립니다.

| 소비자 | 받는 데이터 | 방식 | 지연 |
|---|---|---|---|
| MTS/HTS 고객 | 호가, 체결, 차트 | WebSocket이나 전용 소켓 푸시, 관심 종목만 구독 | 밀리초~초 |
| 고객 | 잔고, 체결 내역 | API 조회 | 초 |
| 알고리즘·퀀트 | 실시간 시세, 과거 틱 | 시세 구독, HDB 쿼리 | 실시간~분 |
| 리스크·컴플라이언스 | 포지션, 주문 이력 | 대시보드, 리포트 | 분~일 |
| 감독기관 | 규제 보고 | 정해진 서식의 파일 | 일 |

## 광고 도메인과 무엇이 다른가

가장 큰 차이는 "많이, 대략"과 "한 건씩, 정확히"입니다. 광고에서는 클릭 몇 건이 늦거나 빠져도 재집계로 보정하지만, 증권에서는 체결 한 건이 빠지면 고객의 돈과 법적 기록이 틀어집니다.

| 관점 | 광고 | 증권 |
|---|---|---|
| 핵심 단위 | 노출·클릭 이벤트, 한 건의 가치가 작음 | 주문·체결 한 건, 곧 돈이자 기록 |
| 정확성 | 샘플링, 근사 집계, 늦게 온 로그 허용 | 누락·중복이 있으면 안 됨, 순서 보장 |
| 데이터 모양 | 추가만 되는 로그, 스키마가 유연함 | 상태(잔고)와 이벤트(체결)를 함께, 스키마가 엄격함 |
| 시간 패턴 | 하루 내내 비교적 고르게 | 장 시작과 마감에 몰리고, 장 밖에는 배치 |
| 장애 대응 | 일부 유실은 다시 집계해 보정 | 순번 끊김은 재요청, 로그 재생으로 복구 |
| 감사·규제 | 과금 검증 정도 | 사전 리스크 통제, 주문 이력 보관, 시장 감시, 규제 보고 |
| 대표 저장소 | HDFS, Hive, Presto | 원장 RDBMS, kdb+ 같은 시계열 DB |

공통점도 있습니다. 둘 다 대량 이벤트를 메시지 버스로 받아 실시간 계층과 배치 계층으로 나누고, 과거 데이터는 날짜 파티션의 컬럼형 저장소에 쌓습니다.

## 셀프 체크 퀴즈

답을 먼저 떠올린 뒤 펼쳐 보세요.

<details>
<summary>1. 호가 데이터와 체결 데이터는 유실됐을 때 대응이 어떻게 다른가요?</summary>

호가는 최신 값으로 덮어써도 되지만, 체결은 빠짐없이 순서대로 복구해야 합니다. 그래서 토스증권은 장중 호가는 빠른 전송을, 체결은 복구용 보관을 따로 둡니다.
</details>

<details>
<summary>2. 사전 리스크 체크를 주문을 거래소에 보낸 뒤에 하면 안 되는 이유는?</summary>

SEC 15c3-5는 한도와 이상 주문을 거래소에 닿기 전에 자동으로 막도록 요구합니다. 보낸 뒤 쫓아가 취소하는 방식은 인정되지 않습니다.
</details>

<details>
<summary>3. kdb+ tick에서 티커플랜트 로그는 무슨 역할을 하나요?</summary>

들어온 메시지를 먼저 기록해 두었다가, RDB 같은 프로세스가 다시 시작하면 로그를 재생해 당일 상태를 복구합니다.
</details>

<details>
<summary>4. RDB와 HDB는 어떻게 다르고, 언제 데이터가 넘어가나요?</summary>

RDB는 당일 데이터를 메모리에, HDB는 과거 데이터를 날짜 파티션 디스크에 둡니다. 장 마감 처리 때 RDB가 HDB로 내려 쓰고, 게이트웨이가 두 곳을 한 쿼리로 합칩니다.
</details>

<details>
<summary>5. FIX Execution Report의 CumQty와 LeavesQty는 어떤 관계인가요?</summary>

LeavesQty는 주문 수량에서 CumQty(누적 체결 수량)를 뺀 값이고, 주문이 끝나면 0이 됩니다.
</details>

<details>
<summary>6. 개장 직후 MTS에서 생기는 병목과 대응 방법은?</summary>

접속과 시세가 한꺼번에 몰립니다. 시세 수신과 소켓 서빙을 나눠 따로 확장하고, 종목별 전송 횟수를 제한하며, 관심 종목만 구독하게 합니다.
</details>

<details>
<summary>7. 결제가 T+2에서 T+1로 바뀌면 데이터 처리 쪽에서 무엇이 달라지나요?</summary>

하루 안에 10개가 넘는 절차를 끝내야 해서 야간 작업이 필요해지고, 외국인 투자자의 체결 확인과 환전 시간이 빠듯해집니다.
</details>

<details>
<summary>8. 광고 집계처럼 샘플링이나 근사 집계를 원장에 쓰면 안 되는 이유는?</summary>

원장은 고객 돈과 법적 기록의 기준이라 한 건의 오차도 그대로 금전 사고가 됩니다. 근사는 분석용 레이크에서만 씁니다.
</details>

## 출처

- [KRX Data, 실시간 시세 서비스 안내](https://data.krx.co.kr/contents/RDC/DATAINFO/sub/realtime.jsp)
- [KRX, EXTURE+ 매매 시스템 소개](https://global.krx.co.kr/contents/GLB/04/0402/0402020000/GLB0402020000.jsp)
- [AWS 기술 블로그, MTS 확장성](https://aws.amazon.com/ko/blogs/tech/aws-mts-scalability-mobile-trading-system)
- [AWS 기술 블로그, 토스증권 미국 옵션 실시간 파이프라인](https://aws.amazon.com/ko/blogs/tech/toss-securities-nasdaq-options-realtime-pipeline)
- [Databento, Nasdaq TotalView-ITCH 데이터셋](https://databento.com/docs/venues-and-datasets/xnas-itch.md)
- [Cboe, FIX Execution Report 명세](https://www.cboe.com/document/tech-spec/content/technical-specifications/cboe-titanium-cboe-futures-exchange-fix-specification/fix-messages/order-protocol---cfe-to-tph/execution-report)
- [KX, kdb+ 아키텍처](https://code.kx.com/q/architecture)
- [SEC, Rule 15c3-5 FAQ](https://www.sec.gov/files/faq-15c-5-risk-management-controls-bd.htm)
- [금융위원회, 사이버 이상거래 탐지 AI 시스템 보도자료](https://fsc.go.kr/po010101/86186)
- [서울신문, T+1 결제주기 단축 로드맵 (2026년 11월 2일)](https://m.seoul.co.kr/news/economy/2026/11/02/20261102500159)
