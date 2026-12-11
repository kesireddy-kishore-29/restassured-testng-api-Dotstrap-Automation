# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-244e6b38-6667-4145-8607-ec4f17869f3f` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-4913d852-3577-41cd-98a7-aebe4e426990` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-f058949d-9c8a-4995-b85c-d56caca9d018` |
| 4 | `POST /v1/auth/token` | 200 | 10 | `qa-36fd89bd-6e9f-4213-b9e8-0ee9386835ef` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-e0367796-5edd-430c-ac61-0c4dfc71e8f1` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 11 | `qa-e91d966d-166c-44b9-a7c0-cdc5d3b98002` |
| 7 | `POST /v1/auth/token` | 200 | 8 | `qa-146e564e-4ca9-4155-a674-ea1f0ce7e07f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-29762ec1-f2ab-4fd1-a10b-231ec52f1ea6` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-72452dc2-e8b5-417f-853a-6a8104a1f649` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-b32f79de-b84d-48ce-82b2-52a209b797fb` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-22614e97-8b41-4602-aa27-e735c1acb886` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-244e6b38-6667-4145-8607-ec4f17869f3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-244e6b38-6667-4145-8607-ec4f17869f3f
Content-Type: application/json

--- request body ---
{"handle":"qa-286186385904","displayName":"QA 286186385904","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-244e6b38-6667-4145-8607-ec4f17869f3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-286186385904
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0221639-a877-42e2-8e16-3e572fd9328a","handle":"qa-286186385904","displayName":"QA 286186385904","region":"eu","role":"user","createdAt":"2026-12-11T18:22:09.397916869Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4913d852-3577-41cd-98a7-aebe4e426990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4913d852-3577-41cd-98a7-aebe4e426990
Content-Type: application/json

--- request body ---
{"handle":"qa-31bf6e716ea5","displayName":"QA 31bf6e716ea5","password":"****","region":"us"}

--- response: 201 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-4913d852-3577-41cd-98a7-aebe4e426990
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-31bf6e716ea5
X-Served-Region: us
Content-Length: 181

{"id":"acc_66ef375b-cc0f-409a-91e3-b749040dc19d","handle":"qa-31bf6e716ea5","displayName":"QA 31bf6e716ea5","region":"us","role":"user","createdAt":"2026-12-11T18:22:09.426449287Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f058949d-9c8a-4995-b85c-d56caca9d018

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f058949d-9c8a-4995-b85c-d56caca9d018
Content-Type: application/json

--- request body ---
{"handle":"qa-286186385904","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-f058949d-9c8a-4995-b85c-d56caca9d018
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0221639-a877-42e2-8e16-3e572fd9328a"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-36fd89bd-6e9f-4213-b9e8-0ee9386835ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36fd89bd-6e9f-4213-b9e8-0ee9386835ef
Content-Type: application/json

--- request body ---
{"handle":"qa-286186385904","password":"****"}

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-36fd89bd-6e9f-4213-b9e8-0ee9386835ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0221639-a877-42e2-8e16-3e572fd9328a"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-e0367796-5edd-430c-ac61-0c4dfc71e8f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0367796-5edd-430c-ac61-0c4dfc71e8f1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0367796-5edd-430c-ac61-0c4dfc71e8f1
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
Content-Length: 181

{"id":"acc_e0221639-a877-42e2-8e16-3e572fd9328a","handle":"qa-286186385904","displayName":"QA 286186385904","region":"eu","role":"user","createdAt":"2026-12-11T18:22:09.397916869Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-31bf6e716ea5
correlation: qa-e91d966d-166c-44b9-a7c0-cdc5d3b98002

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e91d966d-166c-44b9-a7c0-cdc5d3b98002
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e91d966d-166c-44b9-a7c0-cdc5d3b98002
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
Content-Length: 74

{"handle":"qa-31bf6e716ea5","displayName":"QA 31bf6e716ea5","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-146e564e-4ca9-4155-a674-ea1f0ce7e07f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-146e564e-4ca9-4155-a674-ea1f0ce7e07f
Content-Type: application/json

--- request body ---
{"handle":"qa-31bf6e716ea5","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-146e564e-4ca9-4155-a674-ea1f0ce7e07f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_66ef375b-cc0f-409a-91e3-b749040dc19d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29762ec1-f2ab-4fd1-a10b-231ec52f1ea6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29762ec1-f2ab-4fd1-a10b-231ec52f1ea6
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29762ec1-f2ab-4fd1-a10b-231ec52f1ea6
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-72452dc2-e8b5-417f-853a-6a8104a1f649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72452dc2-e8b5-417f-853a-6a8104a1f649
Content-Type: application/json

--- request body ---
{"handle":"qa-31bf6e716ea5","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72452dc2-e8b5-417f-853a-6a8104a1f649
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72452dc2-e8b5-417f-853a-6a8104a1f649"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b32f79de-b84d-48ce-82b2-52a209b797fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b32f79de-b84d-48ce-82b2-52a209b797fb
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b32f79de-b84d-48ce-82b2-52a209b797fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-22614e97-8b41-4602-aa27-e735c1acb886

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22614e97-8b41-4602-aa27-e735c1acb886
Content-Type: application/json

--- request body ---
{"handle":"qa-286186385904","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22614e97-8b41-4602-aa27-e735c1acb886
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22614e97-8b41-4602-aa27-e735c1acb886"}
```
