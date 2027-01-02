# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 69 | `qa-acfa6fd0-557e-4260-86ae-fc034ad90470` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-1c6d8333-76bc-41a0-8097-6a8daf4e4e05` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-ec5d922f-303a-4afb-a9ab-32cd410da8e2` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-383d853d-c0a3-4c66-a61d-05b28bc9bedc` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 21 | `qa-e7770d5e-8fd0-492d-abf5-73add75b1831` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-98da2b2f-765f-43cf-af24-17cd55031b1e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-8fe5fc77-bab0-4c51-b136-cf3dbc817037` |
| 8 | `POST /v1/auth/token` | 401 | 62 | `qa-9d15200c-6bf3-4194-bc14-0d6e4aa48958` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-2b917ed9-fe12-467d-a807-8a4b1759c25e` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-caaf5dc6-51ae-4e24-a5ce-d8b091e5a0ed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-acfa6fd0-557e-4260-86ae-fc034ad90470

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acfa6fd0-557e-4260-86ae-fc034ad90470
Content-Type: application/json

--- request body ---
{"handle":"qa-c797b66263b2","displayName":"QA c797b66263b2","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-acfa6fd0-557e-4260-86ae-fc034ad90470
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 9
Location: /v1/accounts/qa-c797b66263b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a6eda1a-649b-49dc-affe-19c91a4389b4","handle":"qa-c797b66263b2","displayName":"QA c797b66263b2","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.526494786Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1c6d8333-76bc-41a0-8097-6a8daf4e4e05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c6d8333-76bc-41a0-8097-6a8daf4e4e05
Content-Type: application/json

--- request body ---
{"handle":"qa-4655e62bfee7","displayName":"QA 4655e62bfee7","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c6d8333-76bc-41a0-8097-6a8daf4e4e05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 9
Location: /v1/accounts/qa-4655e62bfee7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c21510de-7210-4f91-983a-a1d146cc6746","handle":"qa-4655e62bfee7","displayName":"QA 4655e62bfee7","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.567139001Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ec5d922f-303a-4afb-a9ab-32cd410da8e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec5d922f-303a-4afb-a9ab-32cd410da8e2
Content-Type: application/json

--- request body ---
{"handle":"qa-c797b66263b2","password":"****"}

--- response: 200 in 27 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec5d922f-303a-4afb-a9ab-32cd410da8e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a6eda1a-649b-49dc-affe-19c91a4389b4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-383d853d-c0a3-4c66-a61d-05b28bc9bedc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-383d853d-c0a3-4c66-a61d-05b28bc9bedc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4655e62bfee7","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-383d853d-c0a3-4c66-a61d-05b28bc9bedc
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
Location: /v1/conversations/cnv_1230c9f9-818d-463b-9d72-d8a9520b7c13
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1230c9f9-818d-463b-9d72-d8a9520b7c13","subject":"Error contract","status":"open","region":"eu","participants":["qa-c797b66263b2","qa-4655e62bfee7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.648107094Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-c797b66263b2
correlation: qa-e7770d5e-8fd0-492d-abf5-73add75b1831

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 922ff3dc-52c2-4778-987f-c6b7da67fd37
X-Correlation-Id: qa-e7770d5e-8fd0-492d-abf5-73add75b1831
Content-Type: application/json

--- response: 503 in 21 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7770d5e-8fd0-492d-abf5-73add75b1831
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-c797b66263b2","correlationId":"qa-e7770d5e-8fd0-492d-abf5-73add75b1831"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-98da2b2f-765f-43cf-af24-17cd55031b1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98da2b2f-765f-43cf-af24-17cd55031b1e
Content-Type: application/json

--- request body ---
{"handle":"qa-4655e62bfee7","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-98da2b2f-765f-43cf-af24-17cd55031b1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c21510de-7210-4f91-983a-a1d146cc6746"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8fe5fc77-bab0-4c51-b136-cf3dbc817037

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fe5fc77-bab0-4c51-b136-cf3dbc817037
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8fe5fc77-bab0-4c51-b136-cf3dbc817037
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
correlation: qa-9d15200c-6bf3-4194-bc14-0d6e4aa48958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d15200c-6bf3-4194-bc14-0d6e4aa48958
Content-Type: application/json

--- request body ---
{"handle":"qa-4655e62bfee7","password":"****"}

--- response: 401 in 62 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d15200c-6bf3-4194-bc14-0d6e4aa48958
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d15200c-6bf3-4194-bc14-0d6e4aa48958"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b917ed9-fe12-467d-a807-8a4b1759c25e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b917ed9-fe12-467d-a807-8a4b1759c25e
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b917ed9-fe12-467d-a807-8a4b1759c25e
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
correlation: qa-caaf5dc6-51ae-4e24-a5ce-d8b091e5a0ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caaf5dc6-51ae-4e24-a5ce-d8b091e5a0ed
Content-Type: application/json

--- request body ---
{"handle":"qa-c797b66263b2","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-caaf5dc6-51ae-4e24-a5ce-d8b091e5a0ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-caaf5dc6-51ae-4e24-a5ce-d8b091e5a0ed"}
```
