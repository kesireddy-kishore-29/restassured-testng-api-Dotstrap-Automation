# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 547 | `qa-49362ae4-6339-4824-92b2-1b2ef7d46870` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-1c92edb4-2164-4b98-ae0b-fb10ebe5b7fb` |
| 3 | `POST /v1/auth/token` | 200 | 59 | `qa-a6646112-90be-4382-a582-b877a2984faa` |
| 4 | `POST /v1/conversations` | 201 | 78 | `qa-d1e3cfe2-69d2-40f6-85fe-26a6c532b907` |
| 5 | `POST /v1/auth/token` | 400 | 55 | `qa-10332c9c-f47f-497a-a1e6-5ece433a7548` |
| 6 | `POST /v1/auth/token` | 200 | 66 | `qa-52340600-1733-4ee9-9d5f-9874696176c8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 58 | `qa-ae703365-222d-46fb-be1c-567288a660be` |
| 8 | `POST /v1/auth/token` | 401 | 39 | `qa-622690d8-6de0-4010-85ab-303d3ca2e771` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-3e16ac85-f938-4b3d-b25c-6650f8c5d75d` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-75230cd3-f9a2-4710-a887-b7771a6f03b3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-49362ae4-6339-4824-92b2-1b2ef7d46870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49362ae4-6339-4824-92b2-1b2ef7d46870
Content-Type: application/json

--- request body ---
{"handle":"qa-05097b83506a","displayName":"QA 05097b83506a","password":"****","region":"eu"}

--- response: 201 in 547 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-49362ae4-6339-4824-92b2-1b2ef7d46870
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-05097b83506a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c07a72ea-0c20-4f19-ba14-03c846116104","handle":"qa-05097b83506a","displayName":"QA 05097b83506a","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.089609576Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1c92edb4-2164-4b98-ae0b-fb10ebe5b7fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c92edb4-2164-4b98-ae0b-fb10ebe5b7fb
Content-Type: application/json

--- request body ---
{"handle":"qa-9a4a1992dd5d","displayName":"QA 9a4a1992dd5d","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c92edb4-2164-4b98-ae0b-fb10ebe5b7fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-9a4a1992dd5d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_332a5dc6-fc7c-44b9-b041-7d30191321ef","handle":"qa-9a4a1992dd5d","displayName":"QA 9a4a1992dd5d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.747390419Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a6646112-90be-4382-a582-b877a2984faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6646112-90be-4382-a582-b877a2984faa
Content-Type: application/json

--- request body ---
{"handle":"qa-05097b83506a","password":"****"}

--- response: 200 in 59 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6646112-90be-4382-a582-b877a2984faa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c07a72ea-0c20-4f19-ba14-03c846116104"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d1e3cfe2-69d2-40f6-85fe-26a6c532b907

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1e3cfe2-69d2-40f6-85fe-26a6c532b907
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9a4a1992dd5d","subject":"Error contract","message":"Hi"}

--- response: 201 in 78 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1e3cfe2-69d2-40f6-85fe-26a6c532b907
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
Location: /v1/conversations/cnv_b04f06bd-22eb-418a-aa0e-5c7050cd6ed0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b04f06bd-22eb-418a-aa0e-5c7050cd6ed0","subject":"Error contract","status":"open","region":"eu","participants":["qa-05097b83506a","qa-9a4a1992dd5d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.045502368Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-10332c9c-f47f-497a-a1e6-5ece433a7548

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10332c9c-f47f-497a-a1e6-5ece433a7548
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 55 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10332c9c-f47f-497a-a1e6-5ece433a7548
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-10332c9c-f47f-497a-a1e6-5ece433a7548"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-52340600-1733-4ee9-9d5f-9874696176c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52340600-1733-4ee9-9d5f-9874696176c8
Content-Type: application/json

--- request body ---
{"handle":"qa-9a4a1992dd5d","password":"****"}

--- response: 200 in 66 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-52340600-1733-4ee9-9d5f-9874696176c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_332a5dc6-fc7c-44b9-b041-7d30191321ef"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ae703365-222d-46fb-be1c-567288a660be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae703365-222d-46fb-be1c-567288a660be
Content-Type: application/json

--- response: 204 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ae703365-222d-46fb-be1c-567288a660be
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
correlation: qa-622690d8-6de0-4010-85ab-303d3ca2e771

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-622690d8-6de0-4010-85ab-303d3ca2e771
Content-Type: application/json

--- request body ---
{"handle":"qa-9a4a1992dd5d","password":"****"}

--- response: 401 in 39 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-622690d8-6de0-4010-85ab-303d3ca2e771
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-622690d8-6de0-4010-85ab-303d3ca2e771"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3e16ac85-f938-4b3d-b25c-6650f8c5d75d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e16ac85-f938-4b3d-b25c-6650f8c5d75d
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3e16ac85-f938-4b3d-b25c-6650f8c5d75d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-75230cd3-f9a2-4710-a887-b7771a6f03b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75230cd3-f9a2-4710-a887-b7771a6f03b3
Content-Type: application/json

--- request body ---
{"handle":"qa-05097b83506a","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75230cd3-f9a2-4710-a887-b7771a6f03b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75230cd3-f9a2-4710-a887-b7771a6f03b3"}
```
