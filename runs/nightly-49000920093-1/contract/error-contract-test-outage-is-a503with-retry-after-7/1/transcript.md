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
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-5e92cc58-d0f2-4a6d-8f78-1f0af4e62e85` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-50802ab8-ef0b-4001-81ee-9dee094c17cf` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-c9d460dc-611b-4d53-a284-669ebfa29ebd` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-3e5ed0f9-57be-4ecd-b8bf-40f0d0acf980` |
| 5 | `GET /v1/conversations` | 503 | 10 | `qa-aa423631-7cc3-4a9a-9600-357439262e65` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-ec42c20b-8bb0-4389-9d2a-3d875982e8e7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-238aab4e-a4f5-4d67-89ab-c76734cc6f50` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-d728a7cc-5058-4d1b-b3aa-3f070abd8ce7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6d19d232-dc4d-4985-a69b-9045aa4ab9a9` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-f94fff21-1a94-496f-9195-d59d6ed66401` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5e92cc58-d0f2-4a6d-8f78-1f0af4e62e85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e92cc58-d0f2-4a6d-8f78-1f0af4e62e85
Content-Type: application/json

--- request body ---
{"handle":"qa-96393a19aa89","displayName":"QA 96393a19aa89","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e92cc58-d0f2-4a6d-8f78-1f0af4e62e85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Location: /v1/accounts/qa-96393a19aa89
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0df01e8b-dffc-4452-991b-5368b0944afc","handle":"qa-96393a19aa89","displayName":"QA 96393a19aa89","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.915873486Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-50802ab8-ef0b-4001-81ee-9dee094c17cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50802ab8-ef0b-4001-81ee-9dee094c17cf
Content-Type: application/json

--- request body ---
{"handle":"qa-af6871fea26a","displayName":"QA af6871fea26a","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-50802ab8-ef0b-4001-81ee-9dee094c17cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Location: /v1/accounts/qa-af6871fea26a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e4535f61-68ee-4ca7-a42a-0303a00b37ed","handle":"qa-af6871fea26a","displayName":"QA af6871fea26a","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.970889549Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c9d460dc-611b-4d53-a284-669ebfa29ebd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9d460dc-611b-4d53-a284-669ebfa29ebd
Content-Type: application/json

--- request body ---
{"handle":"qa-96393a19aa89","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9d460dc-611b-4d53-a284-669ebfa29ebd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0df01e8b-dffc-4452-991b-5368b0944afc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3e5ed0f9-57be-4ecd-b8bf-40f0d0acf980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e5ed0f9-57be-4ecd-b8bf-40f0d0acf980
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-af6871fea26a","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e5ed0f9-57be-4ecd-b8bf-40f0d0acf980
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
Location: /v1/conversations/cnv_0ff1cc89-2774-4f8a-a617-1dba1dc58731
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0ff1cc89-2774-4f8a-a617-1dba1dc58731","subject":"Error contract","status":"open","region":"eu","participants":["qa-96393a19aa89","qa-af6871fea26a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.059873153Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-aa423631-7cc3-4a9a-9600-357439262e65

--- request headers ---
Accept: application/json
X-Fault-Key: aae70624-36ef-4343-98c5-f95555b81076
X-Fault: unavailable-once
X-Correlation-Id: qa-aa423631-7cc3-4a9a-9600-357439262e65
Content-Type: application/json

--- response: 503 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa423631-7cc3-4a9a-9600-357439262e65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-aa423631-7cc3-4a9a-9600-357439262e65"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ec42c20b-8bb0-4389-9d2a-3d875982e8e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec42c20b-8bb0-4389-9d2a-3d875982e8e7
Content-Type: application/json

--- request body ---
{"handle":"qa-af6871fea26a","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec42c20b-8bb0-4389-9d2a-3d875982e8e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e4535f61-68ee-4ca7-a42a-0303a00b37ed"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-238aab4e-a4f5-4d67-89ab-c76734cc6f50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-238aab4e-a4f5-4d67-89ab-c76734cc6f50
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-238aab4e-a4f5-4d67-89ab-c76734cc6f50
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
correlation: qa-d728a7cc-5058-4d1b-b3aa-3f070abd8ce7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d728a7cc-5058-4d1b-b3aa-3f070abd8ce7
Content-Type: application/json

--- request body ---
{"handle":"qa-af6871fea26a","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d728a7cc-5058-4d1b-b3aa-3f070abd8ce7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d728a7cc-5058-4d1b-b3aa-3f070abd8ce7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d19d232-dc4d-4985-a69b-9045aa4ab9a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d19d232-dc4d-4985-a69b-9045aa4ab9a9
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6d19d232-dc4d-4985-a69b-9045aa4ab9a9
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
correlation: qa-f94fff21-1a94-496f-9195-d59d6ed66401

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f94fff21-1a94-496f-9195-d59d6ed66401
Content-Type: application/json

--- request body ---
{"handle":"qa-96393a19aa89","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f94fff21-1a94-496f-9195-d59d6ed66401
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f94fff21-1a94-496f-9195-d59d6ed66401"}
```
