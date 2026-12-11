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
| 1 | `POST /v1/accounts` | 201 | 66 | `qa-61501013-bda6-42f7-9f5e-cf6fb703c945` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-5e5c457d-d037-4bcf-96c1-af5d3e79c37d` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-84ec3ab8-817c-4443-8a0b-5010d3ef0098` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-96936e87-2917-45e8-b325-254921eb3ff5` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 20 | `qa-018e9251-5b51-4201-85bf-d2da2fee2b9c` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-16aa1e82-1a27-408d-ab8b-abf142e7a3aa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-2fc6f0bd-1b8a-452c-b32a-48bc18e5ab5d` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-1ff32dc3-9c88-4251-adc5-070b22cae562` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-16e2ac04-bcc4-46d2-82e5-b5c41912db26` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-72daaaa6-afe9-4ee0-b51d-15eb03e40c62` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-61501013-bda6-42f7-9f5e-cf6fb703c945

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61501013-bda6-42f7-9f5e-cf6fb703c945
Content-Type: application/json

--- request body ---
{"handle":"qa-80b40a172613","displayName":"QA 80b40a172613","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-61501013-bda6-42f7-9f5e-cf6fb703c945
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Location: /v1/accounts/qa-80b40a172613
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2f4092d2-fc5f-485b-8381-6976a2a9b22f","handle":"qa-80b40a172613","displayName":"QA 80b40a172613","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.576500370Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e5c457d-d037-4bcf-96c1-af5d3e79c37d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e5c457d-d037-4bcf-96c1-af5d3e79c37d
Content-Type: application/json

--- request body ---
{"handle":"qa-cccb9bd11711","displayName":"QA cccb9bd11711","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e5c457d-d037-4bcf-96c1-af5d3e79c37d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Location: /v1/accounts/qa-cccb9bd11711
X-Served-Region: eu
Content-Length: 181

{"id":"acc_28a15086-cf57-4273-b0ee-84c6aa6f8bd1","handle":"qa-cccb9bd11711","displayName":"QA cccb9bd11711","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.637227476Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-84ec3ab8-817c-4443-8a0b-5010d3ef0098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84ec3ab8-817c-4443-8a0b-5010d3ef0098
Content-Type: application/json

--- request body ---
{"handle":"qa-80b40a172613","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-84ec3ab8-817c-4443-8a0b-5010d3ef0098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2f4092d2-fc5f-485b-8381-6976a2a9b22f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-96936e87-2917-45e8-b325-254921eb3ff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96936e87-2917-45e8-b325-254921eb3ff5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cccb9bd11711","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-96936e87-2917-45e8-b325-254921eb3ff5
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
Location: /v1/conversations/cnv_dc8d7d14-bbda-4a43-b8a0-de6d26f02d47
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dc8d7d14-bbda-4a43-b8a0-de6d26f02d47","subject":"Error contract","status":"open","region":"eu","participants":["qa-80b40a172613","qa-cccb9bd11711"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.687172580Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_dc8d7d14-bbda-4a43-b8a0-de6d26f02d47/messages
correlation: qa-018e9251-5b51-4201-85bf-d2da2fee2b9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-018e9251-5b51-4201-85bf-d2da2fee2b9c
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-018e9251-5b51-4201-85bf-d2da2fee2b9c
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_dc8d7d14-bbda-4a43-b8a0-de6d26f02d47/messages","correlationId":"qa-018e9251-5b51-4201-85bf-d2da2fee2b9c","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-16aa1e82-1a27-408d-ab8b-abf142e7a3aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16aa1e82-1a27-408d-ab8b-abf142e7a3aa
Content-Type: application/json

--- request body ---
{"handle":"qa-cccb9bd11711","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-16aa1e82-1a27-408d-ab8b-abf142e7a3aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_28a15086-cf57-4273-b0ee-84c6aa6f8bd1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2fc6f0bd-1b8a-452c-b32a-48bc18e5ab5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fc6f0bd-1b8a-452c-b32a-48bc18e5ab5d
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2fc6f0bd-1b8a-452c-b32a-48bc18e5ab5d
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
correlation: qa-1ff32dc3-9c88-4251-adc5-070b22cae562

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ff32dc3-9c88-4251-adc5-070b22cae562
Content-Type: application/json

--- request body ---
{"handle":"qa-cccb9bd11711","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ff32dc3-9c88-4251-adc5-070b22cae562
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1ff32dc3-9c88-4251-adc5-070b22cae562"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16e2ac04-bcc4-46d2-82e5-b5c41912db26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16e2ac04-bcc4-46d2-82e5-b5c41912db26
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16e2ac04-bcc4-46d2-82e5-b5c41912db26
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
correlation: qa-72daaaa6-afe9-4ee0-b51d-15eb03e40c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72daaaa6-afe9-4ee0-b51d-15eb03e40c62
Content-Type: application/json

--- request body ---
{"handle":"qa-80b40a172613","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72daaaa6-afe9-4ee0-b51d-15eb03e40c62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72daaaa6-afe9-4ee0-b51d-15eb03e40c62"}
```
