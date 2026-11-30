# renpod API 개발가이드: 인증·공통 규칙·기본 흐름·오류

renpod 고객 API(`/api/v1`)를 처음 쓰는 개발자를 위한 개발가이드의 첫 문서입니다. 인증 방식, 공통 헤더, 금액 단위, 비동기 처리, 오류 형식, 견적→주문→접속→반환 기본 흐름을 다룹니다. 근거는 2026-11-30에 받은 공개 OpenAPI 명세(버전 2.0.0)와 공개 API 문서 페이지이며, 로그인이 필요한 응답은 직접 호출해 확인하지 않았습니다.

관련 문서: [README](../README.md) · [03-1 서버·주문·접속](03-1-API-서버-주문-접속.md) · [03-2 지갑·저장공간·전송량](03-2-API-지갑-저장공간-전송량.md) · [03-3 키·문의·계정](03-3-API-키-문의-계정.md) · [연동 가이드](04-연동-가이드.md) · [요금과 결제](05-요금과-결제.md)

![렌포드 GPU 서버 임대 흐름](../images/rental-flow-card.png)

## 1. 기본 정보

| 항목 | 값 |
| --- | --- |
| 서버 | `https://renpod.kr` |
| 베이스 경로 | `/api/v1` |
| 명세 | https://renpod.kr/api/v1/openapi.json (OpenAPI 3.1.0, API 버전 2.0.0) |
| 문서 페이지 | https://renpod.kr/docs/api (수정일 2026-11-10) |
| 요청·응답 형식 | JSON. 파일 첨부만 `multipart/form-data` |
| 규모 | 경로 54개, 작업(메서드) 64개 |
| 공식 SDK | 공개 문서에 없음 |

이 API는 "공개 API가 있는 범위"만 다룹니다. 서버를 만들고, 접속 정보를 받고, 반환하고, 지갑·저장공간·전송량을 조회하는 사용자 기능이 대상입니다.

## 2. 인증

| 방식 | 사용처 | 필요한 것 |
| --- | --- | --- |
| API 키(Bearer) | 스크립트·서버 연동 | `Authorization: Bearer <API 키>` |
| 브라우저 세션 | 웹 콘솔 | 쿠키 `renpod.sid`, 변경 요청에는 `X-CSRF-Token` |

- API 키는 콘솔의 개발자 메뉴에서 발급합니다. 키 원문은 발급할 때 한 번만 표시됩니다. 키 발급은 브라우저 세션에서만 할 수 있습니다.
- 세션 인증의 변경 요청(POST·DELETE)에는 `X-CSRF-Token`이 필요하고, 값은 `/api/me`의 csrf를 사용한다고 명세에 적혀 있습니다. 명세 설명이 "세션 인증의 변경 요청"으로 한정되어 있어 Bearer 키 호출에는 필요하지 않은 것으로 읽히지만, 직접 호출해 확인하지는 않았습니다.
- 인증 없이 호출하면 `401`과 `{"error":"LOGIN_REQUIRED"}`가 돌아옵니다(2026-11-30 `GET /api/v1/offers`, `GET /api/v1/templates` 확인).

### 키 범위(scope)

명세는 엔드포인트마다 필요한 범위를 `x-required-scope`로 표시합니다. 발급 시 `scopes` 배열에 필요한 범위만 지정하는 방식이 안전합니다.

| 범위 | 대상 |
| --- | --- |
| `offers:read` | 상품·템플릿 조회 |
| `instances:read` | 서버·작업·접속 정보·이벤트·지표·저장공간·백업·전송량·SSH 키 조회 |
| `instances:write` | 견적·주문, 반환·재시작·초기화, 정책 변경, SSH 키 등록·삭제 |
| `connections:write` | 접속 티켓 발급 |
| `wallet:read` | 지갑, 원장 내역, 카드 취소 조회 |
| `storage:write` | 저장공간·백업·전송량권 처리 |
| `tickets:read` / `tickets:write` | 문의 조회 / 작성 |

### 브라우저 세션 전용 작업

다음은 명세에서 보안 요구가 `session`만 허용되어 API 키로 호출할 수 없습니다.

| 분류 | 경로 |
| --- | --- |
| 충전·카드 취소 | `POST /wallet/topups`, `POST /wallet/refunds` |
| 카드 등록 | `GET·POST /billing-methods`, `DELETE /billing-methods/{id}`, `GET /billing-registrations` |
| 자동충전 | `GET·POST /auto-recharge` |
| API 키 | `GET·POST /api-keys`, `DELETE /api-keys/{id}` |
| 계정 탈퇴 | `GET·POST /account/withdrawal` |
| 진단 동의 | `POST /instances/{id}/diagnostic-consents`, `DELETE /diagnostic-consents/{id}` |

![요금을 구성하는 네 가지 항목](../images/pricing-four-cost-items.png)

## 3. 공통 요청 규칙

