# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-9133ebf4-a3d1-4cc2-90cf-c6a202bf1707` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-5953c0d3-5959-4beb-946f-cac30b3db302` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-c6ad7f03-dda6-480d-abea-87b58d71779e` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-83024ebd-7fb6-49b5-bf7f-36c5ab42c370` |
| 5 | `GET /v1/credits/balance` | 503 | 7 | `qa-e96ed5b4-4b4f-43fc-aea9-4518b8efaefd` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-8b69bf73-ae3a-4d1a-b3cc-4103e75ac7a9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-79cb3547-1671-470b-a312-558f59cb6c8e` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-8a2e146d-d49b-4478-83a1-526d5b6c197d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-aa8d5851-21fe-444a-a60e-d9f016d4d3df` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-ba34d468-89af-4d95-9afb-190a7bd52ade` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9133ebf4-a3d1-4cc2-90cf-c6a202bf1707

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9133ebf4-a3d1-4cc2-90cf-c6a202bf1707
Content-Type: application/json

--- request body ---
{"handle":"qa-ca703cacb945","displayName":"QA ca703cacb945","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9133ebf4-a3d1-4cc2-90cf-c6a202bf1707
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 8
Location: /v1/accounts/qa-ca703cacb945
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0de091cb-832c-46a1-b759-d386ea8e782b","handle":"qa-ca703cacb945","displayName":"QA ca703cacb945","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.281831400Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5953c0d3-5959-4beb-946f-cac30b3db302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5953c0d3-5959-4beb-946f-cac30b3db302
Content-Type: application/json

--- request body ---
{"handle":"qa-4cf4919004e7","displayName":"QA 4cf4919004e7","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5953c0d3-5959-4beb-946f-cac30b3db302
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Location: /v1/accounts/qa-4cf4919004e7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d8945e75-59cc-4c97-8090-bdd1df6d7836","handle":"qa-4cf4919004e7","displayName":"QA 4cf4919004e7","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.323456845Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c6ad7f03-dda6-480d-abea-87b58d71779e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6ad7f03-dda6-480d-abea-87b58d71779e
Content-Type: application/json

--- request body ---
{"handle":"qa-ca703cacb945","password":"****"}

--- response: 200 in 45 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6ad7f03-dda6-480d-abea-87b58d71779e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0de091cb-832c-46a1-b759-d386ea8e782b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-83024ebd-7fb6-49b5-bf7f-36c5ab42c370

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83024ebd-7fb6-49b5-bf7f-36c5ab42c370
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4cf4919004e7","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-83024ebd-7fb6-49b5-bf7f-36c5ab42c370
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
Location: /v1/conversations/cnv_5572f36e-8f36-4f76-b3dc-383ea5492cbe
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5572f36e-8f36-4f76-b3dc-383ea5492cbe","subject":"Error contract","status":"open","region":"eu","participants":["qa-ca703cacb945","qa-4cf4919004e7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.409410097Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-e96ed5b4-4b4f-43fc-aea9-4518b8efaefd

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: c690e5c5-035b-42d3-b2c1-b64da222c2b5
X-Correlation-Id: qa-e96ed5b4-4b4f-43fc-aea9-4518b8efaefd
Content-Type: application/json

--- response: 503 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e96ed5b4-4b4f-43fc-aea9-4518b8efaefd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-e96ed5b4-4b4f-43fc-aea9-4518b8efaefd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8b69bf73-ae3a-4d1a-b3cc-4103e75ac7a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b69bf73-ae3a-4d1a-b3cc-4103e75ac7a9
Content-Type: application/json

--- request body ---
{"handle":"qa-4cf4919004e7","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b69bf73-ae3a-4d1a-b3cc-4103e75ac7a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d8945e75-59cc-4c97-8090-bdd1df6d7836"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79cb3547-1671-470b-a312-558f59cb6c8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79cb3547-1671-470b-a312-558f59cb6c8e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79cb3547-1671-470b-a312-558f59cb6c8e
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
correlation: qa-8a2e146d-d49b-4478-83a1-526d5b6c197d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a2e146d-d49b-4478-83a1-526d5b6c197d
Content-Type: application/json

--- request body ---
{"handle":"qa-4cf4919004e7","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a2e146d-d49b-4478-83a1-526d5b6c197d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a2e146d-d49b-4478-83a1-526d5b6c197d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa8d5851-21fe-444a-a60e-d9f016d4d3df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa8d5851-21fe-444a-a60e-d9f016d4d3df
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa8d5851-21fe-444a-a60e-d9f016d4d3df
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
correlation: qa-ba34d468-89af-4d95-9afb-190a7bd52ade

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba34d468-89af-4d95-9afb-190a7bd52ade
Content-Type: application/json

--- request body ---
{"handle":"qa-ca703cacb945","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba34d468-89af-4d95-9afb-190a7bd52ade
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba34d468-89af-4d95-9afb-190a7bd52ade"}
```
