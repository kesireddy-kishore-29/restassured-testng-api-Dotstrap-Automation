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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-e18443ea-1a04-4e95-a3fc-7ce13f5e8df5` |
| 2 | `POST /v1/accounts` | 201 | 6 | `qa-f4ddc890-b67f-4a4f-b8fe-d526bedc5211` |
| 3 | `POST /v1/auth/token` | 200 | 5 | `qa-82ce7a45-335d-4deb-ba80-b2dfeaed7422` |
| 4 | `POST /v1/conversations` | 201 | 3 | `qa-3b92830f-4bd1-4768-a1c1-3cba0d07a173` |
| 5 | `POST /v1/auth/token` | 200 | 7 | `qa-29984b67-8120-43e2-936b-24b8d2fd2394` |
| 6 | `GET /v1/admin/stats` | 200 | 16 | `qa-265b4b9f-ac54-4785-8cff-ecde17150c76` |
| 7 | `POST /v1/auth/token` | 200 | 15 | `qa-4eaf8a51-643c-439a-97a1-16bbe94ee5ff` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-11f2618a-d956-4893-974b-0ebd56dee56b` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-8d8b41f7-2419-4c44-99c7-28798274bf19` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-c612e255-886f-48f9-87c0-3a2bbc2910fd` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-0fef2d7b-e05c-4de0-be2a-bc27ab7a326e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e18443ea-1a04-4e95-a3fc-7ce13f5e8df5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e18443ea-1a04-4e95-a3fc-7ce13f5e8df5
Content-Type: application/json

--- request body ---
{"handle":"qa-de3c7fd16280","displayName":"QA de3c7fd16280","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e18443ea-1a04-4e95-a3fc-7ce13f5e8df5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Location: /v1/accounts/qa-de3c7fd16280
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5658fc67-8d49-42ec-8a9c-8d19ba9aa685","handle":"qa-de3c7fd16280","displayName":"QA de3c7fd16280","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.648743531Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f4ddc890-b67f-4a4f-b8fe-d526bedc5211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4ddc890-b67f-4a4f-b8fe-d526bedc5211
Content-Type: application/json

--- request body ---
{"handle":"qa-7dcab57e371d","displayName":"QA 7dcab57e371d","password":"****","region":"eu"}

--- response: 201 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4ddc890-b67f-4a4f-b8fe-d526bedc5211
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
Location: /v1/accounts/qa-7dcab57e371d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a198440d-09e9-49fa-981c-9e5eaed976b8","handle":"qa-7dcab57e371d","displayName":"QA 7dcab57e371d","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.668935062Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-82ce7a45-335d-4deb-ba80-b2dfeaed7422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82ce7a45-335d-4deb-ba80-b2dfeaed7422
Content-Type: application/json

--- request body ---
{"handle":"qa-de3c7fd16280","password":"****"}

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-82ce7a45-335d-4deb-ba80-b2dfeaed7422
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5658fc67-8d49-42ec-8a9c-8d19ba9aa685"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3b92830f-4bd1-4768-a1c1-3cba0d07a173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b92830f-4bd1-4768-a1c1-3cba0d07a173
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7dcab57e371d","subject":"Error contract","message":"Hi"}

--- response: 201 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b92830f-4bd1-4768-a1c1-3cba0d07a173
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
Location: /v1/conversations/cnv_c171e240-c0f8-4aa6-9045-ecb9322fa20f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c171e240-c0f8-4aa6-9045-ecb9322fa20f","subject":"Error contract","status":"open","region":"eu","participants":["qa-de3c7fd16280","qa-7dcab57e371d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.692367730Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-29984b67-8120-43e2-936b-24b8d2fd2394

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29984b67-8120-43e2-936b-24b8d2fd2394
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-29984b67-8120-43e2-936b-24b8d2fd2394
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6bd9a4ff-e531-4a3a-b194-d0b20f2288ff"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-265b4b9f-ac54-4785-8cff-ecde17150c76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-265b4b9f-ac54-4785-8cff-ecde17150c76
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-265b4b9f-ac54-4785-8cff-ecde17150c76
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
Content-Length: 46

{"accounts":9,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-4eaf8a51-643c-439a-97a1-16bbe94ee5ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eaf8a51-643c-439a-97a1-16bbe94ee5ff
Content-Type: application/json

--- request body ---
{"handle":"qa-7dcab57e371d","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4eaf8a51-643c-439a-97a1-16bbe94ee5ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a198440d-09e9-49fa-981c-9e5eaed976b8"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-11f2618a-d956-4893-974b-0ebd56dee56b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11f2618a-d956-4893-974b-0ebd56dee56b
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-11f2618a-d956-4893-974b-0ebd56dee56b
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
correlation: qa-8d8b41f7-2419-4c44-99c7-28798274bf19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d8b41f7-2419-4c44-99c7-28798274bf19
Content-Type: application/json

--- request body ---
{"handle":"qa-7dcab57e371d","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d8b41f7-2419-4c44-99c7-28798274bf19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d8b41f7-2419-4c44-99c7-28798274bf19"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c612e255-886f-48f9-87c0-3a2bbc2910fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c612e255-886f-48f9-87c0-3a2bbc2910fd
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c612e255-886f-48f9-87c0-3a2bbc2910fd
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
correlation: qa-0fef2d7b-e05c-4de0-be2a-bc27ab7a326e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fef2d7b-e05c-4de0-be2a-bc27ab7a326e
Content-Type: application/json

--- request body ---
{"handle":"qa-de3c7fd16280","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fef2d7b-e05c-4de0-be2a-bc27ab7a326e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0fef2d7b-e05c-4de0-be2a-bc27ab7a326e"}
```
