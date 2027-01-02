# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-a9869dc9-898c-464b-8a83-191bb6980486` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-e7aa408e-2112-410e-a1de-e0d0419e2870` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-d8e604e6-87c0-4b47-a068-fea41abbac2e` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-0a110ff1-ee83-4c3c-a22a-6625c4019ed0` |
| 5 | `POST /v1/auth/token` | 200 | 14 | `qa-fdacca5f-bbc5-46fb-9134-f0c21a36ff83` |
| 6 | `GET /v1/admin/stats` | 200 | 13 | `qa-9969315e-f342-44f0-b3e3-efa2e3321cbc` |
| 7 | `POST /v1/auth/token` | 200 | 20 | `qa-06d01a7c-0345-424a-be81-8ffc98759f3f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-84ccdf2e-4644-4118-8b7d-141f12f63a30` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-f8a320ba-f3da-4802-9495-362ee3f12048` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d71d537c-4b68-4fe3-99fb-39fe22f5e8bf` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-54b96bf0-e679-427d-a9a2-2ff46bab687a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a9869dc9-898c-464b-8a83-191bb6980486

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9869dc9-898c-464b-8a83-191bb6980486
Content-Type: application/json

--- request body ---
{"handle":"qa-47889d86523e","displayName":"QA 47889d86523e","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9869dc9-898c-464b-8a83-191bb6980486
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Location: /v1/accounts/qa-47889d86523e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a45d5c88-195b-475a-9a00-7f0c015f493f","handle":"qa-47889d86523e","displayName":"QA 47889d86523e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.499246468Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e7aa408e-2112-410e-a1de-e0d0419e2870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7aa408e-2112-410e-a1de-e0d0419e2870
Content-Type: application/json

--- request body ---
{"handle":"qa-ae21d68818b5","displayName":"QA ae21d68818b5","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7aa408e-2112-410e-a1de-e0d0419e2870
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Location: /v1/accounts/qa-ae21d68818b5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_07e32be2-fd03-4623-bc93-ca52887bd806","handle":"qa-ae21d68818b5","displayName":"QA ae21d68818b5","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.529529345Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d8e604e6-87c0-4b47-a068-fea41abbac2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8e604e6-87c0-4b47-a068-fea41abbac2e
Content-Type: application/json

--- request body ---
{"handle":"qa-47889d86523e","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8e604e6-87c0-4b47-a068-fea41abbac2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a45d5c88-195b-475a-9a00-7f0c015f493f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0a110ff1-ee83-4c3c-a22a-6625c4019ed0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a110ff1-ee83-4c3c-a22a-6625c4019ed0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ae21d68818b5","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a110ff1-ee83-4c3c-a22a-6625c4019ed0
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
Location: /v1/conversations/cnv_8fc56aee-f1b4-42ac-b32e-4cdaabb5c11c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8fc56aee-f1b4-42ac-b32e-4cdaabb5c11c","subject":"Error contract","status":"open","region":"eu","participants":["qa-47889d86523e","qa-ae21d68818b5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.572234700Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-fdacca5f-bbc5-46fb-9134-f0c21a36ff83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdacca5f-bbc5-46fb-9134-f0c21a36ff83
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdacca5f-bbc5-46fb-9134-f0c21a36ff83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a736697f-8533-493f-806e-70dd4f0a2210"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-9969315e-f342-44f0-b3e3-efa2e3321cbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9969315e-f342-44f0-b3e3-efa2e3321cbc
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-9969315e-f342-44f0-b3e3-efa2e3321cbc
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
Content-Length: 47

{"accounts":11,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-06d01a7c-0345-424a-be81-8ffc98759f3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06d01a7c-0345-424a-be81-8ffc98759f3f
Content-Type: application/json

--- request body ---
{"handle":"qa-ae21d68818b5","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-06d01a7c-0345-424a-be81-8ffc98759f3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_07e32be2-fd03-4623-bc93-ca52887bd806"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-84ccdf2e-4644-4118-8b7d-141f12f63a30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84ccdf2e-4644-4118-8b7d-141f12f63a30
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-84ccdf2e-4644-4118-8b7d-141f12f63a30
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-f8a320ba-f3da-4802-9495-362ee3f12048

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8a320ba-f3da-4802-9495-362ee3f12048
Content-Type: application/json

--- request body ---
{"handle":"qa-ae21d68818b5","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8a320ba-f3da-4802-9495-362ee3f12048
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8a320ba-f3da-4802-9495-362ee3f12048"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d71d537c-4b68-4fe3-99fb-39fe22f5e8bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d71d537c-4b68-4fe3-99fb-39fe22f5e8bf
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d71d537c-4b68-4fe3-99fb-39fe22f5e8bf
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-54b96bf0-e679-427d-a9a2-2ff46bab687a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54b96bf0-e679-427d-a9a2-2ff46bab687a
Content-Type: application/json

--- request body ---
{"handle":"qa-47889d86523e","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54b96bf0-e679-427d-a9a2-2ff46bab687a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-54b96bf0-e679-427d-a9a2-2ff46bab687a"}
```
