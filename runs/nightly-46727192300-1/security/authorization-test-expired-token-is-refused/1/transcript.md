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
| 1 | `POST /v1/accounts` | 201 | 87 | `qa-bc432715-afdb-4ea5-a011-71d73fc77549` |
| 2 | `POST /v1/auth/token` | 200 | 91 | `qa-165ca4db-ca32-44b2-900d-f4c33ab91965` |
| 3 | `GET /v1/accounts/me` | 200 | 18 | `qa-c13dea5a-6cff-4095-a83f-6daf006f216d` |
| 4 | `GET /v1/accounts/me` | 200 | 8 | `qa-299b42f5-3e67-4eb8-8712-1cd5f6c2bd66` |
| 5 | `GET /v1/accounts/me` | 200 | 4 | `qa-1f508794-d299-4261-8615-1b974d4b6d66` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-462cb093-5593-4bcb-b12c-876a95f8a7b6` |
| 7 | `GET /v1/accounts/me` | 401 | 4 | `qa-3f58459b-0352-4aaa-bd76-c2a5f661d208` |
| 8 | `POST /v1/auth/token` | 200 | 6 | `qa-64895a87-7636-4de2-8a15-05658be0cc29` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-67491b12-6389-4a0d-a50e-c8737ba82567` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-8f36855b-31e4-4375-bf96-d88151271c4c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc432715-afdb-4ea5-a011-71d73fc77549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc432715-afdb-4ea5-a011-71d73fc77549
Content-Type: application/json

--- request body ---
{"handle":"qa-337f0840375c","displayName":"QA 337f0840375c","password":"****","region":"eu"}

--- response: 201 in 87 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc432715-afdb-4ea5-a011-71d73fc77549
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
Location: /v1/accounts/qa-337f0840375c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2f499d1-1473-48d5-a470-ad245fc72ce3","handle":"qa-337f0840375c","displayName":"QA 337f0840375c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.405850746Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-165ca4db-ca32-44b2-900d-f4c33ab91965

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-165ca4db-ca32-44b2-900d-f4c33ab91965
Content-Type: application/json

--- request body ---
{"handle":"qa-337f0840375c","password":"****","ttlSeconds":1}

--- response: 200 in 91 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-165ca4db-ca32-44b2-900d-f4c33ab91965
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
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_a2f499d1-1473-48d5-a470-ad245fc72ce3"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-c13dea5a-6cff-4095-a83f-6daf006f216d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c13dea5a-6cff-4095-a83f-6daf006f216d
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-c13dea5a-6cff-4095-a83f-6daf006f216d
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

{"id":"acc_a2f499d1-1473-48d5-a470-ad245fc72ce3","handle":"qa-337f0840375c","displayName":"QA 337f0840375c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.405850746Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-299b42f5-3e67-4eb8-8712-1cd5f6c2bd66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-299b42f5-3e67-4eb8-8712-1cd5f6c2bd66
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-299b42f5-3e67-4eb8-8712-1cd5f6c2bd66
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

{"id":"acc_a2f499d1-1473-48d5-a470-ad245fc72ce3","handle":"qa-337f0840375c","displayName":"QA 337f0840375c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.405850746Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f508794-d299-4261-8615-1b974d4b6d66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f508794-d299-4261-8615-1b974d4b6d66
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f508794-d299-4261-8615-1b974d4b6d66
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

{"id":"acc_a2f499d1-1473-48d5-a470-ad245fc72ce3","handle":"qa-337f0840375c","displayName":"QA 337f0840375c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.405850746Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-462cb093-5593-4bcb-b12c-876a95f8a7b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-462cb093-5593-4bcb-b12c-876a95f8a7b6
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-462cb093-5593-4bcb-b12c-876a95f8a7b6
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-462cb093-5593-4bcb-b12c-876a95f8a7b6"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f58459b-0352-4aaa-bd76-c2a5f661d208

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f58459b-0352-4aaa-bd76-c2a5f661d208
Content-Type: application/json

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f58459b-0352-4aaa-bd76-c2a5f661d208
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-3f58459b-0352-4aaa-bd76-c2a5f661d208"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-64895a87-7636-4de2-8a15-05658be0cc29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64895a87-7636-4de2-8a15-05658be0cc29
Content-Type: application/json

--- request body ---
{"handle":"qa-337f0840375c","password":"****"}

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-64895a87-7636-4de2-8a15-05658be0cc29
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2f499d1-1473-48d5-a470-ad245fc72ce3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67491b12-6389-4a0d-a50e-c8737ba82567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67491b12-6389-4a0d-a50e-c8737ba82567
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-67491b12-6389-4a0d-a50e-c8737ba82567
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
correlation: qa-8f36855b-31e4-4375-bf96-d88151271c4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f36855b-31e4-4375-bf96-d88151271c4c
Content-Type: application/json

--- request body ---
{"handle":"qa-337f0840375c","password":"****"}

--- response: 401 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f36855b-31e4-4375-bf96-d88151271c4c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f36855b-31e4-4375-bf96-d88151271c4c"}
```
