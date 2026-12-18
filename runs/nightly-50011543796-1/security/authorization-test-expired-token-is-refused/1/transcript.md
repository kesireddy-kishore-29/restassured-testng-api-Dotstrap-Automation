# Transcript: A token stops working when it expires

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#expiredTokenIsRefused` |
| Features | FEAT-SEC-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-7be9717f-163a-4283-aeda-058274a7be0e` |
| 2 | `POST /v1/auth/token` | 200 | 32 | `qa-e7cc45ff-8f77-4bac-9996-4c4fc496e036` |
| 3 | `GET /v1/accounts/me` | 200 | 18 | `qa-8b8ed96d-91c7-4004-88db-8ce407169b74` |
| 4 | `GET /v1/accounts/me` | 200 | 10 | `qa-23087321-875a-49a6-b741-f29889b730af` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-0b1aadac-bcb6-4cba-a3b5-2ccce5bf93b9` |
| 6 | `GET /v1/accounts/me` | 401 | 9 | `qa-5b9b559b-0e84-44db-9f68-618f008d63bd` |
| 7 | `GET /v1/accounts/me` | 401 | 8 | `qa-51047d21-fb28-47ad-b960-361965d5233a` |
| 8 | `POST /v1/auth/token` | 200 | 19 | `qa-08f68af3-1de8-4f17-b499-de929ccb098e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-f105c762-14cd-477b-8a69-83dd453ead5f` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-96b3de80-f8c7-48f3-863b-46e5be33f51c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7be9717f-163a-4283-aeda-058274a7be0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7be9717f-163a-4283-aeda-058274a7be0e
Content-Type: application/json

--- request body ---
{"handle":"qa-9c8a3338568d","displayName":"QA 9c8a3338568d","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-7be9717f-163a-4283-aeda-058274a7be0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-9c8a3338568d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1cfffc0-246d-4e2b-af73-fea3dc538212","handle":"qa-9c8a3338568d","displayName":"QA 9c8a3338568d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:47.624240429Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e7cc45ff-8f77-4bac-9996-4c4fc496e036

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7cc45ff-8f77-4bac-9996-4c4fc496e036
Content-Type: application/json

--- request body ---
{"handle":"qa-9c8a3338568d","password":"****","ttlSeconds":1}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7cc45ff-8f77-4bac-9996-4c4fc496e036
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_b1cfffc0-246d-4e2b-af73-fea3dc538212"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b8ed96d-91c7-4004-88db-8ce407169b74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b8ed96d-91c7-4004-88db-8ce407169b74
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b8ed96d-91c7-4004-88db-8ce407169b74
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

{"id":"acc_b1cfffc0-246d-4e2b-af73-fea3dc538212","handle":"qa-9c8a3338568d","displayName":"QA 9c8a3338568d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:47.624240429Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-23087321-875a-49a6-b741-f29889b730af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23087321-875a-49a6-b741-f29889b730af
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-23087321-875a-49a6-b741-f29889b730af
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
Content-Length: 181

{"id":"acc_b1cfffc0-246d-4e2b-af73-fea3dc538212","handle":"qa-9c8a3338568d","displayName":"QA 9c8a3338568d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:47.624240429Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b1aadac-bcb6-4cba-a3b5-2ccce5bf93b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b1aadac-bcb6-4cba-a3b5-2ccce5bf93b9
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b1aadac-bcb6-4cba-a3b5-2ccce5bf93b9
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
Content-Length: 181

{"id":"acc_b1cfffc0-246d-4e2b-af73-fea3dc538212","handle":"qa-9c8a3338568d","displayName":"QA 9c8a3338568d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:47.624240429Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b9b559b-0e84-44db-9f68-618f008d63bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b9b559b-0e84-44db-9f68-618f008d63bd
Content-Type: application/json

--- response: 401 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b9b559b-0e84-44db-9f68-618f008d63bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-5b9b559b-0e84-44db-9f68-618f008d63bd"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-51047d21-fb28-47ad-b960-361965d5233a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51047d21-fb28-47ad-b960-361965d5233a
Content-Type: application/json

--- response: 401 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51047d21-fb28-47ad-b960-361965d5233a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-51047d21-fb28-47ad-b960-361965d5233a"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-08f68af3-1de8-4f17-b499-de929ccb098e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08f68af3-1de8-4f17-b499-de929ccb098e
Content-Type: application/json

--- request body ---
{"handle":"qa-9c8a3338568d","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-08f68af3-1de8-4f17-b499-de929ccb098e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b1cfffc0-246d-4e2b-af73-fea3dc538212"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f105c762-14cd-477b-8a69-83dd453ead5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f105c762-14cd-477b-8a69-83dd453ead5f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f105c762-14cd-477b-8a69-83dd453ead5f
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-96b3de80-f8c7-48f3-863b-46e5be33f51c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96b3de80-f8c7-48f3-863b-46e5be33f51c
Content-Type: application/json

--- request body ---
{"handle":"qa-9c8a3338568d","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96b3de80-f8c7-48f3-863b-46e5be33f51c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96b3de80-f8c7-48f3-863b-46e5be33f51c"}
```
