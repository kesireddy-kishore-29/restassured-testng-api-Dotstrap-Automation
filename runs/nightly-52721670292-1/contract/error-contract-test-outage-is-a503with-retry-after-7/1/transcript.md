# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-dfde5395-469e-4283-b1c8-aafda591215e` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-525a3d9d-70ce-420f-be9b-709f3e97b97b` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-553b5ba5-907e-49fb-914d-f3f7cfd7eb98` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-442ec1cf-f1ae-4eb6-8c87-a9a380bee8a4` |
| 5 | `GET /v1/conversations` | 503 | 21 | `qa-96d18d5a-8ec4-454c-ae55-44f9aca426e5` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-60e84d68-88ff-467f-8434-72197dc25982` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-984eab11-e806-4443-af23-adcc8caa83d4` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-658f3e74-19d0-4c4f-ad72-e5d1d4e8b190` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-94803094-220a-426f-a0b1-dfcc708f7278` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-52cd0df3-c815-443f-b028-4436f943eced` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dfde5395-469e-4283-b1c8-aafda591215e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfde5395-469e-4283-b1c8-aafda591215e
Content-Type: application/json

--- request body ---
{"handle":"qa-883ef319b966","displayName":"QA 883ef319b966","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfde5395-469e-4283-b1c8-aafda591215e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 9
Location: /v1/accounts/qa-883ef319b966
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4f3fb4ea-0296-4e30-b517-7d5d1a6cb524","handle":"qa-883ef319b966","displayName":"QA 883ef319b966","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.058777990Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-525a3d9d-70ce-420f-be9b-709f3e97b97b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-525a3d9d-70ce-420f-be9b-709f3e97b97b
Content-Type: application/json

--- request body ---
{"handle":"qa-0eb334843542","displayName":"QA 0eb334843542","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-525a3d9d-70ce-420f-be9b-709f3e97b97b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 9
Location: /v1/accounts/qa-0eb334843542
X-Served-Region: eu
Content-Length: 181

{"id":"acc_05730a85-d9a2-4ac5-866a-b42fec812b07","handle":"qa-0eb334843542","displayName":"QA 0eb334843542","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.108774421Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-553b5ba5-907e-49fb-914d-f3f7cfd7eb98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-553b5ba5-907e-49fb-914d-f3f7cfd7eb98
Content-Type: application/json

--- request body ---
{"handle":"qa-883ef319b966","password":"****"}

--- response: 200 in 40 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-553b5ba5-907e-49fb-914d-f3f7cfd7eb98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4f3fb4ea-0296-4e30-b517-7d5d1a6cb524"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-442ec1cf-f1ae-4eb6-8c87-a9a380bee8a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-442ec1cf-f1ae-4eb6-8c87-a9a380bee8a4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0eb334843542","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-442ec1cf-f1ae-4eb6-8c87-a9a380bee8a4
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
Location: /v1/conversations/cnv_93118d34-7a53-434c-8704-26d51a06e6cd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_93118d34-7a53-434c-8704-26d51a06e6cd","subject":"Error contract","status":"open","region":"eu","participants":["qa-883ef319b966","qa-0eb334843542"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.193704774Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-96d18d5a-8ec4-454c-ae55-44f9aca426e5

--- request headers ---
Accept: application/json
X-Fault-Key: f3c76939-f755-4e25-bd04-b27d33ec5c9a
X-Fault: unavailable-once
X-Correlation-Id: qa-96d18d5a-8ec4-454c-ae55-44f9aca426e5
Content-Type: application/json

--- response: 503 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96d18d5a-8ec4-454c-ae55-44f9aca426e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-96d18d5a-8ec4-454c-ae55-44f9aca426e5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-60e84d68-88ff-467f-8434-72197dc25982

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60e84d68-88ff-467f-8434-72197dc25982
Content-Type: application/json

--- request body ---
{"handle":"qa-0eb334843542","password":"****"}

--- response: 200 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-60e84d68-88ff-467f-8434-72197dc25982
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_05730a85-d9a2-4ac5-866a-b42fec812b07"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-984eab11-e806-4443-af23-adcc8caa83d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-984eab11-e806-4443-af23-adcc8caa83d4
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-984eab11-e806-4443-af23-adcc8caa83d4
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
correlation: qa-658f3e74-19d0-4c4f-ad72-e5d1d4e8b190

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-658f3e74-19d0-4c4f-ad72-e5d1d4e8b190
Content-Type: application/json

--- request body ---
{"handle":"qa-0eb334843542","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-658f3e74-19d0-4c4f-ad72-e5d1d4e8b190
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-658f3e74-19d0-4c4f-ad72-e5d1d4e8b190"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-94803094-220a-426f-a0b1-dfcc708f7278

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94803094-220a-426f-a0b1-dfcc708f7278
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-94803094-220a-426f-a0b1-dfcc708f7278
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
correlation: qa-52cd0df3-c815-443f-b028-4436f943eced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52cd0df3-c815-443f-b028-4436f943eced
Content-Type: application/json

--- request body ---
{"handle":"qa-883ef319b966","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52cd0df3-c815-443f-b028-4436f943eced
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-52cd0df3-c815-443f-b028-4436f943eced"}
```
