# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-419fd293-76e1-4937-88ec-36671bd2e07c` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-3403d0be-6a53-4045-a469-47de813f9946` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-93bf46af-f2fa-47f4-9b97-daacf418a988` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-5474e5da-249c-47bb-88eb-7a937d22257e` |
| 5 | `POST /v1/accounts` | 422 | 22 | `qa-1dacb98d-6c3e-469c-b90b-14623b977d47` |
| 6 | `POST /v1/auth/token` | 200 | 67 | `qa-acc4fb94-587d-4486-9a1a-42ddeb41d02e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-d4d634db-a2fe-46e0-8796-3e3a734058a1` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-5006c0ef-031e-41e4-826c-48ac29584287` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-5734b7f7-0a5a-452d-80c3-6aa1826d33e8` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-0ed43034-e10f-49b9-9aec-858a87fa7e77` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-419fd293-76e1-4937-88ec-36671bd2e07c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-419fd293-76e1-4937-88ec-36671bd2e07c
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c692f12d8e","displayName":"QA a7c692f12d8e","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-419fd293-76e1-4937-88ec-36671bd2e07c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Location: /v1/accounts/qa-a7c692f12d8e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c148f16d-2bdd-4d33-b82c-eb67a7f8c313","handle":"qa-a7c692f12d8e","displayName":"QA a7c692f12d8e","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.409969340Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3403d0be-6a53-4045-a469-47de813f9946

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3403d0be-6a53-4045-a469-47de813f9946
Content-Type: application/json

--- request body ---
{"handle":"qa-b1fbacdfaf69","displayName":"QA b1fbacdfaf69","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-3403d0be-6a53-4045-a469-47de813f9946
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
Location: /v1/accounts/qa-b1fbacdfaf69
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ebe710f0-c596-434f-b005-eb173e043e38","handle":"qa-b1fbacdfaf69","displayName":"QA b1fbacdfaf69","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.473910570Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-93bf46af-f2fa-47f4-9b97-daacf418a988

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93bf46af-f2fa-47f4-9b97-daacf418a988
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c692f12d8e","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-93bf46af-f2fa-47f4-9b97-daacf418a988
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c148f16d-2bdd-4d33-b82c-eb67a7f8c313"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5474e5da-249c-47bb-88eb-7a937d22257e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5474e5da-249c-47bb-88eb-7a937d22257e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b1fbacdfaf69","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-5474e5da-249c-47bb-88eb-7a937d22257e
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
Location: /v1/conversations/cnv_e4a8bce4-8499-4dd1-9ad5-27314182e46a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e4a8bce4-8499-4dd1-9ad5-27314182e46a","subject":"Error contract","status":"open","region":"eu","participants":["qa-a7c692f12d8e","qa-b1fbacdfaf69"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.531885016Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-1dacb98d-6c3e-469c-b90b-14623b977d47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dacb98d-6c3e-469c-b90b-14623b977d47
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1dacb98d-6c3e-469c-b90b-14623b977d47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-1dacb98d-6c3e-469c-b90b-14623b977d47","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-acc4fb94-587d-4486-9a1a-42ddeb41d02e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acc4fb94-587d-4486-9a1a-42ddeb41d02e
Content-Type: application/json

--- request body ---
{"handle":"qa-b1fbacdfaf69","password":"****"}

--- response: 200 in 67 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-acc4fb94-587d-4486-9a1a-42ddeb41d02e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebe710f0-c596-434f-b005-eb173e043e38"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d4d634db-a2fe-46e0-8796-3e3a734058a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4d634db-a2fe-46e0-8796-3e3a734058a1
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d4d634db-a2fe-46e0-8796-3e3a734058a1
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
correlation: qa-5006c0ef-031e-41e4-826c-48ac29584287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5006c0ef-031e-41e4-826c-48ac29584287
Content-Type: application/json

--- request body ---
{"handle":"qa-b1fbacdfaf69","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5006c0ef-031e-41e4-826c-48ac29584287
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5006c0ef-031e-41e4-826c-48ac29584287"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5734b7f7-0a5a-452d-80c3-6aa1826d33e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5734b7f7-0a5a-452d-80c3-6aa1826d33e8
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5734b7f7-0a5a-452d-80c3-6aa1826d33e8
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
correlation: qa-0ed43034-e10f-49b9-9aec-858a87fa7e77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ed43034-e10f-49b9-9aec-858a87fa7e77
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c692f12d8e","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ed43034-e10f-49b9-9aec-858a87fa7e77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ed43034-e10f-49b9-9aec-858a87fa7e77"}
```
