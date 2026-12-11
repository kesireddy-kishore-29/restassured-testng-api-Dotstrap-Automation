# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-281080a4-24f1-473e-aca1-9dc16b8de32b` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-c9559cd2-680b-4e09-9d15-962e8aaa6dfb` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-304eb9fb-ed9a-419c-960d-a8f8ac88e28f` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-c604ffb6-2f1e-47e0-87b2-6bc1a2656c55` |
| 5 | `POST /v1/conversations` | 422 | 14 | `qa-ce536f04-eb47-4d91-84c1-3332e0ba5efe` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-4efe7355-1760-4441-b204-7717dd96e7fd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-b9c5f513-a39d-49e1-ab83-149c52fd0380` |
| 8 | `POST /v1/auth/token` | 401 | 40 | `qa-ddd340f7-90eb-4e7c-b711-b9bb52233a72` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-69a5b734-01ec-42ee-aead-60640fed63f8` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-ea2ad4de-fff4-4c4a-8b5e-ac4d735699aa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-281080a4-24f1-473e-aca1-9dc16b8de32b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-281080a4-24f1-473e-aca1-9dc16b8de32b
Content-Type: application/json

--- request body ---
{"handle":"qa-393732081ff6","displayName":"QA 393732081ff6","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-281080a4-24f1-473e-aca1-9dc16b8de32b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Location: /v1/accounts/qa-393732081ff6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01fd55f5-a770-40c5-9bdc-20eab16dd0ce","handle":"qa-393732081ff6","displayName":"QA 393732081ff6","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.154297564Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c9559cd2-680b-4e09-9d15-962e8aaa6dfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9559cd2-680b-4e09-9d15-962e8aaa6dfb
Content-Type: application/json

--- request body ---
{"handle":"qa-35d4067c0fc8","displayName":"QA 35d4067c0fc8","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9559cd2-680b-4e09-9d15-962e8aaa6dfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Location: /v1/accounts/qa-35d4067c0fc8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_544ef4ce-e9ba-40c2-a6d7-b54051cf123e","handle":"qa-35d4067c0fc8","displayName":"QA 35d4067c0fc8","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.187932093Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-304eb9fb-ed9a-419c-960d-a8f8ac88e28f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-304eb9fb-ed9a-419c-960d-a8f8ac88e28f
Content-Type: application/json

--- request body ---
{"handle":"qa-393732081ff6","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-304eb9fb-ed9a-419c-960d-a8f8ac88e28f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01fd55f5-a770-40c5-9bdc-20eab16dd0ce"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c604ffb6-2f1e-47e0-87b2-6bc1a2656c55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c604ffb6-2f1e-47e0-87b2-6bc1a2656c55
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-35d4067c0fc8","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c604ffb6-2f1e-47e0-87b2-6bc1a2656c55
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
Location: /v1/conversations/cnv_97c416d9-7409-45c1-9792-244036eadb4a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_97c416d9-7409-45c1-9792-244036eadb4a","subject":"Error contract","status":"open","region":"eu","participants":["qa-393732081ff6","qa-35d4067c0fc8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.249073991Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ce536f04-eb47-4d91-84c1-3332e0ba5efe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce536f04-eb47-4d91-84c1-3332e0ba5efe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-35d4067c0fc8","subject":" ","message":"Hi"}

--- response: 422 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce536f04-eb47-4d91-84c1-3332e0ba5efe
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-ce536f04-eb47-4d91-84c1-3332e0ba5efe","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4efe7355-1760-4441-b204-7717dd96e7fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4efe7355-1760-4441-b204-7717dd96e7fd
Content-Type: application/json

--- request body ---
{"handle":"qa-35d4067c0fc8","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-4efe7355-1760-4441-b204-7717dd96e7fd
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_544ef4ce-e9ba-40c2-a6d7-b54051cf123e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9c5f513-a39d-49e1-ab83-149c52fd0380

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9c5f513-a39d-49e1-ab83-149c52fd0380
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9c5f513-a39d-49e1-ab83-149c52fd0380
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
correlation: qa-ddd340f7-90eb-4e7c-b711-b9bb52233a72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddd340f7-90eb-4e7c-b711-b9bb52233a72
Content-Type: application/json

--- request body ---
{"handle":"qa-35d4067c0fc8","password":"****"}

--- response: 401 in 40 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ddd340f7-90eb-4e7c-b711-b9bb52233a72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ddd340f7-90eb-4e7c-b711-b9bb52233a72"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69a5b734-01ec-42ee-aead-60640fed63f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69a5b734-01ec-42ee-aead-60640fed63f8
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69a5b734-01ec-42ee-aead-60640fed63f8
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
correlation: qa-ea2ad4de-fff4-4c4a-8b5e-ac4d735699aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea2ad4de-fff4-4c4a-8b5e-ac4d735699aa
Content-Type: application/json

--- request body ---
{"handle":"qa-393732081ff6","password":"****"}

--- response: 401 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea2ad4de-fff4-4c4a-8b5e-ac4d735699aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ea2ad4de-fff4-4c4a-8b5e-ac4d735699aa"}
```