| 헤더 | 필수 | 설명 |
| --- | --- | --- |
| `Authorization` | 예(Bearer 사용 시) | `Bearer <API 키>` |
| `Content-Type` | 본문이 있을 때 | `application/json` |
| `Idempotency-Key` | 금전·자원 생성 요청 | 8~96자, 허용 문자 `A-Za-z0-9._:-`. 같은 작업을 재시도할 때 같은 값 사용. 같은 키에 다른 본문을 보내면 `409` |
| `X-CSRF-Token` | 세션 인증의 변경 요청 | Bearer 호출에는 필요하지 않은 것으로 읽힘(직접 확인하지 않음) |

- 응답이 끊겼을 때는 같은 키와 같은 본문으로 다시 보냅니다. 새 키로 보내면 중복 주문이 될 수 있습니다.
- 명세에서 `Idempotency-Key`가 필수로 표시된 작업은 [03-1](03-1-API-서버-주문-접속.md)~[03-3](03-3-API-키-문의-계정.md)의 표에 "멱등키" 열로 표시했습니다.

## 4. 금액 단위

금액은 정수 문자열이며 단위는 microP입니다.

| 값 | 의미 |
| --- | --- |
| `"1000000"` | 1P (= 1원) |
| `"1250000000"` | 1,250P |

JSON 숫자로 보내거나 소수를 쓰지 않습니다. 정규식 `^[0-9]+$`를 만족하는 문자열이어야 합니다. 지갑 응답의 `unit`은 `"microP"`, `micro_per_point`는 `"1000000"`입니다.

## 5. 비동기 처리와 작업 조회

| 응답 | 의미 |
| --- | --- |
| `200`, `201` | 처리 결과 |
| `202` | 접수 상태. 자원 생성·반환이 끝났다는 뜻이 아님 |

`202`를 받으면 `GET /api/v1/operations/{id}`로 결과를 조회합니다.

| 필드 | 설명 |
| --- | --- |
| `id` | 작업 ID |
| `instance_id` | 대상 서버 ID |
| `action` | 작업 종류 |
| `status` | `requested`, `applying`, `verified`, `failed`, `unknown` 중 하나 |
| `error_code` | 문자열 또는 `null` |

`status`가 `unknown`이면 새로 주문하지 말고 같은 작업을 다시 조회합니다. 파일 작업(`GET /file-jobs/{id}`)은 `state`가 `REQUESTED`, `QUIESCING`, `APPLYING`, `VERIFIED`, `FAILED`, `CANCELLED`, `UNKNOWN`이며, `UNKNOWN`은 저장소 결과를 확정하지 못한 상태이고 자동 재시도하지 않는다고 명세에 적혀 있습니다.

![윈도우 PC 임대 흐름](../images/wpc-flow-steps.png)

## 6. 오류 형식

오류 본문은 `{"error": "<오류 코드>"}` 형태입니다.

| HTTP | 명세의 설명 |
| --- | --- |
| 400 | 입력·동의·멱등키 오류 |
| 401 | 인증 필요 |
| 403 | 권한·세션·추가 인증 필요 |
| 404 | 대상 없음 |
| 409 | 본문 충돌·미리보기 만료·상태 변경 |
| 429 | 요청 한도 초과 |
| 503 | 기능 준비 중 또는 내구성 확인 대기 |
| 422 | 주문 시 이용 제한 정책 동의 버전이 없거나 다를 때 (`AUP_CONSENT_REQUIRED`, 공개 문서 기준) |

공개 문서와 명세에서 확인되는 오류 코드는 다음뿐입니다.

| 코드 | HTTP | 상황 |
| --- | --- | --- |
| `LOGIN_REQUIRED` | 401 | 인증 정보 없음(실제 호출 확인) |
| `AUP_CONSENT_REQUIRED` | 422 | `aup_version` 누락·불일치 |
| `MESSAGE_FORMAT_INVALID` | 400 | 문의 본문 서식(`body_doc`) 검증 실패 |
| `MESSAGE_IMAGE_UNSUPPORTED` | 400 | 문의 본문에 그림 포함 |

그 밖의 오류 코드 목록, 요청 한도(초당·분당 횟수)는 공개되어 있지 않습니다. `429`를 받으면 간격을 늘려 재시도하세요.

## 7. 이용 제한 정책(AUP) 동의

`POST /instances`의 `aup_version`은 필수입니다.

1. 견적 응답에 `aup_version`(현재 `"2.0"`)과 `aup_url`(`/acceptable-use`)이 들어 있습니다.
2. 정책 전문을 확인한 뒤, 그 버전 값을 주문 본문에 그대로 보내면 금지행위에 동의한 것으로 기록됩니다.
3. 값이 없거나 현재 게시 버전과 다르면 `422 {"error":"AUP_CONSENT_REQUIRED"}`로 거절됩니다. 새 견적을 만들고 응답의 `aup_version`으로 다시 주문합니다.

