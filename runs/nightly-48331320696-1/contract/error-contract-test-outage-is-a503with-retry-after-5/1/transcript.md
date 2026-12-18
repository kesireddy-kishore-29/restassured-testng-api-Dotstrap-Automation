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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-2e612a33-ccd2-4f85-afaa-143ecb4b2490` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-d1db0baf-79b8-403c-8662-26727835f203` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-b86e28e3-186c-40a0-9f72-bf585d295697` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-a6afbf11-236f-4260-9c9d-8f99c35d6243` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 23 | `qa-b5e0b013-4651-4102-a591-1b8b7e3ee1c4` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-482e39d5-c7ed-4f07-9ec7-4d959e86bd97` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-e5b5cc7a-350b-4008-80f6-d21b957eac92` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-85f23826-e8c9-4b9b-858c-bbeb1d10ea59` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d6e47287-eb5f-48b6-b8a8-28610d0d7e2f` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-439747c5-1032-4c09-a709-9ce75b368137` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2e612a33-ccd2-4f85-afaa-143ecb4b2490

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e612a33-ccd2-4f85-afaa-143ecb4b2490
Content-Type: application/json

--- request body ---
{"handle":"qa-cd5832ae0ce1","displayName":"QA cd5832ae0ce1","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e612a33-ccd2-4f85-afaa-143ecb4b2490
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
Location: /v1/accounts/qa-cd5832ae0ce1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7378452-75a2-44da-9924-d8c5ef7af591","handle":"qa-cd5832ae0ce1","displayName":"QA cd5832ae0ce1","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.272632987Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d1db0baf-79b8-403c-8662-26727835f203

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1db0baf-79b8-403c-8662-26727835f203
Content-Type: application/json

--- request body ---
{"handle":"qa-2263e77bee0a","displayName":"QA 2263e77bee0a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1db0baf-79b8-403c-8662-26727835f203
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Location: /v1/accounts/qa-2263e77bee0a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_475c1644-bec7-46c7-922c-57e2ee58652f","handle":"qa-2263e77bee0a","displayName":"QA 2263e77bee0a","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.312776954Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b86e28e3-186c-40a0-9f72-bf585d295697

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b86e28e3-186c-40a0-9f72-bf585d295697
Content-Type: application/json

--- request body ---
{"handle":"qa-cd5832ae0ce1","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b86e28e3-186c-40a0-9f72-bf585d295697
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7378452-75a2-44da-9924-d8c5ef7af591"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a6afbf11-236f-4260-9c9d-8f99c35d6243

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6afbf11-236f-4260-9c9d-8f99c35d6243
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2263e77bee0a","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6afbf11-236f-4260-9c9d-8f99c35d6243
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
Location: /v1/conversations/cnv_ebb17663-7cba-482a-87ee-1f317bce8e3a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ebb17663-7cba-482a-87ee-1f317bce8e3a","subject":"Error contract","status":"open","region":"eu","participants":["qa-cd5832ae0ce1","qa-2263e77bee0a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.399138546Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-cd5832ae0ce1
correlation: qa-b5e0b013-4651-4102-a591-1b8b7e3ee1c4

--- request headers ---
Accept: application/json
X-Fault-Key: ef234d55-8ce8-4764-a69d-2fa1c1483571
X-Fault: unavailable-once
X-Correlation-Id: qa-b5e0b013-4651-4102-a591-1b8b7e3ee1c4
Content-Type: application/json

--- response: 503 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5e0b013-4651-4102-a591-1b8b7e3ee1c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-cd5832ae0ce1","correlationId":"qa-b5e0b013-4651-4102-a591-1b8b7e3ee1c4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-482e39d5-c7ed-4f07-9ec7-4d959e86bd97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-482e39d5-c7ed-4f07-9ec7-4d959e86bd97
Content-Type: application/json

--- request body ---
{"handle":"qa-2263e77bee0a","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-482e39d5-c7ed-4f07-9ec7-4d959e86bd97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_475c1644-bec7-46c7-922c-57e2ee58652f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e5b5cc7a-350b-4008-80f6-d21b957eac92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5b5cc7a-350b-4008-80f6-d21b957eac92
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e5b5cc7a-350b-4008-80f6-d21b957eac92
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
correlation: qa-85f23826-e8c9-4b9b-858c-bbeb1d10ea59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85f23826-e8c9-4b9b-858c-bbeb1d10ea59
Content-Type: application/json

--- request body ---
{"handle":"qa-2263e77bee0a","password":"****"}

--- response: 401 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85f23826-e8c9-4b9b-858c-bbeb1d10ea59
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-85f23826-e8c9-4b9b-858c-bbeb1d10ea59"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6e47287-eb5f-48b6-b8a8-28610d0d7e2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6e47287-eb5f-48b6-b8a8-28610d0d7e2f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6e47287-eb5f-48b6-b8a8-28610d0d7e2f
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
correlation: qa-439747c5-1032-4c09-a709-9ce75b368137

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-439747c5-1032-4c09-a709-9ce75b368137
Content-Type: application/json

--- request body ---
{"handle":"qa-cd5832ae0ce1","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-439747c5-1032-4c09-a709-9ce75b368137
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-439747c5-1032-4c09-a709-9ce75b368137"}
```
