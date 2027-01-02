# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-b61674f9-c4d6-4990-a6ea-d2a28196b1f2` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-444e137d-2900-47ad-9d69-0d62f4737d46` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-f7f666df-c242-4e37-9698-4415a743f0c8` |
| 4 | `POST /v1/conversations` | 201 | 31 | `qa-a65273e8-4829-49d5-86fe-87cd578c5084` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 30 | `qa-8a47ed18-6483-4c8a-92e6-77b599ec1e6e` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-b8d995f2-c16c-4658-a13e-70d5ce5ff20e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-28c85327-55b9-41ae-8f59-07a8b3996f9b` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-9687c63b-105c-450d-a958-5cb6725aab7b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-0a6847d0-cb3f-4cb4-9ca8-ba5ab11bca23` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-29fe2cee-b811-4c9d-9ca0-84cfbbc59515` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b61674f9-c4d6-4990-a6ea-d2a28196b1f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b61674f9-c4d6-4990-a6ea-d2a28196b1f2
Content-Type: application/json

--- request body ---
{"handle":"qa-29e1a595c91c","displayName":"QA 29e1a595c91c","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-b61674f9-c4d6-4990-a6ea-d2a28196b1f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Location: /v1/accounts/qa-29e1a595c91c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d766bc8-f055-4f63-9ea9-e4f3f826ab67","handle":"qa-29e1a595c91c","displayName":"QA 29e1a595c91c","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.086299148Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-444e137d-2900-47ad-9d69-0d62f4737d46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-444e137d-2900-47ad-9d69-0d62f4737d46
Content-Type: application/json

--- request body ---
{"handle":"qa-cc8789766266","displayName":"QA cc8789766266","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-444e137d-2900-47ad-9d69-0d62f4737d46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Location: /v1/accounts/qa-cc8789766266
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f866fb97-c964-4a4d-abf1-491ce87820f1","handle":"qa-cc8789766266","displayName":"QA cc8789766266","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.134663335Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f7f666df-c242-4e37-9698-4415a743f0c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7f666df-c242-4e37-9698-4415a743f0c8
Content-Type: application/json

--- request body ---
{"handle":"qa-29e1a595c91c","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7f666df-c242-4e37-9698-4415a743f0c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d766bc8-f055-4f63-9ea9-e4f3f826ab67"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a65273e8-4829-49d5-86fe-87cd578c5084

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a65273e8-4829-49d5-86fe-87cd578c5084
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cc8789766266","subject":"Error contract","message":"Hi"}

--- response: 201 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a65273e8-4829-49d5-86fe-87cd578c5084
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
Location: /v1/conversations/cnv_ae922d75-b6ba-442e-90bc-2356a4b24029
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ae922d75-b6ba-442e-90bc-2356a4b24029","subject":"Error contract","status":"open","region":"eu","participants":["qa-29e1a595c91c","qa-cc8789766266"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.233567908Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ae922d75-b6ba-442e-90bc-2356a4b24029/messages
correlation: qa-8a47ed18-6483-4c8a-92e6-77b599ec1e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a47ed18-6483-4c8a-92e6-77b599ec1e6e
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a47ed18-6483-4c8a-92e6-77b599ec1e6e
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_ae922d75-b6ba-442e-90bc-2356a4b24029/messages","correlationId":"qa-8a47ed18-6483-4c8a-92e6-77b599ec1e6e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b8d995f2-c16c-4658-a13e-70d5ce5ff20e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8d995f2-c16c-4658-a13e-70d5ce5ff20e
Content-Type: application/json

--- request body ---
{"handle":"qa-cc8789766266","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8d995f2-c16c-4658-a13e-70d5ce5ff20e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f866fb97-c964-4a4d-abf1-491ce87820f1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28c85327-55b9-41ae-8f59-07a8b3996f9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28c85327-55b9-41ae-8f59-07a8b3996f9b
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28c85327-55b9-41ae-8f59-07a8b3996f9b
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
correlation: qa-9687c63b-105c-450d-a958-5cb6725aab7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9687c63b-105c-450d-a958-5cb6725aab7b
Content-Type: application/json

--- request body ---
{"handle":"qa-cc8789766266","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9687c63b-105c-450d-a958-5cb6725aab7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9687c63b-105c-450d-a958-5cb6725aab7b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a6847d0-cb3f-4cb4-9ca8-ba5ab11bca23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a6847d0-cb3f-4cb4-9ca8-ba5ab11bca23
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a6847d0-cb3f-4cb4-9ca8-ba5ab11bca23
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
correlation: qa-29fe2cee-b811-4c9d-9ca0-84cfbbc59515

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29fe2cee-b811-4c9d-9ca0-84cfbbc59515
Content-Type: application/json

--- request body ---
{"handle":"qa-29e1a595c91c","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29fe2cee-b811-4c9d-9ca0-84cfbbc59515
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-29fe2cee-b811-4c9d-9ca0-84cfbbc59515"}
```
