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
| 1 | `POST /v1/accounts` | 201 | 316 | `qa-c561dab4-d7df-472d-b640-f8eec4e9cbc2` |
| 2 | `POST /v1/auth/token` | 200 | 50 | `qa-3b046af1-3d24-41b4-8a83-212ccd22c21a` |
| 3 | `GET /v1/accounts/me` | 200 | 9 | `qa-ac24f62b-24df-481e-a40a-ae9e72d4a27e` |
| 4 | `GET /v1/accounts/me` | 200 | 20 | `qa-e3ae69cb-de5e-4ebe-97d9-5379213f496b` |
| 5 | `GET /v1/accounts/me` | 200 | 8 | `qa-ea9d8e2c-7a49-4158-92ab-6513532b4f53` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-462d3fc0-6886-43e8-9183-5c44cd1cc6c2` |
| 7 | `GET /v1/accounts/me` | 401 | 4 | `qa-e5eb554a-415f-4d97-9567-23197b53e027` |
| 8 | `POST /v1/auth/token` | 200 | 8 | `qa-73b71929-1a8e-42d3-bdb9-5a2c288cb69f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-e12be810-130e-438b-b14f-552f0e203be9` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-b1c0169b-f67b-4b5a-95fd-2ea90efb0b8e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c561dab4-d7df-472d-b640-f8eec4e9cbc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c561dab4-d7df-472d-b640-f8eec4e9cbc2
Content-Type: application/json

--- request body ---
{"handle":"qa-dd479f28e982","displayName":"QA dd479f28e982","password":"****","region":"eu"}

--- response: 201 in 316 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c561dab4-d7df-472d-b640-f8eec4e9cbc2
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
Location: /v1/accounts/qa-dd479f28e982
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d5aa2c8-aec4-4175-97b6-6a38bcf1a6dc","handle":"qa-dd479f28e982","displayName":"QA dd479f28e982","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.222630712Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3b046af1-3d24-41b4-8a83-212ccd22c21a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b046af1-3d24-41b4-8a83-212ccd22c21a
Content-Type: application/json

--- request body ---
{"handle":"qa-dd479f28e982","password":"****","ttlSeconds":1}

--- response: 200 in 50 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b046af1-3d24-41b4-8a83-212ccd22c21a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_5d5aa2c8-aec4-4175-97b6-6a38bcf1a6dc"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac24f62b-24df-481e-a40a-ae9e72d4a27e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac24f62b-24df-481e-a40a-ae9e72d4a27e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac24f62b-24df-481e-a40a-ae9e72d4a27e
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

{"id":"acc_5d5aa2c8-aec4-4175-97b6-6a38bcf1a6dc","handle":"qa-dd479f28e982","displayName":"QA dd479f28e982","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.222630712Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-e3ae69cb-de5e-4ebe-97d9-5379213f496b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3ae69cb-de5e-4ebe-97d9-5379213f496b
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3ae69cb-de5e-4ebe-97d9-5379213f496b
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

{"id":"acc_5d5aa2c8-aec4-4175-97b6-6a38bcf1a6dc","handle":"qa-dd479f28e982","displayName":"QA dd479f28e982","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.222630712Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea9d8e2c-7a49-4158-92ab-6513532b4f53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea9d8e2c-7a49-4158-92ab-6513532b4f53
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea9d8e2c-7a49-4158-92ab-6513532b4f53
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

{"id":"acc_5d5aa2c8-aec4-4175-97b6-6a38bcf1a6dc","handle":"qa-dd479f28e982","displayName":"QA dd479f28e982","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.222630712Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-462d3fc0-6886-43e8-9183-5c44cd1cc6c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-462d3fc0-6886-43e8-9183-5c44cd1cc6c2
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-462d3fc0-6886-43e8-9183-5c44cd1cc6c2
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-462d3fc0-6886-43e8-9183-5c44cd1cc6c2"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5eb554a-415f-4d97-9567-23197b53e027

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5eb554a-415f-4d97-9567-23197b53e027
Content-Type: application/json

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5eb554a-415f-4d97-9567-23197b53e027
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-e5eb554a-415f-4d97-9567-23197b53e027"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-73b71929-1a8e-42d3-bdb9-5a2c288cb69f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73b71929-1a8e-42d3-bdb9-5a2c288cb69f
Content-Type: application/json

--- request body ---
{"handle":"qa-dd479f28e982","password":"****"}

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-73b71929-1a8e-42d3-bdb9-5a2c288cb69f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d5aa2c8-aec4-4175-97b6-6a38bcf1a6dc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e12be810-130e-438b-b14f-552f0e203be9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e12be810-130e-438b-b14f-552f0e203be9
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e12be810-130e-438b-b14f-552f0e203be9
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
correlation: qa-b1c0169b-f67b-4b5a-95fd-2ea90efb0b8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1c0169b-f67b-4b5a-95fd-2ea90efb0b8e
Content-Type: application/json

--- request body ---
{"handle":"qa-dd479f28e982","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1c0169b-f67b-4b5a-95fd-2ea90efb0b8e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1c0169b-f67b-4b5a-95fd-2ea90efb0b8e"}
```
