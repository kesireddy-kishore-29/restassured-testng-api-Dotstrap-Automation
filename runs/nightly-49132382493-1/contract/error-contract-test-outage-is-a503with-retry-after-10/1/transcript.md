# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 70 | `qa-2ffe5ff9-a37a-4249-91ec-c1c62e0862bb` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-df140862-c7b7-44fb-8e47-a268e54999b4` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-96421236-0706-4bd0-baf9-e0cb3a174184` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-a32e8fa4-ed9e-4b5f-a05c-62460c977b32` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 19 | `qa-95158985-f686-4c2e-aa60-07827f51cc7e` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-ea92c074-ee2d-41fb-b746-0d303f9b0e42` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-9b805f7b-06f7-4ae2-b427-6df7e290f557` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-249a6982-d0e3-4059-b3ba-2174b6162cf6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-fdd1003f-80d6-457e-abb0-e491d9bd6515` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-11614b81-5aea-40b3-beac-7d0841e1a66a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2ffe5ff9-a37a-4249-91ec-c1c62e0862bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ffe5ff9-a37a-4249-91ec-c1c62e0862bb
Content-Type: application/json

--- request body ---
{"handle":"qa-01bd823c9af1","displayName":"QA 01bd823c9af1","password":"****","region":"eu"}

--- response: 201 in 70 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ffe5ff9-a37a-4249-91ec-c1c62e0862bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Location: /v1/accounts/qa-01bd823c9af1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d013a2bb-4d98-4254-91bb-c0517de30b4a","handle":"qa-01bd823c9af1","displayName":"QA 01bd823c9af1","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.903172097Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-df140862-c7b7-44fb-8e47-a268e54999b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df140862-c7b7-44fb-8e47-a268e54999b4
Content-Type: application/json

--- request body ---
{"handle":"qa-07fdd6fbd7bc","displayName":"QA 07fdd6fbd7bc","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-df140862-c7b7-44fb-8e47-a268e54999b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Location: /v1/accounts/qa-07fdd6fbd7bc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06f467a3-b98e-430d-8a0e-ad677a32bb69","handle":"qa-07fdd6fbd7bc","displayName":"QA 07fdd6fbd7bc","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.975452783Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-96421236-0706-4bd0-baf9-e0cb3a174184

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96421236-0706-4bd0-baf9-e0cb3a174184
Content-Type: application/json

--- request body ---
{"handle":"qa-01bd823c9af1","password":"****"}

--- response: 200 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-96421236-0706-4bd0-baf9-e0cb3a174184
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d013a2bb-4d98-4254-91bb-c0517de30b4a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a32e8fa4-ed9e-4b5f-a05c-62460c977b32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a32e8fa4-ed9e-4b5f-a05c-62460c977b32
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-07fdd6fbd7bc","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a32e8fa4-ed9e-4b5f-a05c-62460c977b32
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
Location: /v1/conversations/cnv_d836810d-3d6c-4470-a455-e2cbf8568a8f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d836810d-3d6c-4470-a455-e2cbf8568a8f","subject":"Error contract","status":"open","region":"eu","participants":["qa-01bd823c9af1","qa-07fdd6fbd7bc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.051440810Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d836810d-3d6c-4470-a455-e2cbf8568a8f/messages
correlation: qa-95158985-f686-4c2e-aa60-07827f51cc7e

--- request headers ---
Accept: application/json
X-Fault-Key: 0937e767-b02d-4568-bf04-c7a1fe440565
X-Fault: unavailable-once
X-Correlation-Id: qa-95158985-f686-4c2e-aa60-07827f51cc7e
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95158985-f686-4c2e-aa60-07827f51cc7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_d836810d-3d6c-4470-a455-e2cbf8568a8f/messages","correlationId":"qa-95158985-f686-4c2e-aa60-07827f51cc7e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ea92c074-ee2d-41fb-b746-0d303f9b0e42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea92c074-ee2d-41fb-b746-0d303f9b0e42
Content-Type: application/json

--- request body ---
{"handle":"qa-07fdd6fbd7bc","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea92c074-ee2d-41fb-b746-0d303f9b0e42
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06f467a3-b98e-430d-8a0e-ad677a32bb69"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b805f7b-06f7-4ae2-b427-6df7e290f557

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b805f7b-06f7-4ae2-b427-6df7e290f557
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b805f7b-06f7-4ae2-b427-6df7e290f557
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
correlation: qa-249a6982-d0e3-4059-b3ba-2174b6162cf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-249a6982-d0e3-4059-b3ba-2174b6162cf6
Content-Type: application/json

--- request body ---
{"handle":"qa-07fdd6fbd7bc","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-249a6982-d0e3-4059-b3ba-2174b6162cf6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-249a6982-d0e3-4059-b3ba-2174b6162cf6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fdd1003f-80d6-457e-abb0-e491d9bd6515

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdd1003f-80d6-457e-abb0-e491d9bd6515
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fdd1003f-80d6-457e-abb0-e491d9bd6515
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
correlation: qa-11614b81-5aea-40b3-beac-7d0841e1a66a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11614b81-5aea-40b3-beac-7d0841e1a66a
Content-Type: application/json

--- request body ---
{"handle":"qa-01bd823c9af1","password":"****"}

--- response: 401 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11614b81-5aea-40b3-beac-7d0841e1a66a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-11614b81-5aea-40b3-beac-7d0841e1a66a"}
```
