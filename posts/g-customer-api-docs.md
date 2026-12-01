---
id: renpod-20261130-g-customer-api-docs
title: GPU 서버 API 사용법, 렌포드 견적·주문·반환 호출 순서 정리 #렌포드 #GPU서버API #renpodAPI
labels: [GPU 서버 API, GPU 임대 API, GPU 서버 자동화, 렌포드, 렌포드 API, renpod API, GPU 클라우드 API, Idempotency-Key, 견적 주문 반환 API, OpenAPI]
status: ready
---
GPU 서버 API 를 찾는 개발자는 보통 콘솔 화면을 거치지 않고 코드나 스크립트에서 서버를 만들고 끄는 흐름을 자동화하려는 경우입니다. 시간 단위로 GPU 를 빌려 쓰는 작업은 시작과 반환을 사람이 매번 누르기 번거로우니까요. 이 글은 렌포드(renpod.kr)의 고객 API 문서(명세 버전 2.0.0, 수정일 2026-11-10)에 적힌 인증 방식, 견적·주문·조회·접속·반환 호출 순서, 금액 단위, 주의 사항을 표와 호출 예시로 정리한 설명서입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![GPU 서버 API 렌포드 고객 API 문서 인증과 재시도 화면](images/g-customer-api-docs/01.png)

*API 문서 위쪽에서 /api/v1 경로, 명세 버전, 인증과 재시도 규칙을 확인했다.*

## 호출 개요와 인증 방식

