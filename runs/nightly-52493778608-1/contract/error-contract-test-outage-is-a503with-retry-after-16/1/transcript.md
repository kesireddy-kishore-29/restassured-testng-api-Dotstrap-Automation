# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-72419ed8-a6d7-4e87-8776-1259fcd461aa` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-29c26f11-97d0-4b50-80a6-8c4d66d4acba` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-bfa0a7d3-8048-461e-ada1-72f180ef9004` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-64ace859-5d2d-44b5-a4f9-e9347edeedc4` |
| 5 | `GET /v1/admin/stats` | 503 | 27 | `qa-73f15e8a-4770-4063-aaec-eb48fd693cf9` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-a8699d42-2a99-4749-9630-980a28c23d18` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-f8e83b51-3e97-4ec9-ae6a-2ae18bc99fa6` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-bdf8b79e-5ac6-40ef-b6a5-4fe2736eefc5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-83497bc7-f846-4eba-b448-35f254eb972a` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-9862f242-9398-4b43-8dc4-44681ebe8ae3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-72419ed8-a6d7-4e87-8776-1259fcd461aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72419ed8-a6d7-4e87-8776-1259fcd461aa
Content-Type: application/json

--- request body ---
{"handle":"qa-6d74bdd6d7dc","displayName":"QA 6d74bdd6d7dc","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-72419ed8-a6d7-4e87-8776-1259fcd461aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Location: /v1/accounts/qa-6d74bdd6d7dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8974778b-2799-4390-a254-7318680f5092","handle":"qa-6d74bdd6d7dc","displayName":"QA 6d74bdd6d7dc","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.650610454Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-29c26f11-97d0-4b50-80a6-8c4d66d4acba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29c26f11-97d0-4b50-80a6-8c4d66d4acba
Content-Type: application/json

--- request body ---
{"handle":"qa-41e284d172b2","displayName":"QA 41e284d172b2","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-29c26f11-97d0-4b50-80a6-8c4d66d4acba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Location: /v1/accounts/qa-41e284d172b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7501b908-6c60-4ff9-b01b-df3741994392","handle":"qa-41e284d172b2","displayName":"QA 41e284d172b2","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.696857445Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bfa0a7d3-8048-461e-ada1-72f180ef9004

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfa0a7d3-8048-461e-ada1-72f180ef9004
Content-Type: application/json

--- request body ---
{"handle":"qa-6d74bdd6d7dc","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfa0a7d3-8048-461e-ada1-72f180ef9004
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8974778b-2799-4390-a254-7318680f5092"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-64ace859-5d2d-44b5-a4f9-e9347edeedc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64ace859-5d2d-44b5-a4f9-e9347edeedc4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-41e284d172b2","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-64ace859-5d2d-44b5-a4f9-e9347edeedc4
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
Location: /v1/conversations/cnv_88654a8d-1f98-480e-bd40-092f1e8e5d1d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_88654a8d-1f98-480e-bd40-092f1e8e5d1d","subject":"Error contract","status":"open","region":"eu","participants":["qa-6d74bdd6d7dc","qa-41e284d172b2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.771956756Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-73f15e8a-4770-4063-aaec-eb48fd693cf9

--- request headers ---
Accept: application/json
X-Fault-Key: a815417e-71eb-4651-877b-6ed332a282e3
X-Fault: unavailable-once
X-Correlation-Id: qa-73f15e8a-4770-4063-aaec-eb48fd693cf9
Content-Type: application/json

--- response: 503 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73f15e8a-4770-4063-aaec-eb48fd693cf9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-73f15e8a-4770-4063-aaec-eb48fd693cf9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a8699d42-2a99-4749-9630-980a28c23d18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8699d42-2a99-4749-9630-980a28c23d18
Content-Type: application/json

--- request body ---
{"handle":"qa-41e284d172b2","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8699d42-2a99-4749-9630-980a28c23d18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7501b908-6c60-4ff9-b01b-df3741994392"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8e83b51-3e97-4ec9-ae6a-2ae18bc99fa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8e83b51-3e97-4ec9-ae6a-2ae18bc99fa6
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8e83b51-3e97-4ec9-ae6a-2ae18bc99fa6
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
correlation: qa-bdf8b79e-5ac6-40ef-b6a5-4fe2736eefc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdf8b79e-5ac6-40ef-b6a5-4fe2736eefc5
Content-Type: application/json

--- request body ---
{"handle":"qa-41e284d172b2","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bdf8b79e-5ac6-40ef-b6a5-4fe2736eefc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bdf8b79e-5ac6-40ef-b6a5-4fe2736eefc5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83497bc7-f846-4eba-b448-35f254eb972a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83497bc7-f846-4eba-b448-35f254eb972a
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83497bc7-f846-4eba-b448-35f254eb972a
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
correlation: qa-9862f242-9398-4b43-8dc4-44681ebe8ae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9862f242-9398-4b43-8dc4-44681ebe8ae3
Content-Type: application/json

--- request body ---
{"handle":"qa-6d74bdd6d7dc","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9862f242-9398-4b43-8dc4-44681ebe8ae3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9862f242-9398-4b43-8dc4-44681ebe8ae3"}
```
