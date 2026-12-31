# 의료 데이터 흐름도 정리

2027-01-01

## 한눈에 보기

의료 데이터 아키텍처는 한 환자의 기록을 여러 시스템에서 모아, 같은 뜻으로 읽히게 맞추고, 허락된 사람에게만 오래 보여 주는 구조입니다. 광고가 많이·대략, 증권이 한 건씩·정확히라면, 의료는 한 건씩·정확히에 더해 누가 봐도 되는지와 몇 년을 남겨야 하는지가 설계의 중심에 옵니다.

데이터는 세 갈래로 흐릅니다. 진료 갈래는 처방·검사·영상이 병원 안에서 오가며 의사 화면으로 돌아오고, 청구 갈래는 진료 내역이 건강보험심사평가원(심평원)으로 나가 돈으로 돌아오며, 2차 활용 갈래는 가명처리를 거쳐 연구와 분석으로 갑니다.

| 지연 계층 | 대략의 목표 | 이 계층에 있는 것 |
| --- | --- | --- |
| 실시간 | 밀리초~초 | 생체신호 모니터 알람, 처방할 때 뜨는 약물 상호작용 경고 |
| 준실시간 | 초~분 | 검사 결과의 EMR 반영, 영상 판독 대기 목록, 병상·응급실 현황판 |
| 배치 | 시간~일 | 임상데이터웨어하우스(CDW) 적재, OMOP CDM 변환, 월 단위 진료비 청구 |
| 장기 보관 | 년 | 진료기록부 10년, 처방전 2년 ([메디칼타임즈](https://www.medicaltimes.com/Main/News/NewsView.html?ID=1167388)) |

실시간·준실시간·배치 수치는 업계에서 흔히 쓰는 대략적인 범위이고, 병원마다 다릅니다.

## 전체 흐름도

```mermaid
flowchart LR
    subgraph 수집
        EMR[EMR·OCS<br/>진료기록·처방] --> IE[인터페이스 엔진<br/>HL7 v2·FHIR]
        LIS[LIS 검사장비] --> IE
        DEV[병상 모니터·의료기기] --> IE
        MOD[CT·MRI 촬영장비] -->|DICOM| PACS
        APP[웨어러블·환자 앱] --> MHW[마이헬스웨이]
    end
    subgraph 저장
        IE --> CDB[(임상 DB<br/>EMR OLTP)]
        PACS[(PACS·VNA<br/>영상 저장소)]
        CDB -->|야간 ETL| CDW[(임상데이터웨어하우스 CDW)]
        PACS -->|메타데이터·판독문| CDW
    end
    subgraph 처리
        CDB --> CDS[임상 의사결정 지원 CDS]
        CDB --> CLM[청구 명세서 생성]
        CDW --> MAP[표준 용어 매핑<br/>KCD·SNOMED·LOINC]
        MAP --> PSD[가명처리]
        PSD --> OMOP[(OMOP CDM)]
    end
    subgraph 서빙
        CDS --> DOC[의사 진료 화면 경고]
        CDB --> DASH[병상·응급실 현황판]
        CLM --> HIRA[심평원 청구포털<br/>심사 후 공단 지급]
        OMOP --> RES[연구 코호트·분산 연구망]
        CDB -->|FHIR| MHW
        MHW --> PAT[환자 본인 앱]
    end
```

*의료 데이터 흐름 · 진료·청구·2차 활용 3갈래*

진료 갈래는 임상 DB를 중심으로 몇 초 안에 의사 화면으로 돌아오고, 청구 갈래는 같은 진료 내역을 명세서로 바꿔 심평원으로 보냅니다. 2차 활용 갈래는 하루 단위로 CDW에 모은 뒤 표준 용어로 맞추고 가명처리해야 연구에 쓸 수 있습니다.

## 1단계 수집: 병원 안 시스템과 표준 메시지

수집의 핵심은 서로 다른 회사가 만든 시스템들이 같은 환자를 같은 말로 이야기하게 하는 것입니다. 병원 안에는 EMR, 처방전달시스템(OCS), 검사정보시스템(LIS), 영상저장전송시스템(PACS)이 따로 있고, 이들을 표준 메시지로 잇습니다.

- **HL7 v2:** 병원 내부 연동에서 가장 오래, 가장 많이 쓰는 메시지입니다. 입원·전동·퇴원 같은 실제 사건(트리거 이벤트)이 생기면 ADT^A01 같은 메시지가 나가고, MSH(헤더), PID(환자), OBX(검사 결과) 같은 세그먼트를 `|`와 `^`로 나눠 담습니다 ([Microsoft, HL7 메시지 구조](https://learn.microsoft.com/en-us/biztalk/adapters-and-accelerators/accelerator-hl7/hl7-message-structure)).
- **FHIR:** 환자·검사·처방 같은 업무 단위를 리소스로 정의하고, JSON이나 XML로 REST API를 통해 주고받습니다. 상태가 없는 REST라 서버를 수평으로 늘리기 쉽습니다 ([HL7, FHIR 아키텍처 개요](https://hl7.org/fhir/overview-arch.html)). 국내 건강정보 고속도로도 FHIR R4 기반 규격(KR Core)을 씁니다 ([Simplifier, kr.mohw.myhealthway](https://simplifier.net/packages/kr.mohw.myhealthway/1.0.0)).
- **DICOM:** 영상과 환자 ID 같은 속성을 한 객체로 묶는 파일 포맷이자, 촬영장비가 PACS로 영상을 보내고(Store) 조회·회수하는(Query/Retrieve) 네트워크 프로토콜입니다. 장비는 Modality Worklist로 예약 검사를 받아 와 수기 입력 오류를 줄입니다 ([DICOM 표준, Key Concepts](https://www.dicomstandard.org/concepts)).
- **웨어러블·환자 앱:** 병원 밖 데이터는 마이헬스웨이(건강정보 고속도로)를 통해 환자 본인 동의로 흐르고, 2022년 8월 시범 개통 때 약 240개 의료기관이 참여했습니다 ([데일리메디, 2022년 9월 1일](https://www.dailymedi.com/news/news_view.php?wr_id=888038)).

| 컴포넌트 | 하는 일 | 예시 기술 |
| --- | --- | --- |
| EMR·OCS | 진료기록 작성, 처방 입력과 각 부서 전달 | 병원 자체 개발 또는 상용 EMR |
| LIS | 검체 접수, 검사장비 결과 수집, 검증 후 EMR 전송 | 장비 인터페이스, HL7 v2 ORU |
| PACS | 촬영장비 영상 수신·저장·조회 | DICOM Store, Query/Retrieve, Worklist |
| 인터페이스 엔진 | 시스템 간 메시지 변환·라우팅·재전송 | HL7 v2 ↔ FHIR 변환, 메시지 큐 |
| 의료기기 게이트웨이 | 병상 모니터·인공호흡기 신호 수집 | 장비 제조사 프로토콜, HL7 v2 |

수집에서 가장 흔한 사고는 유실보다 환자 불일치입니다. 같은 사람이 시스템마다 다른 번호로 등록되면 검사 결과가 다른 환자에게 붙을 수 있어, 병원은 등록번호(MRN)를 기준으로 환자를 하나로 묶는 마스터 인덱스를 둡니다.

## 2단계 저장: 임상 DB, 영상 저장소, CDW

저장은 목적이 다른 세 곳으로 나뉩니다. 임상 DB는 지금 진료 중인 환자를 위해, PACS는 덩치 큰 영상을 위해, CDW는 진료가 끝난 기록을 분석하기 위해 있습니다.

- **임상 DB(EMR OLTP):** 처방 한 건이 진료기록, 검사 요청, 수납을 함께 바꾸므로 관계형 DB에 트랜잭션으로 둡니다. 증권의 원장처럼 기준 기록이고, 진료기록부는 10년, 수술기록도 10년을 보존해야 합니다 ([메디칼타임즈, 2026년 2월 23일](https://www.medicaltimes.com/Main/News/NewsView.html?ID=1167388)).
- **PACS·VNA:** 영상은 환자 > 검사(Study) > 시리즈(Series) > 인스턴스(Instance) 계층으로 쌓이고, 인스턴스마다 전 세계에서 하나뿐인 ID가 붙습니다. DICOMweb은 이 계층을 `/studies/{uid}/series/{uid}/instances/{uid}` 같은 REST 경로로 그대로 노출합니다 ([J Digit Imaging, DICOMweb 개요](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5959831/)). 장비사마다 다른 PACS를 하나로 모으는 저장소를 VNA(Vendor Neutral Archive)라고 부릅니다.
- **CDW:** 여러 해 쌓인 EMR을 환자 단위로 다시 짜서 검색과 분석을 한곳에서 하게 합니다. 국민건강보험 일산병원의 i-DEA는 약 20년치 진료 데이터와 자유 서술 기록까지 모아, 연구자가 대상 코호트와 추출 변수를 직접 고르게 했습니다 ([데일리메디, 2023년 1월 26일](https://dailymedi.com/news/news_view.php?wr_id=893676)).
- **OMOP CDM:** 병원마다 다른 CDW 구조를 하나의 공통 테이블 구조와 표준 용어로 바꾼 연구용 모델입니다. 표준 용어 테이블이 CDM 안에 참조 테이블로 함께 들어갑니다 ([The Book of OHDSI](https://ohdsi.github.io/TheBookOfOhdsi/StandardizedVocabularies.html)).

| 저장소 | 담는 것 | 모양 | 보관 |
| --- | --- | --- | --- |
| 임상 DB | 진료기록, 처방, 검사 결과, 수납 | 정규화된 관계형 테이블 | 진료기록부 10년, 처방전 2년 이상 |
| PACS·VNA | CT·MRI·X-ray 영상, 판독문 | DICOM 객체, 계층형 | 장기, 오래된 영상은 저가 스토리지로 이동 |
| CDW | 진료가 끝난 전체 기록 | 환자 중심으로 다시 짠 분석용 스키마 | 병원 정책 |
| OMOP CDM | 연구용 가명 데이터 | 공통 테이블 + 표준 concept_id | 연구 승인 범위 |

보관 기간이 길다는 점이 광고와 가장 다릅니다. 광고 로그는 몇 달 뒤 지워도 되지만, 의료 기록은 10년 넘게 읽을 수 있어야 하므로 포맷과 스키마를 쉽게 바꾸지 못합니다.

## 3단계 처리: 표준 용어, 가명처리, 청구

처리의 핵심은 같은 뜻을 같은 코드로 맞추고, 사람을 알아볼 수 없게 만든 뒤에야 병원 밖이나 연구로 내보내는 것입니다. 진료비 청구도 진료 내역을 정해진 코드로 바꾸는 처리입니다.

- **표준 용어 매핑:** 국내 진단명은 한국표준질병사인분류(KCD)로 적고, 2026년 1월 1일부터 ICD-10을 반영한 제9차 개정이 시행됐습니다 ([메디게이트뉴스, 2025년 7월 2일](https://medigatenews.com/news/679541991)). 연구용 OMOP에서는 진단은 SNOMED, 검사는 LOINC와 SNOMED, 약은 RxNorm이 표준이고, 병원 고유 코드는 "Maps to" 관계로 표준 개념에 연결합니다. 원래 코드는 `*_source_concept_id`에 남깁니다 ([The Book of OHDSI](https://ohdsi.github.io/TheBookOfOhdsi/StandardizedVocabularies.html)).
- **가명처리:** 2026년 11월 전부개정된 보건의료데이터 활용 가이드라인은 정형 데이터에서 지울 식별자 기준을 정해, 기준을 지키면 기관 심의위원회(DRB) 심의를 면제받을 수 있게 했습니다. 위험도에 따라 심의를 빠른 심의와 정식 심의로 나누고, 가명정보를 내려받지 않고 분석하는 원격 분석 환경에서는 통계 같은 익명 결과만 반출하게 했습니다 ([대한민국 정책브리핑, 2026년 11월](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790948)).
- **ETL:** 임상 DB에서 CDW로는 보통 하루 단위로 옮기고, 변경분만 가져와 부하를 줄입니다. FHIR Bulk Data `$export`는 환자군 전체를 비동기로 내보내 리소스 종류별 NDJSON 파일로 주고, `_since`로 마지막 시점 이후 변경분만 받을 수 있습니다 ([HL7, Bulk Data Access IG](https://hl7.org/fhir/uv/bulkdata/en/export.html)).
- **청구:** 병원은 환자별 진료 내역과 비용을 진료비 청구명세서로 만들어 심평원에 보냅니다. 심평원은 전산점검, 7단계 인공지능 전산심사, 전문심사를 거쳐 결과를 통보하고 나중에 사후관리로 다시 봅니다 ([심평원, 심사업무 안내](https://www.hira.or.kr/cms/guide_busi/03/01/index.html)). 2026년 3월 말 EDI 서비스가 끝나 4월부터는 모든 청구가 심평원 청구포털로 갑니다 ([데일리메디, 2026년 4월 10일](https://www.dailymedi.com/news/news_view.php?wr_id=935524)).

| 처리 | 입력 → 출력 | 주기 | 틀리면 생기는 일 |
| --- | --- | --- | --- |
| 표준 용어 매핑 | 병원 고유 코드 → KCD·SNOMED·LOINC·RxNorm | 코드 개정 때, 변환 배치 때 | 다른 병원과 같은 질환이 다른 환자군으로 잡힘 |
| 가명처리 | 식별 정보가 있는 기록 → 가명 데이터셋 | 연구 요청마다 | 재식별 위험, 개인정보보호법 위반 |
| CDW·OMOP ETL | 임상 DB → CDW → OMOP | 일 단위 | 연구 결과 왜곡 |
| 청구 명세서 생성 | 진료·처방 내역 → 청구명세서 | 월 단위가 많음 | 심사 삭감, 환수 |

처리 단계는 정확성의 기준이 둘입니다. 청구는 원장처럼 한 건도 틀리면 안 되고, 연구용 변환은 매핑 규칙을 기록해 두어 나중에 같은 결과를 재현할 수 있어야 합니다.

## 4단계 서빙: 진료 화면, 청구, 연구, 환자 본인

서빙은 읽는 사람에 따라 속도와 권한이 완전히 다릅니다. 의사는 진료 중 몇 초 안에, 심평원은 청구 주기에 맞춰, 연구자는 승인된 범위 안에서, 환자는 본인 동의로 데이터를 받습니다.

- **임상 의사결정 지원(CDS):** HL7 CDS Hooks에서는 EHR이 차트를 열 때(`patient-view`)나 처방에 서명할 때(`order-sign`) 같은 시점에 CDS 서비스로 JSON을 보내고, 서비스는 `info`·`warning`·`critical` 등급의 카드를 돌려줍니다. 의사가 경고를 무시하면 그 이유도 남깁니다 ([HL7, CDS Hooks](https://cds-hooks.hl7.org/)).
- **운영 현황판:** 병상, 응급실 대기, 검사 지연 같은 지표는 임상 DB에서 준실시간으로 읽습니다.
- **청구:** 청구포털로 보낸 명세서는 심평원 심사를 거쳐 결과가 통보되고, 의료기관이나 국민건강보험공단이 결과에 이의가 있으면 이의신청할 수 있습니다 ([심평원, 심사업무 안내](https://www.hira.or.kr/cms/guide_busi/03/01/index.html)).
- **연구 코호트:** OMOP으로 바꾼 데이터는 같은 분석 코드를 여러 기관에서 돌릴 수 있어, 데이터를 한곳에 모으지 않는 분산 연구에 쓰입니다. 국내에서는 심평원 청구 데이터가 5천만 명 넘는 전 국민을 OMOP CDM으로 담아 2,396건 넘는 연구에 쓰였습니다 ([OHDSI 발표 자료, 한국 현황](https://ohdsi.org/wp-content/uploads/2024/12/4a.-Korea_Rae-Woong-Park.pdf)).
- **환자 본인:** 건강정보 고속도로는 의료기관이 가진 진료기록을 FHIR 규격으로 환자 본인이나 환자가 고른 서비스로 보냅니다 ([데일리메디](https://www.dailymedi.com/news/news_view.php?wr_id=888038)).
- **AI 서비스:** 새 가이드라인은 해외 서버의 일반 LLM 구독 서비스에 의료 데이터를 넣는 것을 허용하지 않고, 국내 서버에 입력을 저장·학습하지 않는 조건의 서비스만 제한적으로 허용합니다 ([대한민국 정책브리핑](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790948)).

| 소비자 | 필요한 속도 | 받는 데이터 | 통제 |
| --- | --- | --- | --- |
| 의사·간호사 | 초 | 실명 진료기록, CDS 경고 | 진료 관계, 접근 로그 |
| 원무·청구팀 | 일~월 | 청구명세서, 심사 결과 | 심평원 심사 |
| 연구자 | 일~주 | 가명 데이터, OMOP 코호트 | IRB·DRB 승인, 원격 분석 환경 |
| 환자 본인 | 분~일 | 본인 진료기록 사본 | 본인 동의 |

같은 진료 한 건이 네 곳으로 다른 모양이 되어 나갑니다. 그래서 의료 서빙의 설계는 속도보다 누가 어떤 형태로 볼 수 있는지를 먼저 정하는 일입니다.

## 광고·증권과 무엇이 다른가

가장 큰 차이는 데이터의 주인이 사업자가 아니라 환자라는 점입니다. 광고와 증권은 회사가 데이터를 얼마나 빨리, 정확히 다루느냐가 중심이지만, 의료는 누가 볼 수 있고 어디까지 내보낼 수 있는지가 구조를 먼저 정합니다.

| 관점 | 광고 | 증권 | 의료 |
| --- | --- | --- | --- |
| 핵심 단위 | 노출·클릭 이벤트 | 주문·체결 한 건 | 환자 한 명의 진료 기록 |
| 정확성 | 근사 집계 허용 | 누락·중복 불가 | 누락 불가, 다른 환자에게 붙으면 사고 |
| 동의·개인정보 | 광고 식별자, 비교적 느슨함 | 고객 실명, 금융 규제 | 건강정보는 민감정보, 2차 활용은 가명처리와 심의 |
| 표준 | 회사마다 자체 스키마 | FIX, 거래소 규격 | HL7 v2, FHIR, DICOM, KCD·SNOMED·LOINC |
| 보관 | 몇 달~몇 년 | 법정 보관 수년 | 진료기록부 10년, 영상은 더 오래 두기도 함 |
| 지연 계층 | 실시간 입찰 밀리초, 집계는 배치 | 마이크로초 매칭부터 T+2 결제까지 | 진료 화면은 초, 청구는 월, 연구는 일~주 |
| 데이터 모양 | 추가만 되는 로그 | 원장 상태 + 체결 이벤트 | 구조화 기록 + 자유 서술 + 대용량 영상 |
| 대표 저장소 | HDFS, Hive, Presto | 원장 RDBMS, kdb+ | EMR RDBMS, PACS·VNA, CDW, OMOP |

공통점도 있습니다. 셋 다 운영 시스템(광고 서버, 원장, EMR)과 분석 시스템(Hive, HDB, CDW)을 나누고, 운영 쪽 데이터를 하루 단위로 분석 쪽에 옮깁니다. 의료는 그 사이에 표준 용어 매핑과 가명처리라는 단계가 하나 더 끼어 있습니다.

## 셀프 체크 퀴즈

답을 먼저 떠올린 뒤 펼쳐 보세요.

<details>
<summary>1. HL7 v2와 FHIR는 무엇이 다른가요?</summary>

HL7 v2는 입원·검사결과 같은 사건이 생기면 `|`와 `^`로 나눈 세그먼트 메시지를 보내는 방식이고, FHIR는 환자·검사 같은 리소스를 JSON이나 XML로 REST API에서 주고받는 방식입니다. 병원 안 오래된 연동은 v2, 외부 공유와 앱은 FHIR가 많습니다.
</details>

<details>
<summary>2. DICOM 영상의 네 단계 계층은?</summary>

환자 > 검사(Study) > 시리즈(Series) > 인스턴스(Instance)입니다. 시리즈는 한 장비의 한 번 촬영이고, 인스턴스는 고유 ID를 가진 영상 한 장이나 문서입니다.
</details>

<details>
<summary>3. OMOP CDM에서 병원 고유 진단 코드는 어떻게 다루나요?</summary>

"Maps to" 관계로 SNOMED 같은 표준 개념에 연결해 `*_concept_id`에 표준 ID를 넣고, 원래 코드는 `*_source_concept_id`에 남깁니다.
</details>

<details>
<summary>4. 연구자가 가명 데이터를 내려받지 않고 분석하게 하는 장치는?</summary>

원격 분석 환경입니다. 연구자는 그 안에서만 분석하고, 통계 같은 익명 결과만 밖으로 가져갈 수 있습니다.
</details>

<details>
<summary>5. 수집 단계에서 유실보다 더 위험한 사고는?</summary>

환자 불일치입니다. 검사 결과가 다른 환자에게 붙으면 잘못된 진료로 이어지므로 등록번호 기준으로 환자를 하나로 묶습니다.
</details>

<details>
<summary>6. 2026년 4월부터 진료비 청구는 어떤 경로로 가나요?</summary>

EDI가 3월 말 끝나 모든 청구가 심평원 청구포털로 갑니다. 심평원은 전산점검, 인공지능 전산심사, 전문심사를 거쳐 결과를 통보합니다.
</details>

<details>
<summary>7. CDS Hooks에서 EHR은 언제 CDS 서비스를 부르나요?</summary>

차트를 열 때(`patient-view`), 처방을 고를 때(`order-select`), 처방에 서명할 때(`order-sign`) 같은 진료 흐름의 정해진 지점에서 부르고, 서비스는 경고 카드를 돌려줍니다.
</details>

<details>
<summary>8. 광고 로그처럼 몇 달 뒤 지우는 설계를 의료 기록에 쓰면 안 되는 이유는?</summary>

진료기록부는 10년 보존 의무가 있고, 10년 뒤에도 읽을 수 있어야 하므로 포맷과 스키마를 쉽게 바꿀 수 없습니다.
</details>

## 출처

- [HL7, FHIR 아키텍처 개요](https://hl7.org/fhir/overview-arch.html)
- [HL7, FHIR Bulk Data Access IG](https://hl7.org/fhir/uv/bulkdata/en/export.html)
- [HL7, CDS Hooks](https://cds-hooks.hl7.org/)
- [Microsoft, HL7 v2 메시지 구조](https://learn.microsoft.com/en-us/biztalk/adapters-and-accelerators/accelerator-hl7/hl7-message-structure)
- [DICOM 표준, Key Concepts](https://www.dicomstandard.org/concepts)
- [J Digit Imaging, DICOMweb 개요](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5959831/)
- [The Book of OHDSI, 표준 용어](https://ohdsi.github.io/TheBookOfOhdsi/StandardizedVocabularies.html)
- [OHDSI 발표 자료, 한국 현황](https://ohdsi.org/wp-content/uploads/2024/12/4a.-Korea_Rae-Woong-Park.pdf)
- [Simplifier, 건강정보 고속도로 FHIR 규격 kr.mohw.myhealthway](https://simplifier.net/packages/kr.mohw.myhealthway/1.0.0)
- [데일리메디, 건강정보 고속도로 개통 (2022년 9월 1일)](https://www.dailymedi.com/news/news_view.php?wr_id=888038)
- [데일리메디, 일산병원 CDW i-DEA (2023년 1월 26일)](https://dailymedi.com/news/news_view.php?wr_id=893676)
- [데일리메디, EDI 종료와 청구포털 전환 (2026년 4월 10일)](https://www.dailymedi.com/news/news_view.php?wr_id=935524)
- [심평원, 심사업무 안내](https://www.hira.or.kr/cms/guide_busi/03/01/index.html)
- [대한민국 정책브리핑, 보건의료데이터 활용 가이드라인 전부개정 (2026년 11월)](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790948)
- [메디칼타임즈, 진료기록 보존기간 (2026년 2월 23일)](https://www.medicaltimes.com/Main/News/NewsView.html?ID=1167388)
- [메디게이트뉴스, KCD 제9차 개정 (2025년 7월 2일)](https://medigatenews.com/news/679541991)