문서 첫 문장은 "고객 API는 /api/v1 아래에 있습니다. 전체 명세는 OpenAPI 문서에서 받을 수 있습니다."입니다. 이 글은 [API 문서 화면](https://renpod.kr/docs/api)에 적힌 내용만 다루고, OpenAPI 명세 파일의 세부 필드는 다루지 않습니다. 호출 규칙을 표로 모으면 다음과 같습니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 기본 경로 | /api/v1 |
| 명세 버전 | 2.0.0 (수정일 2026-11-10) |
| 인증 | Authorization: Bearer <접속키> |
| 키 발급 | 콘솔의 개발자 메뉴. 키 원문은 발급할 때 한 번만 표시 |
| 재시도 | 금전·자원 생성 요청에 Idempotency-Key 필요 |
| 응답 202 | 접수 상태. 자원 생성 완료로 보지 말고 작업(operation)을 조회 |
| 금액 단위 | 정수 문자열 microP (1P = 1,000,000microP) |
| 브라우저에서만 가능 | 충전, 카드 등록, 자동충전 설정, API 키 발급 |

호스트 주소는 문서에 따로 적혀 있지 않습니다. 이 글의 예시는 사이트 주소(https://renpod.kr)를 붙여 쓴 가정이며, 실제 기준 주소는 OpenAPI 명세에서 확인하세요.

![GPU 서버 API 견적 유효 시간과 금액 단위 요약](images/g-customer-api-docs/02.png)

*견적 유효 시간, 경로 수, 금액 단위를 숫자로 요약했다.*

## 주문 흐름 다섯 단계

문서의 "기본 흐름 예시"는 다섯 단계입니다. 단계마다 호출하는 경로와 문서에 적힌 핵심 규칙은 다음과 같습니다.

| 단계 | 호출 | 핵심 규칙 |
|---|---|---|
| 1. 견적 만들기 | POST /api/v1/quotes | 견적은 60초 동안 유효 |
| 2. 주문하기 | POST /api/v1/instances | Idempotency-Key 필요, aup_version 필수 |
| 3. 작업 결과 조회 | GET /api/v1/operations/<operation_id> | 결과가 UNKNOWN 이면 새로 주문하지 말고 다시 조회 |
| 4. 접속 | GET /api/v1/instances/<서버 ID>/connections | 접속 정보 조회 |
| 5. 반환 | POST .../actions/return-preview, POST .../actions/return | 미리보기의 preview_token 과 보관할 볼륨을 함께 전송 |

## 견적 요청 파라미터와 응답 필드

견적 요청 본문에는 문서의 예시 기준으로 다섯 개 항목이 있습니다. 문서는 필수 여부 표를 따로 두지 않았으므로, 필수 여부는 "예시에 등장함" 정도로만 읽어야 합니다.

| 이름 | 예시 값 | 설명(문서 예시 기준) |
|---|---|---|
| offer_id | <상품 ID> | 주문할 GPU 상품 |
| template_id | shell | 작업환경 템플릿 |
| minutes | 60 | 사용 시간(분) |
| volume_gb | 100 | 보존 디스크 용량(GB) |
| network_gb | 1 | 전송량(GB) |

설명 칸은 문서가 이름만 제시한 것을 이 글이 풀어 쓴 해석입니다. 응답 예시(201)에는 다음 항목이 있고 일부 항목은 생략돼 있다고 문서가 밝힙니다.

| 필드 | 예시 값 | 문서 설명 |
|---|---|---|
| id | <견적 ID> | 이후 주문에서 quote_id 로 사용 |
| expires_at | 2026-11-19T12:01:00.000Z | 견적 만료 시각 |
| total_micro | 1250000000 | 총액(microP 정수 문자열) |
| minutes | 60 | 견적 사용 시간 |
| aup_version | 2.0 | 지금 게시된 이용 제한 정책 버전 |
| aup_url | /acceptable-use | 정책 전문 주소 |

총액 예시를 풀어 보면 1,250,000,000microP 는 1,250P 입니다(1P = 1,000,000microP). 이 숫자는 문서 예시일 뿐 어떤 상품 기준인지는 적혀 있지 않습니다.

## 호출 예시

아래 예시는 문서의 경로와 본문을 그대로 옮기고, 키와 ID 는 자리표시로 바꾼 것입니다. 호스트는 가정입니다. 문서는 "실제 키·ID는 문서나 공유 로그에 남기지 마세요"라고 안내합니다.

```bash
curl -X POST https://renpod.kr/api/v1/quotes \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"offer_id":"<상품 ID>","template_id":"shell","minutes":60,"volume_gb":100,"network_gb":1}'
```

견적 응답의 id 와 aup_version 을 받아 주문합니다. 주문에는 Idempotency-Key 헤더가 필요하고, 같은 작업에는 같은 값을 씁니다.

```bash
curl -X POST https://renpod.kr/api/v1/instances \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: SAME_VALUE_FOR_SAME_JOB" \
  -H "Content-Type: application/json" \
  -d '{"quote_id":"<견적 ID>","name":"내 GPU 서버","ssh_key_ids":[],"aup_version":"2.0"}'
```

문서의 응답 예시(202)는 `{"instance_id":"<서버 ID>","operation_id":"<작업 ID>"}` 입니다. 202 는 접수일 뿐이므로 operation_id 로 작업을 조회합니다.

```bash
curl https://renpod.kr/api/v1/operations/OPERATION_ID \
  -H "Authorization: Bearer YOUR_API_KEY"
```

조회 결과가 UNKNOWN 이면 새로 주문하지 않고 같은 작업을 다시 조회하라고 문서가 안내합니다. 이 조회 응답의 필드 목록은 화면에 적혀 있지 않습니다.

![GPU 서버 API 견적 응답 예시와 주문하기 호출 화면](images/g-customer-api-docs/03.png)

*스크롤한 화면에서 견적 응답 예시와 주문하기 요청 예시를 확인했다.*

## 반환 단계와 이용 제한 정책 동의

반환은 두 번 호출합니다. 먼저 return-preview 를 호출해 미리보기를 받고, 그 응답의 preview_token 과 보관할 볼륨을 함께 return 에 보냅니다. 보관할 볼륨을 지정하는 항목의 이름과 형식은 문서 화면에 적혀 있지 않습니다. 반환 규칙은 요금 화면에도 있어서, 반환하면 접속이 닫히고 다음 분 구매가 멈추며 이미 시작된 시간은 초 단위로 나누어 환원하지 않는다고 안내합니다.

주문 단계에서는 이용 제한 정책 동의가 가장 눈에 띄는 규칙입니다.

- 주문 본문의 aup_version 은 필수입니다.
- 견적 응답에 담긴 버전을 그대로 보내면 금지행위에 동의한 것으로 기록됩니다.
- 값이 없거나 지금 게시된 버전과 다르면 422 AUP_CONSENT_REQUIRED 로 거절됩니다. 이때는 정책을 다시 확인하고 새 견적 응답의 aup_version 으로 다시 주문합니다.
- 문서는 정책을 위반하면 즉시 서버가 중단되고 계정이 정지되며 남은 포인트는 몰수된다고 밝힙니다.

자동화 스크립트라도 정책 전문(`aup_url`)을 사람이 한 번은 읽어야 하는 이유입니다.

## GPU 서버 API 경로 목록으로 보는 범위

문서 아래쪽 `경로 목록` 은 그룹 이름과 개수를 보여 줍니다. 합쳐 보면 21개 그룹, 64개 경로입니다.

| 영역 | 그룹(경로 수) |
|---|---|
| 주문 | offers(1), templates(1), quotes(1), instances(18), operations(1), diagnostic-consents(1) |
| 결제·포인트 | wallet(5), billing-methods(3), billing-registrations(1), auto-recharge(2) |
| 저장소 | volumes(5), backups(5), backup-quotes(1), file-jobs(1) |
| 네트워크 | network-usage(1), network-packs(3) |
| 계정·지원 | ssh-keys(3), api-keys(3), account(2), tickets(5), attachments(1) |

instances 가 18개로 가장 많아서 서버 제어 기능이 중심으로 보이지만, 각 경로의 이름과 용도는 이 화면에 나열되지 않습니다. 상세는 OpenAPI 명세에서 확인해야 합니다. 앞서 본 대로 충전, 카드 등록, 자동충전 설정, API 키 발급은 브라우저 세션에서만 할 수 있어서 wallet·billing·api-keys 그룹이 있어도 API 로 모두 처리되는 것은 아닙니다.

![GPU 서버 API 견적 주문 조회 접속 반환 호출 순서 도해](images/g-customer-api-docs/04.png)

*문서의 기본 흐름 예시 다섯 단계를 순서도로 정리했다.*

## 금액 단위와 비용 확인

API 의 금액은 microP 정수 문자열이고 1P = 1,000,000microP 입니다. 문자열이므로 코드에서 숫자로 바꿀 때 자릿수에 주의해야 합니다(예: 문서 예시 1250000000 은 1,250P). 사이트 요금 화면(https://renpod.kr/pricing)은 1P = 1원이고 충전 때만 VAT 10% 가 붙는다고 안내합니다. 요금 화면의 상품별 요율은 2026-11-30 20:30 조회 기준 81개이며, 실제 주문 금액은 견적 응답의 total_micro 로 확정됩니다. 견적은 60초 동안만 유효하니 견적 후 바로 주문해야 합니다.

## 확인되지 않은 부분

- 호스트 주소, 요청 횟수 제한, 오류 코드 전체 목록은 이 화면에 없습니다. 422 AUP_CONSENT_REQUIRED 만 문서에 적혀 있습니다.
- 견적과 주문의 필수·선택 항목 표, 응답 필드 전체 목록은 OpenAPI 명세 몫입니다.
- 접속 정보(connections) 응답의 필드는 문서에 없습니다.
- 이 글은 문서를 정리한 것이며 호출을 실제로 실행한 기록이 아닙니다.

## 이런 장면에 어울립니다 (기획 예시)

- 학습 작업이 끝나면 서버를 반환하는 스크립트를 짜서 시간 요금이 이어지지 않게 하고 싶은 개발자
- 여러 상품의 견적을 코드로 비교해 보고 싶은 팀
- 결과 조회가 UNKNOWN 일 때 중복 주문을 막는 재시도 로직을 설계하는 경우

![GPU 서버 API 호출 전 체크리스트 Idempotency-Key](images/g-customer-api-docs/05.png)

*호출 전에 확인할 다섯 가지 규칙을 체크리스트로 정리했다.*

## 자주 묻는 질문

**API 키는 어디서 발급하나요?**
콘솔의 개발자 메뉴에서 발급하며, 키 원문은 발급 때 한 번만 보여 줍니다. API 키 발급은 브라우저 세션에서만 할 수 있습니다.

**응답이 끊기면 어떻게 하나요?**
금전·자원 생성 요청에 Idempotency-Key 를 붙이고, 응답이 끊기면 같은 키와 같은 본문으로 다시 보내라고 문서가 안내합니다.

**202 응답이면 서버가 만들어진 건가요?**
아닙니다. 202 는 접수 상태이며 operation 을 조회해 결과를 확인합니다.

**견적은 얼마 동안 유효한가요?**
60초입니다.

**포인트 충전도 API 로 되나요?**
문서는 충전, 카드 등록, 자동충전 설정, API 키 발급을 브라우저 세션에서만 할 수 있다고 적고 있습니다.

## 마무리

고객 API 문서는 견적, 주문, 조회, 접속, 반환의 다섯 단계와 재시도·금액 단위 규칙이 한 화면에 모여 있는 구성입니다. [렌포드 바로가기](https://renpod.kr)에서 [API 문서](https://renpod.kr/docs/api)를 열어 OpenAPI 명세를 받고, 견적 단계부터 작은 시간(예: 60분)으로 시험해 보세요. 이 글의 내용은 2026-11-30 공개 화면 기준이며, 명세 버전이 바뀌면 달라질 수 있습니다.

#렌포드 #renpod #GPU서버API #GPU임대API #GPU클라우드API #IdempotencyKey #OpenAPI #GPU서버자동화 #클라우드GPU임대
