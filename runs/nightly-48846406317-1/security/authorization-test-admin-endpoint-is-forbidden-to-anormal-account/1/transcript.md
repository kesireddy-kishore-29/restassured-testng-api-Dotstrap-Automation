# Transcript: A normal account cannot use the admin endpoint

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#adminEndpointIsForbiddenToANormalAccount` |
| Features | FEAT-SEC-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-0903baaf-bcca-4fa9-aa95-ce34f4089263` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-6629a41c-858e-4ea9-93b6-7e5f985a99a7` |
| 3 | `GET /v1/admin/stats` | 403 | 12 | `qa-4fda90e3-4dcd-4250-adde-640ef24fa244` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-160849ad-77f3-41d7-a34d-ebe4c011da6e` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-4f24ebab-9954-4b14-9886-7a1a3dbdb54e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0903baaf-bcca-4fa9-aa95-ce34f4089263

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0903baaf-bcca-4fa9-aa95-ce34f4089263
Content-Type: application/json

--- request body ---
{"handle":"qa-73e9ab8c2ee6","displayName":"QA 73e9ab8c2ee6","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0903baaf-bcca-4fa9-aa95-ce34f4089263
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
Location: /v1/accounts/qa-73e9ab8c2ee6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aeade09d-011a-4136-bef1-bb9f28e24d06","handle":"qa-73e9ab8c2ee6","displayName":"QA 73e9ab8c2ee6","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.873026664Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6629a41c-858e-4ea9-93b6-7e5f985a99a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6629a41c-858e-4ea9-93b6-7e5f985a99a7
Content-Type: application/json

--- request body ---
{"handle":"qa-73e9ab8c2ee6","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6629a41c-858e-4ea9-93b6-7e5f985a99a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aeade09d-011a-4136-bef1-bb9f28e24d06"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-4fda90e3-4dcd-4250-adde-640ef24fa244

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fda90e3-4dcd-4250-adde-640ef24fa244
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4fda90e3-4dcd-4250-adde-640ef24fa244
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
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-4fda90e3-4dcd-4250-adde-640ef24fa244"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-160849ad-77f3-41d7-a34d-ebe4c011da6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-160849ad-77f3-41d7-a34d-ebe4c011da6e
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-160849ad-77f3-41d7-a34d-ebe4c011da6e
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4f24ebab-9954-4b14-9886-7a1a3dbdb54e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f24ebab-9954-4b14-9886-7a1a3dbdb54e
Content-Type: application/json

--- request body ---
{"handle":"qa-73e9ab8c2ee6","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f24ebab-9954-4b14-9886-7a1a3dbdb54e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f24ebab-9954-4b14-9886-7a1a3dbdb54e"}
```
