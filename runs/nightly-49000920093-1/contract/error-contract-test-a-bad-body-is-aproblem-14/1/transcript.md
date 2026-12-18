# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-f06c1a32-012e-44ae-a02d-cfc35f1452ae` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-31bb894d-1f57-4486-ae4c-1f42d427d7d3` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-52d2e477-870d-4f16-97f5-7ada1e58f1de` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-e9fa210f-61c9-4013-810a-82aa3091c8cf` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 13 | `qa-d3347e99-daa2-4b3d-937f-acf63dfcc977` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-55968eb5-5699-4bd9-92cc-1e0f15414e04` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-78a41dab-d562-4369-b025-c52c391089b9` |
| 8 | `POST /v1/auth/token` | 401 | 3 | `qa-19a05b22-1fe3-4ee5-94e5-ef994af17ab0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-0a1036ea-d3d9-4e48-912b-51fed26009ce` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-e49ab559-ee65-49cb-aadb-849c019663ca` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f06c1a32-012e-44ae-a02d-cfc35f1452ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f06c1a32-012e-44ae-a02d-cfc35f1452ae
Content-Type: application/json

--- request body ---
{"handle":"qa-b7b9d1c5aa24","displayName":"QA b7b9d1c5aa24","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-f06c1a32-012e-44ae-a02d-cfc35f1452ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Location: /v1/accounts/qa-b7b9d1c5aa24
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7870b1f2-adf0-48b7-9f34-552935863d8e","handle":"qa-b7b9d1c5aa24","displayName":"QA b7b9d1c5aa24","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.809028715Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-31bb894d-1f57-4486-ae4c-1f42d427d7d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31bb894d-1f57-4486-ae4c-1f42d427d7d3
Content-Type: application/json

--- request body ---
{"handle":"qa-06b62ab4e020","displayName":"QA 06b62ab4e020","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-31bb894d-1f57-4486-ae4c-1f42d427d7d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Location: /v1/accounts/qa-06b62ab4e020
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a4eb596-10f7-401c-ad70-4b3f239f86bd","handle":"qa-06b62ab4e020","displayName":"QA 06b62ab4e020","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.847782506Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-52d2e477-870d-4f16-97f5-7ada1e58f1de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52d2e477-870d-4f16-97f5-7ada1e58f1de
Content-Type: application/json

--- request body ---
{"handle":"qa-b7b9d1c5aa24","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-52d2e477-870d-4f16-97f5-7ada1e58f1de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7870b1f2-adf0-48b7-9f34-552935863d8e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e9fa210f-61c9-4013-810a-82aa3091c8cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9fa210f-61c9-4013-810a-82aa3091c8cf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-06b62ab4e020","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9fa210f-61c9-4013-810a-82aa3091c8cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/conversations/cnv_f1a212be-284f-46bf-80bb-ba9e1f79e653
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f1a212be-284f-46bf-80bb-ba9e1f79e653","subject":"Error contract","status":"open","region":"eu","participants":["qa-b7b9d1c5aa24","qa-06b62ab4e020"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.956839814Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f1a212be-284f-46bf-80bb-ba9e1f79e653/messages
correlation: qa-d3347e99-daa2-4b3d-937f-acf63dfcc977

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3347e99-daa2-4b3d-937f-acf63dfcc977
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3347e99-daa2-4b3d-937f-acf63dfcc977
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_f1a212be-284f-46bf-80bb-ba9e1f79e653/messages","correlationId":"qa-d3347e99-daa2-4b3d-937f-acf63dfcc977","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-55968eb5-5699-4bd9-92cc-1e0f15414e04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55968eb5-5699-4bd9-92cc-1e0f15414e04
Content-Type: application/json

--- request body ---
{"handle":"qa-06b62ab4e020","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-55968eb5-5699-4bd9-92cc-1e0f15414e04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a4eb596-10f7-401c-ad70-4b3f239f86bd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78a41dab-d562-4369-b025-c52c391089b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78a41dab-d562-4369-b025-c52c391089b9
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78a41dab-d562-4369-b025-c52c391089b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-19a05b22-1fe3-4ee5-94e5-ef994af17ab0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19a05b22-1fe3-4ee5-94e5-ef994af17ab0
Content-Type: application/json

--- request body ---
{"handle":"qa-06b62ab4e020","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19a05b22-1fe3-4ee5-94e5-ef994af17ab0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19a05b22-1fe3-4ee5-94e5-ef994af17ab0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a1036ea-d3d9-4e48-912b-51fed26009ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a1036ea-d3d9-4e48-912b-51fed26009ce
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a1036ea-d3d9-4e48-912b-51fed26009ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e49ab559-ee65-49cb-aadb-849c019663ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e49ab559-ee65-49cb-aadb-849c019663ca
Content-Type: application/json

--- request body ---
{"handle":"qa-b7b9d1c5aa24","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e49ab559-ee65-49cb-aadb-849c019663ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e49ab559-ee65-49cb-aadb-849c019663ca"}
```
