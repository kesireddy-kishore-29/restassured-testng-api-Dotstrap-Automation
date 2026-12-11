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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-05d26e6a-9857-4b38-a764-bd4ff54c78bc` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-d379fb04-ebbc-43d6-98d0-9fa7c511bedb` |
| 3 | `GET /v1/accounts/me` | 200 | 18 | `qa-2320e4e4-d495-4174-ac5d-3a3bcee0a456` |
| 4 | `GET /v1/accounts/me` | 200 | 26 | `qa-cb5ffbdc-ebfd-44d2-bc08-583f85dfcf16` |
| 5 | `GET /v1/accounts/me` | 200 | 5 | `qa-e59293bf-6ccf-444d-9000-d52c496d5fd3` |
| 6 | `GET /v1/accounts/me` | 401 | 14 | `qa-17404a19-955e-4eaa-a34b-d820408bd220` |
| 7 | `GET /v1/accounts/me` | 401 | 11 | `qa-90c9dc5e-2232-4ea4-a3e3-ab850f95ef30` |
| 8 | `POST /v1/auth/token` | 200 | 10 | `qa-b5e81413-94e5-4cfc-b465-bb18987763bf` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-9fd58a02-24bc-4be5-b674-175b47158d5a` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-58ef68fc-1de3-4e8a-b746-1991095853fb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-05d26e6a-9857-4b38-a764-bd4ff54c78bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05d26e6a-9857-4b38-a764-bd4ff54c78bc
Content-Type: application/json

--- request body ---
{"handle":"qa-8d6dc4a80fcb","displayName":"QA 8d6dc4a80fcb","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-05d26e6a-9857-4b38-a764-bd4ff54c78bc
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
Location: /v1/accounts/qa-8d6dc4a80fcb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7184490-e5c4-4056-8f50-d6ef9338e453","handle":"qa-8d6dc4a80fcb","displayName":"QA 8d6dc4a80fcb","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.893044541Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d379fb04-ebbc-43d6-98d0-9fa7c511bedb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d379fb04-ebbc-43d6-98d0-9fa7c511bedb
Content-Type: application/json

--- request body ---
{"handle":"qa-8d6dc4a80fcb","password":"****","ttlSeconds":1}

--- response: 200 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-d379fb04-ebbc-43d6-98d0-9fa7c511bedb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_e7184490-e5c4-4056-8f50-d6ef9338e453"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-2320e4e4-d495-4174-ac5d-3a3bcee0a456

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2320e4e4-d495-4174-ac5d-3a3bcee0a456
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2320e4e4-d495-4174-ac5d-3a3bcee0a456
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

{"id":"acc_e7184490-e5c4-4056-8f50-d6ef9338e453","handle":"qa-8d6dc4a80fcb","displayName":"QA 8d6dc4a80fcb","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.893044541Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-cb5ffbdc-ebfd-44d2-bc08-583f85dfcf16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb5ffbdc-ebfd-44d2-bc08-583f85dfcf16
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb5ffbdc-ebfd-44d2-bc08-583f85dfcf16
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

{"id":"acc_e7184490-e5c4-4056-8f50-d6ef9338e453","handle":"qa-8d6dc4a80fcb","displayName":"QA 8d6dc4a80fcb","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.893044541Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-e59293bf-6ccf-444d-9000-d52c496d5fd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e59293bf-6ccf-444d-9000-d52c496d5fd3
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e59293bf-6ccf-444d-9000-d52c496d5fd3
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

{"id":"acc_e7184490-e5c4-4056-8f50-d6ef9338e453","handle":"qa-8d6dc4a80fcb","displayName":"QA 8d6dc4a80fcb","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.893044541Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-17404a19-955e-4eaa-a34b-d820408bd220

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17404a19-955e-4eaa-a34b-d820408bd220
Content-Type: application/json

--- response: 401 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17404a19-955e-4eaa-a34b-d820408bd220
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-17404a19-955e-4eaa-a34b-d820408bd220"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-90c9dc5e-2232-4ea4-a3e3-ab850f95ef30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90c9dc5e-2232-4ea4-a3e3-ab850f95ef30
Content-Type: application/json

--- response: 401 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90c9dc5e-2232-4ea4-a3e3-ab850f95ef30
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-90c9dc5e-2232-4ea4-a3e3-ab850f95ef30"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-b5e81413-94e5-4cfc-b465-bb18987763bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5e81413-94e5-4cfc-b465-bb18987763bf
Content-Type: application/json

--- request body ---
{"handle":"qa-8d6dc4a80fcb","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5e81413-94e5-4cfc-b465-bb18987763bf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7184490-e5c4-4056-8f50-d6ef9338e453"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9fd58a02-24bc-4be5-b674-175b47158d5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fd58a02-24bc-4be5-b674-175b47158d5a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9fd58a02-24bc-4be5-b674-175b47158d5a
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
correlation: qa-58ef68fc-1de3-4e8a-b746-1991095853fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58ef68fc-1de3-4e8a-b746-1991095853fb
Content-Type: application/json

--- request body ---
{"handle":"qa-8d6dc4a80fcb","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58ef68fc-1de3-4e8a-b746-1991095853fb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-58ef68fc-1de3-4e8a-b746-1991095853fb"}
```
