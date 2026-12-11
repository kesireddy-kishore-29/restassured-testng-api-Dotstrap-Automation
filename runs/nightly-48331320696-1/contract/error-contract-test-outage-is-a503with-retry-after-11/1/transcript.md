# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-eeb6db95-d381-4cfe-8e2d-9f0d0bdfa86d` |
| 2 | `POST /v1/accounts` | 201 | 5 | `qa-1d79ac7b-3419-4edc-a7e8-20e311c5fcd4` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-e65126d0-8788-43c9-8eaf-a591991c0454` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-56b6e8ec-a408-4469-9bca-5845425ced07` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 8 | `qa-3f550346-74d4-4ff7-b732-fbbce2779ea3` |
| 6 | `POST /v1/auth/token` | 200 | 9 | `qa-a9f1ab21-7867-45b1-ab56-7481aaa0574e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-af197350-72ac-487e-a3a9-0c618d598408` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-0d81d193-6e49-446d-829b-7f585946dbb3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-863b32c5-c206-4fa5-9a98-f0552d0cc48a` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-c377120d-d908-4005-9a2a-fb2493d8f23e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-eeb6db95-d381-4cfe-8e2d-9f0d0bdfa86d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeb6db95-d381-4cfe-8e2d-9f0d0bdfa86d
Content-Type: application/json

--- request body ---
{"handle":"qa-ffb9946493da","displayName":"QA ffb9946493da","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-eeb6db95-d381-4cfe-8e2d-9f0d0bdfa86d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Location: /v1/accounts/qa-ffb9946493da
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c1e1b256-82af-43b7-bb8d-54d919e714ea","handle":"qa-ffb9946493da","displayName":"QA ffb9946493da","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.782234745Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1d79ac7b-3419-4edc-a7e8-20e311c5fcd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d79ac7b-3419-4edc-a7e8-20e311c5fcd4
Content-Type: application/json

--- request body ---
{"handle":"qa-d45e8077407a","displayName":"QA d45e8077407a","password":"****","region":"eu"}

--- response: 201 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d79ac7b-3419-4edc-a7e8-20e311c5fcd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Location: /v1/accounts/qa-d45e8077407a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8b7bf99b-bed0-4b24-a528-2538bb1d60c7","handle":"qa-d45e8077407a","displayName":"QA d45e8077407a","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.794707669Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e65126d0-8788-43c9-8eaf-a591991c0454

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e65126d0-8788-43c9-8eaf-a591991c0454
Content-Type: application/json

--- request body ---
{"handle":"qa-ffb9946493da","password":"****"}

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e65126d0-8788-43c9-8eaf-a591991c0454
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1e1b256-82af-43b7-bb8d-54d919e714ea"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-56b6e8ec-a408-4469-9bca-5845425ced07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56b6e8ec-a408-4469-9bca-5845425ced07
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d45e8077407a","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-56b6e8ec-a408-4469-9bca-5845425ced07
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
Location: /v1/conversations/cnv_095fc7d9-44be-4583-9d3f-874da08095ea
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_095fc7d9-44be-4583-9d3f-874da08095ea","subject":"Error contract","status":"open","region":"eu","participants":["qa-ffb9946493da","qa-d45e8077407a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.820379263Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_095fc7d9-44be-4583-9d3f-874da08095ea/read
correlation: qa-3f550346-74d4-4ff7-b732-fbbce2779ea3

--- request headers ---
Accept: application/json
X-Fault-Key: a7061cc8-41b1-4324-9dba-65d17d4ee668
X-Fault: unavailable-once
X-Correlation-Id: qa-3f550346-74d4-4ff7-b732-fbbce2779ea3
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f550346-74d4-4ff7-b732-fbbce2779ea3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_095fc7d9-44be-4583-9d3f-874da08095ea/read","correlationId":"qa-3f550346-74d4-4ff7-b732-fbbce2779ea3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a9f1ab21-7867-45b1-ab56-7481aaa0574e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9f1ab21-7867-45b1-ab56-7481aaa0574e
Content-Type: application/json

--- request body ---
{"handle":"qa-d45e8077407a","password":"****"}

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9f1ab21-7867-45b1-ab56-7481aaa0574e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b7bf99b-bed0-4b24-a528-2538bb1d60c7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af197350-72ac-487e-a3a9-0c618d598408

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af197350-72ac-487e-a3a9-0c618d598408
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af197350-72ac-487e-a3a9-0c618d598408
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
correlation: qa-0d81d193-6e49-446d-829b-7f585946dbb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d81d193-6e49-446d-829b-7f585946dbb3
Content-Type: application/json

--- request body ---
{"handle":"qa-d45e8077407a","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d81d193-6e49-446d-829b-7f585946dbb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0d81d193-6e49-446d-829b-7f585946dbb3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-863b32c5-c206-4fa5-9a98-f0552d0cc48a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-863b32c5-c206-4fa5-9a98-f0552d0cc48a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-863b32c5-c206-4fa5-9a98-f0552d0cc48a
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
correlation: qa-c377120d-d908-4005-9a2a-fb2493d8f23e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c377120d-d908-4005-9a2a-fb2493d8f23e
Content-Type: application/json

--- request body ---
{"handle":"qa-ffb9946493da","password":"****"}

--- response: 401 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c377120d-d908-4005-9a2a-fb2493d8f23e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c377120d-d908-4005-9a2a-fb2493d8f23e"}
```
