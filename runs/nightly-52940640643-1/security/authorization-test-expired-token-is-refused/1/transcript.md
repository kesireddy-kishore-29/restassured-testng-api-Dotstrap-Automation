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
| 1 | `POST /v1/accounts` | 201 | 336 | `qa-38858029-6909-4c4f-bf5b-606da3e3ef7b` |
| 2 | `POST /v1/auth/token` | 200 | 50 | `qa-d6020337-af06-464d-b426-67429f77696a` |
| 3 | `GET /v1/accounts/me` | 200 | 16 | `qa-8e0d070c-d58e-49b3-934c-52aea15664bb` |
| 4 | `GET /v1/accounts/me` | 200 | 14 | `qa-b39597a6-3e5e-4ddc-b614-bfa5e60f2ab1` |
| 5 | `GET /v1/accounts/me` | 200 | 21 | `qa-1f3a2dfe-2439-4db9-a3fb-30c1bc1d4154` |
| 6 | `GET /v1/accounts/me` | 401 | 11 | `qa-dbfcbe72-c3b8-4fd9-8865-f1939347ceed` |
| 7 | `GET /v1/accounts/me` | 401 | 13 | `qa-c1eaa534-8dec-46c8-8cf0-40dbbfc34bc5` |
| 8 | `POST /v1/auth/token` | 200 | 15 | `qa-67eba5a0-3bd4-49dc-9a75-4e82c96b9c88` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ff748f04-98aa-4468-87cf-8560dbaaf41c` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-61fe4396-ac65-40cf-9f12-09c888c8885c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-38858029-6909-4c4f-bf5b-606da3e3ef7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38858029-6909-4c4f-bf5b-606da3e3ef7b
Content-Type: application/json

--- request body ---
{"handle":"qa-18f49226dbef","displayName":"QA 18f49226dbef","password":"****","region":"eu"}

--- response: 201 in 336 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-38858029-6909-4c4f-bf5b-606da3e3ef7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-18f49226dbef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a227da7d-5945-4733-8eea-a6ae8f010376","handle":"qa-18f49226dbef","displayName":"QA 18f49226dbef","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.134443349Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d6020337-af06-464d-b426-67429f77696a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6020337-af06-464d-b426-67429f77696a
Content-Type: application/json

--- request body ---
{"handle":"qa-18f49226dbef","password":"****","ttlSeconds":1}

--- response: 200 in 50 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6020337-af06-464d-b426-67429f77696a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_a227da7d-5945-4733-8eea-a6ae8f010376"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e0d070c-d58e-49b3-934c-52aea15664bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e0d070c-d58e-49b3-934c-52aea15664bb
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e0d070c-d58e-49b3-934c-52aea15664bb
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

{"id":"acc_a227da7d-5945-4733-8eea-a6ae8f010376","handle":"qa-18f49226dbef","displayName":"QA 18f49226dbef","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.134443349Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-b39597a6-3e5e-4ddc-b614-bfa5e60f2ab1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b39597a6-3e5e-4ddc-b614-bfa5e60f2ab1
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b39597a6-3e5e-4ddc-b614-bfa5e60f2ab1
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

{"id":"acc_a227da7d-5945-4733-8eea-a6ae8f010376","handle":"qa-18f49226dbef","displayName":"QA 18f49226dbef","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.134443349Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f3a2dfe-2439-4db9-a3fb-30c1bc1d4154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f3a2dfe-2439-4db9-a3fb-30c1bc1d4154
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f3a2dfe-2439-4db9-a3fb-30c1bc1d4154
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

{"id":"acc_a227da7d-5945-4733-8eea-a6ae8f010376","handle":"qa-18f49226dbef","displayName":"QA 18f49226dbef","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.134443349Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-dbfcbe72-c3b8-4fd9-8865-f1939347ceed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbfcbe72-c3b8-4fd9-8865-f1939347ceed
Content-Type: application/json

--- response: 401 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbfcbe72-c3b8-4fd9-8865-f1939347ceed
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-dbfcbe72-c3b8-4fd9-8865-f1939347ceed"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1eaa534-8dec-46c8-8cf0-40dbbfc34bc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1eaa534-8dec-46c8-8cf0-40dbbfc34bc5
Content-Type: application/json

--- response: 401 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1eaa534-8dec-46c8-8cf0-40dbbfc34bc5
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-c1eaa534-8dec-46c8-8cf0-40dbbfc34bc5"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-67eba5a0-3bd4-49dc-9a75-4e82c96b9c88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67eba5a0-3bd4-49dc-9a75-4e82c96b9c88
Content-Type: application/json

--- request body ---
{"handle":"qa-18f49226dbef","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-67eba5a0-3bd4-49dc-9a75-4e82c96b9c88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a227da7d-5945-4733-8eea-a6ae8f010376"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff748f04-98aa-4468-87cf-8560dbaaf41c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff748f04-98aa-4468-87cf-8560dbaaf41c
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff748f04-98aa-4468-87cf-8560dbaaf41c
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
correlation: qa-61fe4396-ac65-40cf-9f12-09c888c8885c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61fe4396-ac65-40cf-9f12-09c888c8885c
Content-Type: application/json

--- request body ---
{"handle":"qa-18f49226dbef","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-61fe4396-ac65-40cf-9f12-09c888c8885c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-61fe4396-ac65-40cf-9f12-09c888c8885c"}
```
