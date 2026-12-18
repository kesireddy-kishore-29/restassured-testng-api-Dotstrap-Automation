# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-e5fe1f9e-7a54-4c6d-8f9c-938b12537b46` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-e5083795-2325-4393-8187-5801b8f19d39` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-cc523680-0218-4a71-aa3f-4cad6c7ecb86` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-811771aa-e097-45d0-8711-e4a0904c8b82` |
| 5 | `POST /v1/accounts` | 422 | 31 | `qa-8bcd4019-f1be-4247-bec2-b8158afd0e64` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-fcd3c22e-d031-4b20-9aa8-e5518e736c09` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-9b341df0-bf01-4471-bde7-dea14d2e4eb7` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-bf96f117-a23b-412e-b464-8267508bc4f1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-41943e36-2e4e-4ebc-81f7-e73b5ae84ed4` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-7f06517d-afbc-44a1-a621-3d2144c509ce` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e5fe1f9e-7a54-4c6d-8f9c-938b12537b46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5fe1f9e-7a54-4c6d-8f9c-938b12537b46
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c1d4f417ae","displayName":"QA a7c1d4f417ae","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5fe1f9e-7a54-4c6d-8f9c-938b12537b46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 7
Location: /v1/accounts/qa-a7c1d4f417ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2a7c35ef-a9eb-4fd4-9f95-4156505b5b88","handle":"qa-a7c1d4f417ae","displayName":"QA a7c1d4f417ae","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.606984388Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e5083795-2325-4393-8187-5801b8f19d39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5083795-2325-4393-8187-5801b8f19d39
Content-Type: application/json

--- request body ---
{"handle":"qa-bf158501aef7","displayName":"QA bf158501aef7","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5083795-2325-4393-8187-5801b8f19d39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 7
Location: /v1/accounts/qa-bf158501aef7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_82d3b979-a723-4291-8061-3b2ff96249f3","handle":"qa-bf158501aef7","displayName":"QA bf158501aef7","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.655899767Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cc523680-0218-4a71-aa3f-4cad6c7ecb86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc523680-0218-4a71-aa3f-4cad6c7ecb86
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c1d4f417ae","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc523680-0218-4a71-aa3f-4cad6c7ecb86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2a7c35ef-a9eb-4fd4-9f95-4156505b5b88"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-811771aa-e097-45d0-8711-e4a0904c8b82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-811771aa-e097-45d0-8711-e4a0904c8b82
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf158501aef7","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-811771aa-e097-45d0-8711-e4a0904c8b82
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
Location: /v1/conversations/cnv_fc1cb089-b71a-430c-b939-2963a53af1c5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fc1cb089-b71a-430c-b939-2963a53af1c5","subject":"Error contract","status":"open","region":"eu","participants":["qa-a7c1d4f417ae","qa-bf158501aef7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.767868166Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-8bcd4019-f1be-4247-bec2-b8158afd0e64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bcd4019-f1be-4247-bec2-b8158afd0e64
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bcd4019-f1be-4247-bec2-b8158afd0e64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 7
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-8bcd4019-f1be-4247-bec2-b8158afd0e64","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fcd3c22e-d031-4b20-9aa8-e5518e736c09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcd3c22e-d031-4b20-9aa8-e5518e736c09
Content-Type: application/json

--- request body ---
{"handle":"qa-bf158501aef7","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcd3c22e-d031-4b20-9aa8-e5518e736c09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82d3b979-a723-4291-8061-3b2ff96249f3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b341df0-bf01-4471-bde7-dea14d2e4eb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b341df0-bf01-4471-bde7-dea14d2e4eb7
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b341df0-bf01-4471-bde7-dea14d2e4eb7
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
correlation: qa-bf96f117-a23b-412e-b464-8267508bc4f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf96f117-a23b-412e-b464-8267508bc4f1
Content-Type: application/json

--- request body ---
{"handle":"qa-bf158501aef7","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf96f117-a23b-412e-b464-8267508bc4f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bf96f117-a23b-412e-b464-8267508bc4f1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-41943e36-2e4e-4ebc-81f7-e73b5ae84ed4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41943e36-2e4e-4ebc-81f7-e73b5ae84ed4
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-41943e36-2e4e-4ebc-81f7-e73b5ae84ed4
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7f06517d-afbc-44a1-a621-3d2144c509ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f06517d-afbc-44a1-a621-3d2144c509ce
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c1d4f417ae","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f06517d-afbc-44a1-a621-3d2144c509ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7f06517d-afbc-44a1-a621-3d2144c509ce"}
```