정책을 위반하면 서버가 즉시 중단되고 계정이 정지되며 남은 포인트가 몰수된다고 공개 문서에 명시되어 있습니다. 자동화 스크립트에서 이 값을 하드코딩하지 말고 매번 견적 응답에서 읽어 쓰세요.

![GPU 모델·지역 필터](../images/gpu-list-model-region-filter.png)

## 8. 기본 흐름

```mermaid
sequenceDiagram
  participant C as 클라이언트
  participant A as renpod API
  C->>A: POST /quotes (견적, 60초 유효)
  A-->>C: 201 id, total_micro, aup_version
  C->>A: POST /instances (Idempotency-Key)
  A-->>C: 202 instance_id, operation_id
  C->>A: GET /operations/{id} (verified까지 반복)
  C->>A: GET /instances/{id}/connections
  C->>A: POST /instances/{id}/actions/return-preview
  C->>A: POST /instances/{id}/actions/return (Idempotency-Key)
```

### 8-1. 견적

```http
POST /api/v1/quotes
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json

{"offer_id":"<상품 ID>","template_id":"shell","minutes":60,"volume_gb":100,"network_gb":1}
```

응답 예시(`201`, 공개 문서의 일부 항목 생략본):

```json
{
  "id": "<견적 ID>",
  "expires_at": "2026-11-19T12:01:00.000Z",
  "total_micro": "1250000000",
  "minutes": 60,
  "aup_version": "2.0",
  "aup_url": "/acceptable-use"
}
```

- 견적은 60초 동안 유효합니다.
- `offer_id`는 `GET /offers`, `template_id`는 `GET /templates` 응답에서 얻습니다. 두 응답의 필드 구조는 명세에 정의되어 있지 않으므로 실제 응답을 확인해 사용하세요.
- `network_gb`는 명세상 값이 `1`로 고정입니다.

### 8-2. 주문

```http
POST /api/v1/instances
Authorization: Bearer YOUR_API_KEY
Idempotency-Key: order-20261130-0001
Content-Type: application/json

{"quote_id":"<견적 ID>","name":"내 GPU 서버","ssh_key_ids":[],"aup_version":"2.0"}
```

응답(`202`):

```json
{"instance_id":"<서버 ID>","operation_id":"<작업 ID>"}
```

### 8-3. 작업 조회와 접속 정보

```http
GET /api/v1/operations/<operation_id>
GET /api/v1/instances/<서버 ID>/connections
```

`status`가 `verified`가 되면 접속 정보를 조회합니다. 접속 정보 응답의 필드는 명세에 정의되어 있지 않습니다. 웹 터미널·앱 접속은 `POST /instances/{id}/connection-tickets`로 일회용 접속권을 받습니다([03-1](03-1-API-서버-주문-접속.md)).

### 8-4. 반환

```http
POST /api/v1/instances/<서버 ID>/actions/return-preview
POST /api/v1/instances/<서버 ID>/actions/return
```

미리보기 응답의 `preview_token`과 보관할 볼륨 ID 목록(`keep_volume_ids`)을 반환 요청에 함께 보냅니다. `preview_token`은 만료될 수 있으며 만료되면 `409`입니다.

```json
{"preview_token":"<미리보기 토큰>","keep_volume_ids":[]}
```

## 9. 명세에 없는 것

| 항목 | 상태 |
| --- | --- |
| 대부분의 `200`·`201` 응답 본문 필드 | 명세는 `object`로만 정의. 정의된 응답은 `wallet`, `operations`, `file-jobs`, 몇몇 `202` 응답뿐 |
| 오류 코드 전체 목록 | 없음 |
| 요청 한도 수치 | 없음 |
| 웹훅·이벤트 푸시 | 확인되지 않음. 상태는 조회로 확인 |
| 페이지네이션 파라미터 | 명세에 쿼리 파라미터 정의 없음 |
| 샌드박스·테스트 환경 | 확인되지 않음 |

## 10. 이런 경우에 맞고, 이런 경우에는 맞지 않습니다

| 상황 | 판단 |
| --- | --- |
| 정해진 시간에 서버를 만들고 작업 후 반환하는 자동화 | 맞음(견적→주문→반환) |
| 사용 현황·잔액을 대시보드에 수집 | 맞음(`wallet:read`, `instances:read`) |
| API로 포인트 충전·자동충전 설정 | 맞지 않음. 브라우저 세션에서만 가능 |
| 이벤트를 푸시로 받아 처리 | 맞지 않음. 웹훅 확인되지 않음 |
| 응답 필드가 고정된 SDK 생성 | 주의. 응답 스키마가 대부분 정의되어 있지 않음 |

#렌포드 #renpod #렌포드API #GPU서버API #OpenAPI #GPU서버자동화 #클라우드GPU임대 #멱등키
