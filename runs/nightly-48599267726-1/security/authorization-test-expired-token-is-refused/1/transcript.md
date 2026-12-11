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
| 1 | `POST /v1/accounts` | 201 | 421 | `qa-7fd45ec6-9799-44db-8110-03690423ae26` |
| 2 | `POST /v1/auth/token` | 200 | 106 | `qa-ce714a35-5907-47eb-8672-333322c21131` |
| 3 | `GET /v1/accounts/me` | 200 | 32 | `qa-f0879d81-f381-4f51-983b-136314bfb269` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-815938cb-ffa1-4920-b96e-b118d320854b` |
| 5 | `GET /v1/accounts/me` | 200 | 22 | `qa-8d051aee-4e5d-47b6-8f19-2494fb83a119` |
| 6 | `GET /v1/accounts/me` | 401 | 6 | `qa-772e77b6-5297-4458-9a3b-587ff0297f85` |
| 7 | `GET /v1/accounts/me` | 401 | 12 | `qa-000a3713-c456-48f4-a0c2-f3ce65b7c284` |
| 8 | `POST /v1/auth/token` | 200 | 10 | `qa-d550a4b9-abf5-410c-b5e9-d222a7376c66` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-08630afc-5e95-4cec-8b0d-d29ff160b614` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-97fd1496-b6ec-4ae0-b1b6-9157e99bc491` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7fd45ec6-9799-44db-8110-03690423ae26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fd45ec6-9799-44db-8110-03690423ae26
Content-Type: application/json

--- request body ---
{"handle":"qa-e14c4c3f2b43","displayName":"QA e14c4c3f2b43","password":"****","region":"eu"}

--- response: 201 in 421 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fd45ec6-9799-44db-8110-03690423ae26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-e14c4c3f2b43
X-Served-Region: eu
Content-Length: 181

{"id":"acc_838d6ba6-d4e8-48da-a018-ff5b65ed0351","handle":"qa-e14c4c3f2b43","displayName":"QA e14c4c3f2b43","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.480153072Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ce714a35-5907-47eb-8672-333322c21131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce714a35-5907-47eb-8672-333322c21131
Content-Type: application/json

--- request body ---
{"handle":"qa-e14c4c3f2b43","password":"****","ttlSeconds":1}

--- response: 200 in 106 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce714a35-5907-47eb-8672-333322c21131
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_838d6ba6-d4e8-48da-a018-ff5b65ed0351"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0879d81-f381-4f51-983b-136314bfb269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0879d81-f381-4f51-983b-136314bfb269
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0879d81-f381-4f51-983b-136314bfb269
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

{"id":"acc_838d6ba6-d4e8-48da-a018-ff5b65ed0351","handle":"qa-e14c4c3f2b43","displayName":"QA e14c4c3f2b43","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.480153072Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-815938cb-ffa1-4920-b96e-b118d320854b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-815938cb-ffa1-4920-b96e-b118d320854b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-815938cb-ffa1-4920-b96e-b118d320854b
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

{"id":"acc_838d6ba6-d4e8-48da-a018-ff5b65ed0351","handle":"qa-e14c4c3f2b43","displayName":"QA e14c4c3f2b43","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.480153072Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d051aee-4e5d-47b6-8f19-2494fb83a119

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d051aee-4e5d-47b6-8f19-2494fb83a119
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d051aee-4e5d-47b6-8f19-2494fb83a119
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

{"id":"acc_838d6ba6-d4e8-48da-a018-ff5b65ed0351","handle":"qa-e14c4c3f2b43","displayName":"QA e14c4c3f2b43","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.480153072Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-772e77b6-5297-4458-9a3b-587ff0297f85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-772e77b6-5297-4458-9a3b-587ff0297f85
Content-Type: application/json

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-772e77b6-5297-4458-9a3b-587ff0297f85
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-772e77b6-5297-4458-9a3b-587ff0297f85"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-000a3713-c456-48f4-a0c2-f3ce65b7c284

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-000a3713-c456-48f4-a0c2-f3ce65b7c284
Content-Type: application/json

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-000a3713-c456-48f4-a0c2-f3ce65b7c284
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-000a3713-c456-48f4-a0c2-f3ce65b7c284"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-d550a4b9-abf5-410c-b5e9-d222a7376c66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d550a4b9-abf5-410c-b5e9-d222a7376c66
Content-Type: application/json

--- request body ---
{"handle":"qa-e14c4c3f2b43","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d550a4b9-abf5-410c-b5e9-d222a7376c66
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_838d6ba6-d4e8-48da-a018-ff5b65ed0351"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-08630afc-5e95-4cec-8b0d-d29ff160b614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08630afc-5e95-4cec-8b0d-d29ff160b614
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-08630afc-5e95-4cec-8b0d-d29ff160b614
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
correlation: qa-97fd1496-b6ec-4ae0-b1b6-9157e99bc491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97fd1496-b6ec-4ae0-b1b6-9157e99bc491
Content-Type: application/json

--- request body ---
{"handle":"qa-e14c4c3f2b43","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97fd1496-b6ec-4ae0-b1b6-9157e99bc491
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-97fd1496-b6ec-4ae0-b1b6-9157e99bc491"}
```
