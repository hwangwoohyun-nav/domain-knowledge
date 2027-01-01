# Domain Knowledge

도메인별 데이터 아키텍처를 정리한 저장소입니다. 도메인마다 디렉토리가 하나씩 있고, 모두 같은 틀로 정리해 서로 비교하며 볼 수 있게 했습니다.

## 공통 틀

모든 문서는 데이터를 네 단계로 따라갑니다.

| 단계 | 다루는 질문 |
|---|---|
| **1. 수집** | 이벤트는 어디서 생기고, 어떻게 잃지 않고 들어오나? |
| **2. 저장** | 데이터는 어디에, 어떤 포맷으로, 얼마나 오래 두나? |
| **3. 처리** | 원본 이벤트를 무엇이 믿을 수 있는 숫자로 바꾸나? |
| **4. 서빙** | 누가 결과를 읽고, 얼마나 빨리 필요한가? |

각 문서 끝에는 답을 접어 둔 셀프 체크 퀴즈가 있습니다.

## 도메인

| 도메인 | 내용 |
|---|---|
| [광고](advertising/README.md) | 광고 서버 로그, Kafka·Flume, HDFS·Hive, 배치·스트리밍 집계, 과금, Presto·Trino와 Redis 서빙, Spark vs Presto |
| [증권](securities/README.md) | 시세 피드와 주문 유입, 원장과 틱 저장소(kdb+), 사전 리스크 체크, 매칭, 청산·결제, 실시간 시세 서빙, 광고 도메인과 비교 |
| [의료](medical/README.md) | EMR·OCS·LIS·PACS 수집, HL7 v2·FHIR·DICOM, 임상 DB·PACS·CDW·OMOP CDM, 표준 용어 매핑과 가명처리, 심평원 청구, CDS·연구·마이헬스웨이 서빙, 광고·증권과 비교 |
| [제조·스마트팩토리](manufacturing/README.md) | ISA-95 계층, OPC UA·Modbus·MQTT Sparkplug B 수집, 엣지 게이트웨이, 히스토리언·UNS·MES DB·레이크하우스, 알람·비전 검사·SPC·OEE·예지보전, MES·디지털 트윈·ERP와 설비 피드백, 퍼듀 모델 보안, 다른 세 도메인과 비교 |
| [물류·유통](logistics/README.md) | 주문(자사몰·마켓플레이스·POS)과 EDI·GS1(GTIN·SSCC·EPCIS) 수집, OMS·재고 원장·WMS·TMS와 Kafka, CDC·아웃박스, 채널 간 재고 정합성, 수요 예측·보충, 배차·경로 최적화(VRPTW), 도착 약속·배송 ETA·정산 서빙, 다른 네 도메인과 비교 |
| [에너지·전력](energy/README.md) | SCADA·RTU·PMU와 IEC 61850 GOOSE·DNP3 수집, AMI 스마트미터, 실시간 DB·히스토리안·MDMS·시장 DB, 보호·EMS 상태추정·AGC, 수요·재생에너지 예측, 하루전시장과 제주 15분 실시간시장, 정산·요금, OT 보안, 광고·증권·의료와 비교 |
| [암호화폐 거래소](crypto-exchange/README.md) | REST·WebSocket·FIX 주문 유입, 블록체인 노드와 컨펌 기반 입금, 실명계좌 원화 입금, 입력 로그(Raft) 기반 매칭 엔진, 오프체인 내부 원장, 핫·콜드월렛과 멀티시그·MPC, 선물 청산, 트래블룰·AML 출금 심사, 시세 배포와 준비금 증명, 가상자산이용자보호법, 광고·증권과 비교 |
| [은행](banking/README.md) | 채널계·MCI·EAI·대외계(FEP) 수집, 계정계 원장과 정보계(ODS·DW·마트), 일마감 배치, 금융결제원 차액결제와 한은금융망(BOK-Wire+) RTGS, 신용평가모형(CSS), FDS·AML(CTR·STR), 오픈뱅킹·마이데이터 API, BCBS 239 규제 보고, 코어뱅킹 현대화(MSA·클라우드), 증권과 비교 |
| [보험](insurance/README.md) | 생명·손해·제3보험과 판매 채널(설계사·GA·방카·다이렉트), 전자청약과 사고 접수(FNOL), 실손24 청구 간소화, 텔레매틱스(UBI), 상품 마스터·계약 원장(PAS)·청구 DB·계리 마트, 언더라이팅, 손해사정, 보험사기 탐지(IFAS), IFRS 17(CSM·연 단위 코호트), K-ICS, 재보험(Bordereaux·정산), 은행·의료와 비교 |
| [신용카드](card/README.md) | 4자 모델(회원·가맹점·매입사·발급사·브랜드망), 단말기·PG·VAN·간편결제 수집, ISO 8583 승인 전문, 승인·매입·청구 원장과 대사, 실시간 FDS, 토큰화·EMV·3DS, 매입·가맹점 정산(결제+2영업일)과 우대수수료, 월 청구·포인트, 차지백, PCI DSS, 마이데이터, 은행과 비교 |
| [통신](telecom/README.md) | 기지국·코어망(5G NSA·SA) 장비 로그와 PM 카운터(15분), 알람, 프로브 xDR, CDR과 중재(mediation), 가입자 DB(HSS·UDM·UDR), 빌링 원장과 CDR 레이크, 실시간 과금(Diameter Credit-Control·5G CHF 할당량), 레이팅·수익 보장, NWDAF 망 분석, 이탈 예측, 통신비밀보호법 보관기간·위치정보법, 2025년 가입자 DB·펨토셀 보안 사고, 광고와 비교 |
| [공공·정부](public-sector/README.md) | 행정정보 공동이용(전자정부법 제36·42조, 181종)과 사전동의, 주민·사업자·주소·행정구역 기준 데이터와 원천 기관, 전자정부 표준프레임워크, 정부24·민원 간소화, 본인정보 제공요구(공공 마이데이터)와 스크래핑의 API 전환, 데이터기반행정법과 데이터통합관리 플랫폼, 가명 결합, 공공데이터포털·디지털서비스 개방, 국가망보안체계(N2SF) C·S·O 등급, 2025년 국정자원 화재와 A1~A4 등급별 복구 목표, 은행과 비교 |
| [자동차·모빌리티](automotive/README.md) | 차량 내부망(CAN·CAN FD·차량 이더넷)과 존 아키텍처·SDV, 신호 카탈로그·디코더와 시간·조건 기반 수집 캠페인, 텔레매틱스 유닛(TCU), 차량 최신 상태·신호 시계열, OTA와 Uptane 이미지·디렉터 저장소, 자율주행 센서 로그(MCAP)·장면 인덱스·라벨링·시뮬레이션, 호출 플랫폼 H3 격자 매칭·서지 요금과 배차 알고리즘 제재, V2X(LTE-V2X), UN R155·R156과 국내 자동차 사이버보안 제도, 위치정보법, 제조·물류·통신과 비교 |
| [제약·생명과학](pharma/README.md) | 탐색 연구·오믹스(NGS)와 LIMS·ELN·CDS, EDC(eCRF·CDASH)·IRT/RTSM·ePRO 수집, 임상 DB·CTMS·eTMF(TMF Reference Model), 데이터 정제·쿼리·DB 잠금, CDISC SDTM·ADaM·Define-XML, eCTD 허가 신청(FDA·식약처 v4.0), 약물감시 케이스 처리와 7일·15일 신속보고, MedDRA, E2B(R3) ICSR, 시그널 탐지(PRR·EBGM), 제약 MES·전자 배치 기록과 예외 기반 검토, 일련번호 보고(한국·EU FMD·DSCSA), RWD·RWE, 21 CFR Part 11·ALCOA+·ICH E6(R3) 감사 추적, 의료·제조와 비교 |
| [법률](legal/README.md) | 전자소송 포털(2025년 차세대 개통)과 형사 전자소송, 사건 기록과 판결문 원본·공개본 분리, 비실명화(A·B 치환)와 미확정 판결서 공개, 국가법령정보센터·법제처 Open API, 공포일·시행일과 조문 버전(MST·efYd), 판례-조문 연결(법령적용기준일자), 로펌 DMS와 정보 차단벽, CLM, e-Discovery(EDRM·리걸 홀드·TAR), LEDES·UTBMS 청구, RAG 법률 AI와 인용 검증, 변호사법 제26조의2(ACP), 의료와 비교 |

## 도메인 추가 방법

1. 도메인 이름을 영어 소문자로 디렉토리를 만듭니다 (예: `payments/`).
2. 그 안의 `README.md`에 위 네 단계를 큰 섹션으로 정리합니다.
3. 위 표에 한 줄을 추가합니다.
