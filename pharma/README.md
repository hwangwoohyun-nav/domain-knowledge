# 제약·생명과학 데이터 흐름도 정리

2027-01-02

## 한눈에 보기

제약 데이터는 세 갈래로 흐릅니다. 약이 효과 있고 안전하다는 증거를 모으는 **연구·임상 데이터**, 시판 전후로 부작용을 모아 보고하는 **안전성 데이터**(약물감시), 그리고 같은 약을 매번 같은 품질로 만들었다는 **제조·품질 데이터**(GMP)입니다. 세 갈래 모두 마지막 독자는 규제기관이고, 규제기관은 숫자뿐 아니라 "누가, 언제, 무엇을, 왜 바꿨는지"까지 볼 수 있어야 합니다.

시간 축이 이 도메인의 첫 번째 특징입니다. 신약 하나를 개발하는 데 10~15년과 평균 26억 달러(실패 비용 포함)가 들고, 1상 임상에 들어간 후보물질이 시판까지 가는 확률은 약 10%입니다 ([IFPMA, 2025년 2월](https://ifpma.org/wp-content/uploads/2025/02/IFPMA_Always_Innovating_Facts__Figures_Report.pdf)). 그래서 오늘 입력한 임상 데이터 한 칸이 몇 년 뒤 허가 심사에서 다시 읽힙니다.

| 시간 단위 | 이 단위로 움직이는 것 |
| --- | --- |
| 초~분 | 환자 방문 때 무작위 배정과 약 키트 배정(IRT), 제조 공정 파라미터와 작업자 서명 기록 |
| 일 | 중대한 약물이상반응 신속보고(미국 기준 7일·15일), 일련번호 출하 보고(한국은 다음 날까지) |
| 주~월 | 임상 데이터 정제와 쿼리, 안전성 시그널 검토, 배치 기록 검토와 출하 승인 |
| 년 | 임상 DB 잠금, CDISC 데이터셋과 임상시험 결과보고서, eCTD 허가 신청, 시판 후 장기 추적 |

다른 도메인이 밀리초와 초를 다툰다면, 제약은 "법이 정한 기한 안에, 나중에 그대로 재현할 수 있게"를 다툽니다.

## 전체 흐름도

```mermaid
flowchart LR
    SRC[실험실·시험기관<br/>의료진·환자<br/>공장·유통망]
    subgraph 임상[연구·임상 · 허가 증거]
        A1[수집<br/>시퀀서·CDS·LIMS<br/>EDC eCRF CDASH<br/>IRT·ePRO] --> A2[저장<br/>연구 레이크<br/>임상 DB·CTMS·eTMF]
        A2 --> A3[처리<br/>정제·쿼리·DB 잠금<br/>SDTM→ADaM→TLF→CSR] --> A4[서빙<br/>eCTD 허가 신청<br/>DMC 중간 분석]
    end
    subgraph 안전[안전성 · 약물감시]
        B1[수집<br/>임상 중 SAE<br/>시판 후 자발 보고·문헌] --> B2[저장<br/>안전성 DB<br/>MedDRA·WHODrug]
        B2 --> B3[처리<br/>케이스 처리·기한 관리<br/>시그널 탐지] --> B4[서빙<br/>E2B R3 ICSR<br/>허가사항 변경]
    end
    subgraph 제조[제조·품질 · GMP]
        C1[수집<br/>설비 신호·MES EBR<br/>QC 시험·일련번호] --> C2[저장<br/>배치 기록·히스토리언<br/>일련번호 저장소]
        C2 --> C3[처리<br/>예외 기반 배치 검토] --> C4[서빙<br/>출하 승인<br/>공급 내역 보고]
    end
    AUD[(감사 추적·전자서명<br/>ALCOA+)]
    SRC --> A1
    SRC --> B1
    SRC --> C1
    A2 -.-> AUD
    B2 -.-> AUD
    C2 -.-> AUD
    B3 -.->|시그널 확인 시 라벨·임상 계획 변경| A1
```

*제약 데이터 흐름 · 세 갈래 × 네 단계*

위 줄은 허가를 받기 위한 연구·임상 데이터, 가운데 줄은 부작용을 모으는 약물감시, 아래 줄은 공장의 제조·품질 데이터입니다. 세 줄의 저장소는 모두 감사 추적을 남기고, 점선처럼 약물감시에서 확인된 시그널은 라벨 변경과 임상 계획 변경으로 돌아갑니다.

## 1단계 수집: 실험실, 임상시험 기관, 부작용 보고, 공장

제약의 수집은 한곳에서 일어나지 않습니다. 약 하나의 일생을 따라 실험실, 전 세계 병원의 임상시험 기관, 의료진과 환자의 부작용 보고, 공장과 유통망으로 수집 지점이 옮겨 갑니다.

- **탐색 연구와 오믹스:** 후보물질을 찾으려고 5,000~10,000개 화합물을 선별·평가합니다 ([IFPMA](https://ifpma.org/wp-content/uploads/2025/02/IFPMA_Always_Innovating_Facts__Figures_Report.pdf)). 유전체 데이터는 시퀀서에서 한 번에 큰 덩어리로 나옵니다. 일루미나 NovaSeq X Plus는 25B 플로우셀 한 장으로 약 48시간 동안 최대 약 10.5Tb(2×150bp)를 읽고, 사람 유전체를 30배 깊이로 약 64개 분석할 수 있습니다 ([일루미나 사양](https://www.illumina.com/systems/sequencing-platforms/novaseq-x-plus/specifications.html)).
- **실험실 장비와 기록:** 크로마토그래피 같은 분석 장비는 CDS(크로마토그래피 데이터 시스템)가 제어하고 결과를 남기며, 시료와 시험 결과는 LIMS가, 실험 과정은 전자연구노트(ELN)가 관리합니다. 한 CDS 제품은 15개 제조사의 400종 넘는 장비를 지원합니다 ([Thermo Fisher](https://thermofisher.com/us/en/home/industrial/pharma-biopharma/pharmaceutical-data-management.html)).
- **전임상:** 동물시험 데이터는 나중에 SDTM의 동물시험판인 SEND 형식으로 제출합니다.
- **임상시험:** 1상은 보통 건강한 지원자 20~80명, 3상은 수백~수천 명이 참여합니다 ([MSD 매뉴얼](https://www.merckmanuals.com/professional/clinical-pharmacology/concepts-in-pharmacotherapy/drug-development)). 시험기관 코디네이터가 진료 기록(원자료)을 보고 EDC의 전자 증례기록서(eCRF)에 입력하고, 중앙 검사실 결과와 영상 판독은 파일로 전송됩니다. EHR-to-EDC 도구로 검사 결과와 투약 기록을 병원 시스템에서 바로 옮기기도 합니다 ([Medidata](https://medidata.com/en/life-science-resources/medidata-blog/clinical-data-management)).
- **무작위 배정과 약 공급(IRT·RTSM):** 환자가 방문하면 IRT가 치료군을 배정하고 어느 약 키트를 줄지 정합니다. RTSM은 여기에 "맞는 임상시험용 의약품이 맞는 환자에게 맞는 시점에" 가도록 공급 관리를 더합니다 ([Oracle](https://www.oracle.com/life-sciences/modernizing-clinical-trials-role-and-significance-of-rtsm)). 눈가림 때문에 누가 어느 군인지는 이 시스템만 압니다.
- **환자 보고(ePRO·eCOA):** 환자가 앱이나 기기에 증상과 삶의 질을 직접 입력합니다.
- **부작용 보고(약물감시):** 임상시험 중 중대한 이상사례는 시험기관이 의뢰자에게 바로 알리고, 시판 후에는 의료진·약사·환자·제약사가 보고합니다. 국내 의약품 부작용 보고의 약 70%는 전국 28개 지역의약품안전센터로 들어옵니다 ([데일리팜, 2026년 11월](https://www.dailypharm.com/user/news/344130)). 문헌과 다른 나라 보고도 수집 대상입니다.
- **제조:** 공장 설비 신호는 제조 도메인과 같은 경로(PLC, SCADA, 히스토리언)로 들어오고, 작업 지시·원료 투입·작업자 확인은 MES의 전자 배치 기록(EBR)에, 품질 시험 결과는 QC 실험실의 LIMS에 쌓입니다.
- **일련번호:** 포장마다 붙인 2차원 바코드나 RFID 태그를 출하 때 읽어 보고합니다. 한국은 2016년 7월부터 제조·수입사의, 2017년 7월부터 도매상의 출하 즉시 보고를 의무화했습니다 ([데일리팜, 2015년 12월](https://www.dailypharm.com/user/news/117582)).

| 컴포넌트 | 하는 일 | 예시 기술 |
| --- | --- | --- |
| 시퀀서·분석 장비 | 유전체 읽기, 순도·함량 분석 | NGS 시퀀서, HPLC와 CDS |
| LIMS·ELN | 시료, 시험 결과, 실험 과정 기록 | 상용 LIMS, 전자연구노트 |
| EDC | 시험기관의 eCRF 입력, 자동 점검 | Medidata Rave, Veeva Vault EDC 같은 제품 |
| IRT·RTSM | 무작위 배정, 키트 배정, 임상약 재고 | 웹·음성 응답 시스템 |
| ePRO·eCOA | 환자 직접 보고 | 앱, 전용 기기 |
| 안전성 접수 | 이상사례 보고 접수 | 안전성 DB의 접수 화면, E2B 게이트웨이 |
| MES·EBR | 작업 지시, 공정 기록, 전자서명 | 제약용 MES, 히스토리언 |
| 일련번호 시스템 | 포장 단위 코드 부여와 출하 보고 | 2D 바코드·RFID, 포장 라인 서버 |

광고 로그처럼 한 곳에서 쏟아지는 이벤트가 아니라, 수백 곳의 시험기관과 사람이 손으로 입력한 기록이 많다는 점이 다릅니다. 그래서 수집 단계부터 "누가 입력했나"가 데이터의 일부로 같이 들어옵니다.

## 2단계 저장: 임상 DB, 안전성 DB, eTMF, 배치 기록, 일련번호 저장소

제약 저장소의 공통 조건은 "지우지도, 덮어쓰지도 않는다"입니다. 값을 고치면 이전 값과 고친 사람, 시각, 이유가 감사 추적(audit trail)으로 함께 남고, 규제기관이 요청하면 그대로 꺼내 보여야 합니다.

- **연구 데이터 레이크:** 시퀀서가 만든 원시 데이터(FASTQ), 정렬 결과(BAM), 변이 목록(VCF)과 이미징 데이터를 오브젝트 스토리지에 쌓습니다. 용량이 가장 크지만 규제 제출로 바로 이어지지 않는 탐색 단계 데이터가 많습니다.
- **LIMS·ELN DB:** 시료, 시험 방법, 결과, 승인 이력을 담습니다. 허가나 품질에 쓰이는 시험이라면 GxP 시스템으로 밸리데이션하고 감사 추적을 켭니다.
- **임상 DB(EDC 백엔드):** 시험기관이 입력한 eCRF 값, 자동 점검 결과, 쿼리와 답변, 입력·수정 이력을 시험 단위로 담습니다. 분석 직전에는 DB를 잠급니다. 쿼리와 수정이 아직 가능한 소프트 락을 거쳐, 모든 편집을 막는 하드 락으로 갑니다 ([Medidata](https://medidata.com/en/life-science-resources/medidata-blog/clinical-data-management)).
- **CTMS와 eTMF:** CTMS는 시험기관, 등록 환자 수, 모니터링 방문, 일정과 예산 같은 운영 데이터를 담습니다. eTMF는 시험이 어떻게 수행됐는지 보여 주는 필수 문서(계획서, 동의서 양식, IRB 승인, 모니터링 보고서)를 모읍니다. 문서 분류 체계인 TMF Reference Model은 2022년 4월 27일 DIA에서 CDISC로 관리 주체가 옮겨졌습니다 ([Wikipedia: Trial master file](https://en.wikipedia.org/wiki/Trial_master_file)).
- **안전성 DB:** 이상사례 한 건(ICSR)마다 환자, 의심 약물, 이상사례, 보고자, 인과성 평가, 보고 이력을 담습니다. 이상사례 용어는 MedDRA로 코딩합니다. MedDRA는 SOC·HLGT·HLT·PT·LLT 다섯 단계 계층이고, 28.1판(2025년 9월) 기준 SOC 27개, LLT 약 9만 개이며, 매년 3월과 9월 두 번 갱신됩니다 ([Wikipedia: MedDRA](https://en.wikipedia.org/wiki/MedDRA)). 약물 이름은 WHODrug 사전으로 코딩합니다.
- **제조 기록:** MES의 마스터 배치 기록(표준 절차)과 실제 배치 기록, 공정 데이터 히스토리언, QC LIMS 결과, 일탈·변경 관리 기록을 배치 번호로 묶습니다.
- **일련번호 저장소:** 포장 단위 코드와 그 코드가 거쳐 간 출하·입고 이력을 담습니다. 한국은 건강보험심사평가원의 의약품관리종합정보센터가 공급 보고를 받습니다 ([데일리팜, 2017년 11월](https://www.dailypharm.com/user/news/93095)). EU는 제조사가 고유 식별자를 중앙 저장소에 올리고, 약국이 조제 직전에 스캔해 확인한 뒤 "사용됨"으로 표시합니다 ([EMA](https://www.ema.europa.eu/fr/news/new-safety-features-medicines-sold-eu)).

| 저장소 | 담는 것 | 요구 사항 | 예시 기술 |
| --- | --- | --- | --- |
| 연구 데이터 레이크 | FASTQ·BAM·VCF, 이미징, 스크리닝 결과 | 페타바이트급 용량, 메타데이터 카탈로그 | 오브젝트 스토리지, 유전체 파이프라인 |
| LIMS·ELN DB | 시료, 시험 결과, 실험 기록 | 밸리데이션, 감사 추적, 전자서명 | 상용 LIMS, CDS, SDMS |
| 임상 DB | eCRF 값, 쿼리, 수정 이력 | 시험별 분리, 감사 추적, DB 잠금 | EDC 제품의 관계형 DB |
| CTMS·eTMF | 운영 지표, 필수 문서 | 문서 버전 관리, 점검 대비 색인 | CTMS, eTMF(TMF Reference Model) |
| 안전성 DB | ICSR, MedDRA 코드, 인과성, 보고 이력 | 보고 기한 추적, 중복 식별 | 상용 안전성 DB, MedDRA·WHODrug |
| 제조 기록 | 배치 기록, 공정 데이터, QC 결과, 일탈 | 배치 번호로 추적, 전자서명 | 제약용 MES, 히스토리언, LIMS |
| 일련번호 저장소 | 포장 코드, 출하·입고 이력 | 포장 단위 추적, 재사용 금지 | 국가·지역 중앙 저장소 |

한국 제도에서는 같은 일련번호를 유효기한에 1년을 더한 시점이 지나야 다시 쓸 수 있습니다 ([데일리팜, 2016년 6월](https://dailypharm.com/user/news/111249)). 광고 도메인의 로그 테이블이 파티션을 지우며 공간을 비운다면, 제약 저장소는 보관 기간 내내 원본과 수정 이력을 같이 들고 있어야 합니다.

## 3단계 처리: 데이터 정제, CDISC 변환, 케이스 처리와 시그널 탐지, 배치 출하

처리의 목적은 빠른 답이 아니라 추적 가능한 변환입니다. 분석 결과의 숫자 하나에서 출발해 어느 환자의 어느 방문 기록에서 나왔는지 거꾸로 따라갈 수 있어야 합니다.

- **임상 데이터 정제:** 데이터 검증 명세(edit check specification)에 따라 자동 점검이 돌고, 어긋난 값에는 쿼리가 시험기관으로 갑니다. 모니터가 원자료와 대조하는 SDV, 이상사례와 병용약의 의학 코딩(MedDRA, WHODrug)을 거쳐 DB를 잠급니다 ([Medidata](https://medidata.com/en/life-science-resources/medidata-blog/clinical-data-management)).
- **CDISC 표준 변환:** CDISC 표준은 수집에서 분석까지 단계마다 하나씩 있습니다. CDASH는 증례기록서를 어떻게 설계할지 정하는 수집 표준이고, SDTM은 수집한 데이터를 제출용 표 형태(인구학 DM, 이상사례 AE, 검사 LB, 활력징후 VS, 투약 EX 같은 도메인)로 정리하는 모델입니다. ADaM은 SDTM에서 만든 분석용 데이터셋으로, 분석 결과와 분석 데이터, SDTM 사이의 추적성이 설계에 들어 있습니다. Define-XML은 이 데이터셋들의 구조와 내용을 설명하는 메타데이터입니다 ([Certara](https://www.certara.com/blog/a-guide-to-cdisc-standards-used-in-clinical-research/)).
- **표준 사용 의무:** FDA는 2016년 12월 17일 이후 시작한 시험을 CDER·CBER에 제출할 때 이 데이터 표준을 쓰도록 했고 ([FDA, 2016년 9월](https://fda.gov/files/drugs/published/%22FDA-Requires-Use-of-eCTD-Format-and-Standardized-Study-Data-in-Future-Regulatory-Submissions%22-September-22--2016-Issue.pdf)), 맞지 않으면 NDA·BLA를 접수하지 않을 수 있습니다. 지원 표준은 비임상 SEND, 임상 SDTM, 분석 ADaM, 메타데이터 Define-XML입니다 ([FDA](https://www.fda.gov/industry/study-data-standards/study-data-submission-cder-and-cber)).
- **통계 분석과 보고서:** ADaM에서 표·목록·그림(TLF)을 만들고, 이를 묶어 임상시험 결과보고서(CSR)를 씁니다. 분석 프로그램도 제출 대상이 될 수 있어 코드와 버전을 함께 관리합니다.
- **약물감시 케이스 처리:** 보고가 들어오면 접수, 중복 확인, 중대성·예상 여부 판단, MedDRA 코딩, 인과성 평가를 거쳐 기한 안에 규제기관에 보냅니다. 미국 임상시험 중에는 예상하지 못한 치명적·생명위협 의심 이상반응을 정보를 처음 받은 뒤 7일 안에, 그 밖의 중대한 위험 정보는 보고 대상으로 판단한 뒤 15일 안에 FDA에 알려야 합니다 ([21 CFR 312.32](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-D/part-312/subpart-B/section-312.32)). 두 시계는 출발점이 다릅니다.
- **시그널 탐지:** 쌓인 보고에서 특정 약과 특정 이상사례가 유난히 자주 함께 보고되는지 찾습니다. PRR은 이 조합의 보고 비율을 다른 약 전체와 비교하고, FDA가 일상 감시에 쓰는 MGPS는 건수가 적을 때 점수를 0 쪽으로 당기는 경험적 베이즈 보정으로 EBGM을 냅니다. 이런 불균형은 통계적 연관일 뿐 인과관계가 아니며, 사례 검토와 역학 연구로 확인해야 합니다 ([FDA 데이터 마이닝 백서](https://www.fda.gov/science-research/data-mining/data-mining-fda-white-paper)).
- **배치 출하 심사:** 종이 배치 기록은 출하까지 10~40일이 걸리기도 하고, 배치 보고서 하나를 검토하는 데 평균 48시간이 듭니다. MES의 예외 기반 검토(review by exception)는 기준을 벗어난 값과 중대한 불일치만 사람에게 보여 주고, 생산 중에 예외를 바로 처리해 출하를 앞당깁니다 ([PharmTech](https://www.pharmtech.com/view/review-exception-connecting-dots)).
- **RWD 분석:** 전자의무기록, 청구 데이터, 레지스트리, 디지털 헬스 기기 데이터 같은 실사용 데이터(RWD)를 분석해 실사용 근거(RWE)를 만듭니다. FDA는 21세기 치료법(2016)에 따라 2018년 RWE 평가 프레임워크를 내놓았습니다 ([FDA](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence)). 의료 문서에서 다룬 OMOP CDM이 이 분석의 흔한 기반입니다.

| 처리 | 입력 | 출력 | 기한·주기 | 예시 기술 |
| --- | --- | --- | --- | --- |
| 데이터 정제 | eCRF 값, 검사 결과 | 쿼리, 코딩된 데이터, 잠긴 DB | 시험 기간 내내, 잠금은 한 번 | EDC 점검 규칙, 코딩 도구 |
| CDISC 변환 | 잠긴 DB | SDTM, ADaM, Define-XML | 잠금 후 수 주 | SAS, R, 매핑 도구 |
| 통계 분석 | ADaM | TLF, CSR | 잠금 후 수 주~수 개월 | SAS, R |
| 케이스 처리 | 이상사례 보고 | ICSR, 규제 보고 | 7일·15일 같은 법정 기한 | 안전성 DB, 워크플로 |
| 시그널 탐지 | 누적 ICSR, 외부 DB | 불균형 점수, 검토 대상 목록 | 주~분기 | PRR, MGPS(EBGM) |
| 배치 출하 심사 | 배치 기록, QC 결과, 일탈 | 출하 승인·보류 | 배치마다 | MES 예외 검토, LIMS |
| RWD 분석 | EHR, 청구, 레지스트리 | RWE, 시판 후 연구 결과 | 수 개월 | OMOP CDM, 통계 분석 |

## 4단계 서빙: 규제기관, 유통망, 의료진과 환자, 사내 의사결정

제약 데이터의 가장 중요한 독자는 규제기관입니다. 허가 신청, 부작용 보고, 일련번호 보고가 모두 정해진 전자 형식과 기한으로 나갑니다. 사내 대시보드는 그 사이를 채우는 보조 서빙입니다.

- **허가 신청(eCTD):** 허가 자료는 ICH가 정한 공통기술문서(CTD) 구조를 전자로 묶은 eCTD로 냅니다. CTD는 지역 행정 정보(모듈 1), 요약(모듈 2), 품질(모듈 3), 비임상(모듈 4), 임상(모듈 5)으로 나뉘고, SDTM·ADaM 데이터셋과 CSR은 모듈 5에 들어갑니다. FDA는 2017년 5월 5일부터 NDA·ANDA·BLA에 eCTD를 의무화했고 ([FDA, 2016년 9월](https://fda.gov/files/drugs/published/%22FDA-Requires-Use-of-eCTD-Format-and-Standardized-Study-Data-in-Future-Regulatory-Submissions%22-September-22--2016-Issue.pdf)), 지금은 v3.2.2와 v4.0을 함께 받으며 2026년 10월 16일부터 v3.2.2로 시작한 신청을 v4.0으로 이어 낼 수 있게 했습니다 ([FDA eCTD](https://www.fda.gov/ectd)).
- **식약처 허가 신청:** 전문의약품은 2022년 11월부터 CTD 제출이 의무이고, 식약처는 2026년 10월 15일 의약품안전나라에서 eCTD v4.0 서비스를 시작했습니다. 기존 버전과 일정 기간 병행한 뒤 단계적으로 전환할 계획입니다 ([데일리팜, 2026년 10월](https://www.dailypharm.com/user/news/343432)).
- **임상시험 승인:** 2025년 식약처 임상시험계획 승인은 783건으로 전년보다 4.8% 늘었고, 국내 제약사는 259건으로 약 15% 줄고 해외 제약사는 409건으로 약 14% 늘었습니다 ([데일리팜, 2026년 3월](https://dailypharm.com/user/news/336248)). 사전검토 적합 통지서를 내면 승인 처리 기간을 30일에서 10일로 줄이는 제도가 2027년 6월 시행될 예정입니다 ([머니투데이, 2026년 7월](https://www.mt.co.kr/thebio/2026/07/02/2026070215102764424)).
- **부작용 보고(E2B):** 이상사례 한 건은 ICH E2B 형식의 ICSR 전자 메시지로 나갑니다. EU EudraVigilance는 2022년 6월 30일부터 E2B(R3)를 의무화했고 ([EMA](https://www.ema.europa.eu/en/human-regulatory-overview/research-and-development/pharmacovigilance-research-and-development/eudravigilance/change-management-eudravigilance-system)), FDA는 데이터베이스 이름을 FAERS에서 AEMS로 바꾸고 2026년 10월 1일부터 시판 후 ICSR에 E2B(R3)를 요구합니다. E2B(R2)는 2026년 9월 30일까지만 받았습니다 ([연방관보, 2026년 4월](https://www.govinfo.gov/content/pkg/FR-2026-04-06/html/2026-06660.htm)).
- **공급망:** 한국은 제조·수입사가 출하 다음 날까지(주말·공휴일 제외) 일련번호를 포함한 공급 내역을 보고합니다 ([데일리팜, 2016년 6월](https://dailypharm.com/user/news/111249)). EU는 2019년 2월 9일부터 대부분의 전문의약품에 고유 식별자(2D 바코드)와 개봉 방지 장치를 붙였고 ([EMA](https://www.ema.europa.eu/fr/news/new-safety-features-medicines-sold-eu)), 미국 DSCSA는 패키지 단위 전자 추적을 단계적으로 적용하며 소규모 약국은 2027년 11월 27일까지 면제됩니다 ([FDA DSCSA](https://www.fda.gov/drugs/drug-supply-chain-security-act-dscsa/waivers-and-exemptions-beyond-stabilization-period)).
- **의료진과 환자:** 허가받은 내용은 첨부문서(라벨)가 되고, 시그널이 확인되면 허가사항 변경과 안전성 서한으로 돌아갑니다. RWE는 새 적응증이나 시판 후 연구 요구를 채우는 데 쓰일 수 있습니다 ([FDA](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence)).
- **사내 의사결정:** CTMS의 등록 현황 대시보드, 안전성 시그널 검토 회의, 독립적 데이터 모니터링 위원회(DMC)의 중간 분석, 공장 품질 지표가 여기에 있습니다. DMC에 가는 비눈가림 자료는 시험팀과 분리된 통로로만 나갑니다.

| 사용자 | 보는 것 | 얼마나 빨리 | 어디서 읽나 |
| --- | --- | --- | --- |
| 규제기관(허가) | eCTD, SDTM·ADaM, CSR | 신청 시점(개발 수년 뒤) | 임상 DB, 분석 저장소, 문서 관리 시스템 |
| 규제기관(안전성) | E2B(R3) ICSR, 정기 보고서 | 법정 기한(7일·15일 등) | 안전성 DB |
| 유통망·규제기관(공급) | 일련번호 출하·입고 내역 | 출하 다음 날까지(한국) | 일련번호 저장소 |
| 의료진·환자 | 첨부문서, 안전성 서한 | 허가·변경 시 | 허가 문서, 안전성 DB |
| 시험 운영팀 | 등록 현황, 쿼리 적체, 기관별 지표 | 일 | CTMS, EDC 리포트 |
| DMC | 비눈가림 중간 분석 | 정해진 분석 시점 | 분리된 통계 환경, IRT 배정 정보 |
| 품질보증(QA) | 배치 예외, 일탈, 출하 판정 | 배치마다 | MES, LIMS |

## 단계별 정리

세 갈래가 네 단계를 지나며 어떤 모습이 되는지 한 줄씩 모았습니다.

| 단계 | 연구·임상(허가 증거) | 안전성(약물감시) | 제조·품질(GMP) |
| --- | --- | --- | --- |
| 1. 수집 | 시퀀서·분석 장비, EDC eCRF(CDASH), IRT 배정, ePRO | 임상 중 SAE, 시판 후 자발 보고, 문헌 | 설비 신호, MES 작업 기록과 전자서명, QC 시험, 일련번호 스캔 |
| 2. 저장 | 연구 레이크, LIMS·ELN, 임상 DB, CTMS·eTMF | 안전성 DB(MedDRA·WHODrug 코드) | 배치 기록, 히스토리언, LIMS, 일련번호 저장소 |
| 3. 처리 | 정제·쿼리·DB 잠금, SDTM→ADaM→TLF→CSR | 케이스 처리, 기한 관리, 시그널 탐지(PRR·EBGM) | 예외 기반 배치 검토, 출하 판정 |
| 4. 서빙 | eCTD 허가 신청, DMC 중간 분석, 운영 대시보드 | E2B(R3) ICSR, 허가사항 변경, 안전성 서한 | 출하 승인, 공급 내역 보고, 회수 추적 |
| 공통 | 감사 추적, 전자서명, 시스템 밸리데이션, ALCOA+ | 같음 | 같음 |

## 규제와 감사 추적: 데이터가 나중에 신뢰받을 수 있는가

제약 아키텍처에서는 감사 추적이 부가 기능이 아니라 데이터의 일부입니다. GxP(GLP·GCP·GMP·GVP처럼 연구, 임상, 제조, 약물감시마다 있는 우수 관리 기준)에 쓰이는 시스템은 도입 전에 밸리데이션하고, 모든 입력과 수정을 나중에 재현할 수 있게 남겨야 합니다.

- **21 CFR Part 11:** 미국의 전자기록·전자서명 규정입니다. 11.10(e)는 작업자가 기록을 만들고 고칠 때마다 날짜와 시각을 독립적으로 남기는 안전하고 컴퓨터가 만든 감사 추적을 요구하고, 수정이 이전 기록을 가리면 안 되며, 감사 추적은 원래 기록만큼 오래 보관해야 한다고 정합니다. 같은 조항은 밸리데이션, 사람과 기계가 읽을 수 있는 사본 제공, 접근 제한, 작업 순서 강제, 권한 확인, 장비 확인도 요구합니다 ([eCFR 21 CFR 11.10](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11/subpart-B/section-11.10)).
- **ALCOA+:** 데이터 완전성의 원칙을 줄인 말입니다. 1990년대부터 쓰였고 PIC/S와 WHO 지침이 이 말로 정리합니다 ([PharmTech](https://www.pharmtech.com/view/alcoa-and-data-integrity)).
- **ICH E6(R3):** 임상시험 관리 기준(GCP)의 새 판입니다. EU에서는 총칙과 부록 1이 2025년 7월 23일에, 부록 2가 2027년 1월 15일에 발효합니다 ([EMA](https://www.ema.europa.eu/en/ich-e6-r2-good-clinical-practice)). 위험 기반 접근을 강조해, 모든 값을 원자료와 대조하기보다 중요한 데이터에 점검을 집중하는 방향입니다.
- **식약처 데이터 완전성 평가지침:** 2020년 10월 마련됐고, 2022년 7월 1일부터 신약·무균제제·의약품 동등성 확보대상 제제에, 2023년부터 원료의약품을 포함한 모든 의약품에 적용됐습니다 ([데일리팜, 2022년 3월](https://www.dailypharm.com/user/news/41964)).

| ALCOA+ 원칙 | 뜻 | 시스템에서는 |
| --- | --- | --- |
| Attributable(귀속성) | 누가 만들거나 기록했는지 알 수 있음 | 개인 계정, 공유 계정 금지, 전자서명 |
| Legible(가독성) | 읽을 수 있고 영구적임 | 사람이 읽을 수 있는 출력과 내보내기 |
| Contemporaneous(동시성) | 일을 할 때 기록함 | 서버 시각 타임스탬프, 사후 일괄 입력 탐지 |
| Original(원본성) | 처음 잡은 기록이나 인증된 사본 | 장비 원시 파일 보관, 원자료 지정 |
| Accurate(정확성) | 사실을 올바르게 나타냄 | 자동 점검, 장비 직접 연동 |
| Complete(완전성) | 재시험·재분석까지 모두 포함 | 삭제 대신 무효 표시, 감사 추적 |
| Consistent(일관성) | 정해진 순서대로 기록·시각 표시 | 작업 순서 강제, 시각 동기화 |
| Enduring(지속성) | 보관 기간 내내 온전함 | 백업, 보관용 포맷, 마이그레이션 검증 |
| Available(가용성) | 보관 기간 내내 꺼낼 수 있음 | 실사 대비 검색과 조회 |

두 가지 아키텍처 선택이 여기서 나옵니다. 하나는 "고치지 말고 새 버전을 쌓는" 저장 방식이고, 다른 하나는 GxP 영역과 비GxP 영역(탐색 분석, 실험용 대시보드)을 나눠 밸리데이션 부담을 필요한 곳에만 지는 것입니다.

## 의료·제조·다른 도메인과 무엇이 다른가

제약은 의료의 환자 데이터와 제조의 공장 데이터를 모두 쓰지만, 둘 다에 "규제기관이 재현할 수 있어야 한다"는 조건이 더 붙습니다.

| 관점 | 의료(병원) | 제조·스마트팩토리 | 제약·생명과학 |
| --- | --- | --- | --- |
| 핵심 데이터 | 진료 기록, 검사, 영상, 청구 | 설비 태그, 알람, 작업 실적 | 임상 eCRF, ICSR, 배치 기록, 일련번호 |
| 대표 표준 | HL7 v2, FHIR, DICOM, OMOP CDM | ISA-95, OPC UA, MQTT | CDISC(CDASH·SDTM·ADaM·SEND), ICH E2B, MedDRA, eCTD |
| 최종 독자 | 의료진, 심평원, 연구자, 환자 | 현장, MES, ERP, 설비 | 규제기관(식약처·FDA·EMA), 의료진 |
| 시간 축 | 진료 시점과 청구 주기 | 밀리초~교대 | 법정 기한(일)과 개발 기간(10~15년) |
| 고치는 방식 | 진료 기록 정정 이력 | 보통 덮어쓰기나 보관 기간 후 삭제 | 감사 추적으로 이전 값·사람·시각·이유 보존 |
| 가명·익명 | 연구용 가명처리 | 보통 필요 없음 | 임상 참여자는 처음부터 코드로 식별, 눈가림 유지 |
| 시스템 도입 | 인증 제도 위주 | 가동률과 보안 중심 | 도입 전 밸리데이션, 변경마다 재검증 |

다른 도메인과도 이어집니다. 의료 문서의 EMR과 OMOP CDM은 임상시험의 원자료이자 RWD의 원천이고, 제조 문서의 ISA-95 계층과 MES는 제약 공장에서도 그대로 쓰이되 전자서명과 밸리데이션이 더해집니다. 일련번호 추적은 물류의 GS1 식별자·EPCIS와 같은 모양이고, "고치지 말고 정정 기록을 더한다"는 감사 추적은 증권·은행 원장의 정정 분개와 닮았습니다. 약물감시의 케이스 처리는 보험의 사고 접수와 손해사정처럼 건마다 사람이 판단하는 워크플로이고, 시그널 탐지는 카드 FDS처럼 "평소와 다른 조합"을 찾지만 실시간이 아니라 누적 보고를 대상으로 합니다. 통신·카드가 밀리초를 다투는 자리에서 제약은 법이 정한 일 단위 기한을 다툽니다.

## 셀프 체크 퀴즈

답을 먼저 떠올린 뒤 펼쳐 보세요.

<details>
<summary>1. 제약 데이터의 세 갈래는 무엇이고, 세 갈래에 공통으로 걸린 조건은?</summary>

연구·임상 데이터(허가 증거), 안전성 데이터(약물감시), 제조·품질 데이터(GMP)입니다. 세 갈래 모두 규제기관이 나중에 "누가, 언제, 무엇을, 왜 바꿨는지" 재현할 수 있어야 해서 감사 추적과 밸리데이션이 공통으로 붙습니다.
</details>

<details>
<summary>2. CDASH, SDTM, ADaM은 각각 어느 단계의 표준인가요?</summary>

CDASH는 증례기록서를 설계하는 수집 표준, SDTM은 수집한 데이터를 DM·AE·LB 같은 도메인 표로 정리하는 제출 표준, ADaM은 SDTM에서 만든 분석용 표준입니다. Define-XML이 이 데이터셋들의 구조를 설명합니다.
</details>

<details>
<summary>3. 임상 DB의 소프트 락과 하드 락은 어떻게 다른가요?</summary>

소프트 락은 쿼리와 수정이 아직 가능한 상태이고, 하드 락은 모든 편집을 막은 상태입니다. 하드 락 뒤에 잠긴 데이터로 SDTM·ADaM과 통계 분석을 만듭니다.
</details>

<details>
<summary>4. IRT는 무엇을 하고, 왜 다른 시스템과 분리돼 있나요?</summary>

환자 방문 때 치료군을 무작위로 배정하고 약 키트를 정하며 임상약 재고를 관리합니다. 누가 어느 군인지는 눈가림을 지키려고 이 시스템만 알고, 비눈가림 자료는 분리된 통로로만 DMC에 갑니다.
</details>

<details>
<summary>5. 미국 임상시험 중 신속보고의 7일과 15일 기한은 각각 언제 시작하나요?</summary>

예상하지 못한 치명적·생명위협 의심 이상반응의 7일은 의뢰자가 정보를 처음 받은 때부터, 그 밖의 중대한 위험 정보의 15일은 보고 대상이라고 판단한 때부터 쟑니다. 그래서 케이스 처리 시스템은 접수 시각과 판단 시각을 따로 기록합니다.
</details>

<details>
<summary>6. 시그널 탐지에서 높은 EBGM 점수가 나왔다면 그 약이 그 부작용을 일으킨다는 뜻인가요?</summary>

아닙니다. 그 조합이 다른 약들보다 유난히 자주 보고된다는 통계적 신호일 뿐이고, 사례 검토와 역학 연구로 확인해야 합니다. EBGM은 건수가 적을 때 점수를 낮춰 가짜 신호를 줄이는 보정을 넣은 값입니다.
</details>

<details>
<summary>7. 21 CFR 11.10(e)가 감사 추적에 요구하는 것 세 가지는?</summary>

컴퓨터가 만든 안전한 타임스탬프로 작업자의 입력과 수정을 독립적으로 기록할 것, 수정이 이전 기록을 가리지 않을 것, 감사 추적을 원래 기록만큼 보관하고 규제기관이 볼 수 있게 할 것입니다.
</details>

<details>
<summary>8. 한국 의약품 일련번호 보고는 누가, 언제까지, 어디에 하나요?</summary>

제조·수입사(2016년 7월부터)와 도매상(2017년 7월부터)이 출하 다음 날까지(주말·공휴일 제외) 심평원 의약품관리종합정보센터에 보고합니다. 같은 일련번호는 유효기한에 1년을 더한 뒤에야 다시 쓸 수 있습니다.
</details>

## 출처

- [IFPMA, Always Innovating: Facts & Figures (2025년 2월)](https://ifpma.org/wp-content/uploads/2025/02/IFPMA_Always_Innovating_Facts__Figures_Report.pdf)
- [MSD 매뉴얼, Drug Development](https://www.merckmanuals.com/professional/clinical-pharmacology/concepts-in-pharmacotherapy/drug-development)
- [일루미나, NovaSeq X Series 사양](https://www.illumina.com/systems/sequencing-platforms/novaseq-x-plus/specifications.html)
- [Thermo Fisher, Pharmaceutical Data Management](https://thermofisher.com/us/en/home/industrial/pharma-biopharma/pharmaceutical-data-management.html)
- [Medidata, Clinical Data Management](https://medidata.com/en/life-science-resources/medidata-blog/clinical-data-management)
- [Oracle, Modernizing Clinical Trials: The Role of RTSM](https://www.oracle.com/life-sciences/modernizing-clinical-trials-role-and-significance-of-rtsm)
- [Certara, A Guide to CDISC Standards](https://www.certara.com/blog/a-guide-to-cdisc-standards-used-in-clinical-research/)
- [FDA, Study Data for Submission to CDER and CBER](https://www.fda.gov/industry/study-data-standards/study-data-submission-cder-and-cber)
- [FDA, eCTD·표준 시험 데이터 의무화 안내 (2016년 9월)](https://fda.gov/files/drugs/published/%22FDA-Requires-Use-of-eCTD-Format-and-Standardized-Study-Data-in-Future-Regulatory-Submissions%22-September-22--2016-Issue.pdf)
- [FDA, Electronic Common Technical Document (eCTD)](https://www.fda.gov/ectd)
- [eCFR, 21 CFR 11.10](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11/subpart-B/section-11.10)
- [eCFR, 21 CFR 312.32 IND 안전성 보고](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-D/part-312/subpart-B/section-312.32)
- [연방관보, FDA AEMS의 E2B(R3) 요구 (2026년 4월 6일)](https://www.govinfo.gov/content/pkg/FR-2026-04-06/html/2026-06660.htm)
- [EMA, EudraVigilance 변경 관리](https://www.ema.europa.eu/en/human-regulatory-overview/research-and-development/pharmacovigilance-research-and-development/eudravigilance/change-management-eudravigilance-system)
- [FDA, Data Mining at FDA 백서](https://www.fda.gov/science-research/data-mining/data-mining-fda-white-paper)
- [FDA, Real-World Evidence](https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence)
- [Wikipedia, MedDRA](https://en.wikipedia.org/wiki/MedDRA)
- [Wikipedia, Trial master file](https://en.wikipedia.org/wiki/Trial_master_file)
- [PharmTech, Review by Exception](https://www.pharmtech.com/view/review-exception-connecting-dots)
- [PharmTech, ALCOA and Data Integrity](https://www.pharmtech.com/view/alcoa-and-data-integrity)
- [EMA, ICH E6 Good clinical practice](https://www.ema.europa.eu/en/ich-e6-r2-good-clinical-practice)
- [EMA, New safety features for medicines sold in the EU](https://www.ema.europa.eu/fr/news/new-safety-features-medicines-sold-eu)
- [FDA, DSCSA Waivers and Exemptions Beyond Stabilization Period](https://www.fda.gov/drugs/drug-supply-chain-security-act-dscsa/waivers-and-exemptions-beyond-stabilization-period)
- [데일리팜, 일련번호 의무보고 도입 (2015년 12월)](https://www.dailypharm.com/user/news/117582)
- [데일리팜, 바코드·RFID 동시부착 가능·출하일 임의기입 불가 (2016년 6월)](https://dailypharm.com/user/news/111249)
- [데일리팜, 유통투명화 10년의 노력 (2017년 11월)](https://www.dailypharm.com/user/news/93095)
- [데일리팜, 데이터 완전성 평가지침 적용 (2022년 3월)](https://www.dailypharm.com/user/news/41964)
- [데일리팜, 2025년 임상시험 승인 현황 (2026년 3월)](https://dailypharm.com/user/news/336248)
- [데일리팜, 식약처 eCTD v4.0 서비스 개시 (2026년 10월)](https://www.dailypharm.com/user/news/343432)
- [데일리팜, 의약품 부작용 보고 간담회 (2026년 11월)](https://www.dailypharm.com/user/news/344130)
- [머니투데이, 임상시험 승인 기간 30일→10일 (2026년 7월)](https://www.mt.co.kr/thebio/2026/07/02/2026070215102764424)
