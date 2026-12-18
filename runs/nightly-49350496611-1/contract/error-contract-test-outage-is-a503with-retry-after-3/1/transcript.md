# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-b2265eb1-5824-42b7-9b3d-568ae2989cb5` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-7a7af2b6-f5e7-4ca3-a190-16266d23a5d6` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-f1cd2221-481d-4b15-95c5-08bf793b5c9b` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-c92a407f-6abb-4b40-960d-79923479fc15` |
| 5 | `PATCH /v1/accounts/me` | 503 | 24 | `qa-ac82cec5-bc73-4467-8976-580f6ef572bd` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-b9836215-bce8-4c21-89f3-8773d0042bfa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-a46ee9a2-267b-42d0-af6f-c46791ba68b5` |
| 8 | `POST /v1/auth/token` | 401 | 57 | `qa-2f0e0578-926a-4b43-bd4a-d2b44886488c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-54933dc8-8e4f-4a7c-a82e-fd65b501d5e6` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-1e9a899d-74c2-418d-808c-6c96e17a5324` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b2265eb1-5824-42b7-9b3d-568ae2989cb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2265eb1-5824-42b7-9b3d-568ae2989cb5
Content-Type: application/json

--- request body ---
{"handle":"qa-87463095468d","displayName":"QA 87463095468d","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2265eb1-5824-42b7-9b3d-568ae2989cb5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-87463095468d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce742303-b598-4bfb-8f4d-96809cd68f30","handle":"qa-87463095468d","displayName":"QA 87463095468d","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.917339162Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7a7af2b6-f5e7-4ca3-a190-16266d23a5d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a7af2b6-f5e7-4ca3-a190-16266d23a5d6
Content-Type: application/json

--- request body ---
{"handle":"qa-faae8310558f","displayName":"QA faae8310558f","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a7af2b6-f5e7-4ca3-a190-16266d23a5d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-faae8310558f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_529a9465-a36d-4d64-b2aa-1d3a7a1e68eb","handle":"qa-faae8310558f","displayName":"QA faae8310558f","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.944453187Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f1cd2221-481d-4b15-95c5-08bf793b5c9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1cd2221-481d-4b15-95c5-08bf793b5c9b
Content-Type: application/json

--- request body ---
{"handle":"qa-87463095468d","password":"****"}

--- response: 200 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1cd2221-481d-4b15-95c5-08bf793b5c9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce742303-b598-4bfb-8f4d-96809cd68f30"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c92a407f-6abb-4b40-960d-79923479fc15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c92a407f-6abb-4b40-960d-79923479fc15
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-faae8310558f","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c92a407f-6abb-4b40-960d-79923479fc15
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
Location: /v1/conversations/cnv_0f70c341-1542-455b-b710-0eb0fa82026d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0f70c341-1542-455b-b710-0eb0fa82026d","subject":"Error contract","status":"open","region":"eu","participants":["qa-87463095468d","qa-faae8310558f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.033376338Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ac82cec5-bc73-4467-8976-580f6ef572bd

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f976580b-69ae-45e5-987c-d9d77eb1c0aa
X-Correlation-Id: qa-ac82cec5-bc73-4467-8976-580f6ef572bd
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac82cec5-bc73-4467-8976-580f6ef572bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-ac82cec5-bc73-4467-8976-580f6ef572bd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b9836215-bce8-4c21-89f3-8773d0042bfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9836215-bce8-4c21-89f3-8773d0042bfa
Content-Type: application/json

--- request body ---
{"handle":"qa-faae8310558f","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9836215-bce8-4c21-89f3-8773d0042bfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_529a9465-a36d-4d64-b2aa-1d3a7a1e68eb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a46ee9a2-267b-42d0-af6f-c46791ba68b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a46ee9a2-267b-42d0-af6f-c46791ba68b5
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a46ee9a2-267b-42d0-af6f-c46791ba68b5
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
correlation: qa-2f0e0578-926a-4b43-bd4a-d2b44886488c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f0e0578-926a-4b43-bd4a-d2b44886488c
Content-Type: application/json

--- request body ---
{"handle":"qa-faae8310558f","password":"****"}

--- response: 401 in 57 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f0e0578-926a-4b43-bd4a-d2b44886488c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f0e0578-926a-4b43-bd4a-d2b44886488c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-54933dc8-8e4f-4a7c-a82e-fd65b501d5e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54933dc8-8e4f-4a7c-a82e-fd65b501d5e6
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-54933dc8-8e4f-4a7c-a82e-fd65b501d5e6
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
correlation: qa-1e9a899d-74c2-418d-808c-6c96e17a5324

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e9a899d-74c2-418d-808c-6c96e17a5324
Content-Type: application/json

--- request body ---
{"handle":"qa-87463095468d","password":"****"}

--- response: 401 in 38 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e9a899d-74c2-418d-808c-6c96e17a5324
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e9a899d-74c2-418d-808c-6c96e17a5324"}
```
