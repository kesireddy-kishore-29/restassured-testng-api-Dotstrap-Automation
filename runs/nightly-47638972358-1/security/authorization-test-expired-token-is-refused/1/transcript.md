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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-d874b2e5-72e9-4e4f-9261-a4037474abbe` |
| 2 | `POST /v1/auth/token` | 200 | 11 | `qa-efadf34c-8a97-459f-babe-ddc760a0249a` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-02be5303-f8c6-4c63-8dd9-cb64a00a5053` |
| 4 | `GET /v1/accounts/me` | 200 | 7 | `qa-0f5e45a2-a31d-4f55-ae65-ec06461fa9f4` |
| 5 | `GET /v1/accounts/me` | 200 | 9 | `qa-f3db4367-d356-45c0-b953-e9292ddbea6b` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-6a84d9cd-faa8-4ef7-ab7a-a5bd228056a4` |
| 7 | `GET /v1/accounts/me` | 401 | 3 | `qa-b1dbd33a-7ea1-4a49-9936-2579406438d5` |
| 8 | `POST /v1/auth/token` | 200 | 7 | `qa-101ac88d-4f4a-4991-95c9-5a8553f0eac9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-cac7c186-3d2a-4a80-8428-f21a8a9d41f0` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-82f3b7b9-79e0-4ef3-bcbe-dc865832a1c8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d874b2e5-72e9-4e4f-9261-a4037474abbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d874b2e5-72e9-4e4f-9261-a4037474abbe
Content-Type: application/json

--- request body ---
{"handle":"qa-bf21ba2e9237","displayName":"QA bf21ba2e9237","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-d874b2e5-72e9-4e4f-9261-a4037474abbe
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
Location: /v1/accounts/qa-bf21ba2e9237
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac9a50ee-f9a4-4c84-9abc-eb0ebfbbf24d","handle":"qa-bf21ba2e9237","displayName":"QA bf21ba2e9237","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.933406967Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-efadf34c-8a97-459f-babe-ddc760a0249a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efadf34c-8a97-459f-babe-ddc760a0249a
Content-Type: application/json

--- request body ---
{"handle":"qa-bf21ba2e9237","password":"****","ttlSeconds":1}

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-efadf34c-8a97-459f-babe-ddc760a0249a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_ac9a50ee-f9a4-4c84-9abc-eb0ebfbbf24d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-02be5303-f8c6-4c63-8dd9-cb64a00a5053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02be5303-f8c6-4c63-8dd9-cb64a00a5053
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-02be5303-f8c6-4c63-8dd9-cb64a00a5053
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

{"id":"acc_ac9a50ee-f9a4-4c84-9abc-eb0ebfbbf24d","handle":"qa-bf21ba2e9237","displayName":"QA bf21ba2e9237","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.933406967Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f5e45a2-a31d-4f55-ae65-ec06461fa9f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f5e45a2-a31d-4f55-ae65-ec06461fa9f4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f5e45a2-a31d-4f55-ae65-ec06461fa9f4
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

{"id":"acc_ac9a50ee-f9a4-4c84-9abc-eb0ebfbbf24d","handle":"qa-bf21ba2e9237","displayName":"QA bf21ba2e9237","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.933406967Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3db4367-d356-45c0-b953-e9292ddbea6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3db4367-d356-45c0-b953-e9292ddbea6b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3db4367-d356-45c0-b953-e9292ddbea6b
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

{"id":"acc_ac9a50ee-f9a4-4c84-9abc-eb0ebfbbf24d","handle":"qa-bf21ba2e9237","displayName":"QA bf21ba2e9237","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.933406967Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a84d9cd-faa8-4ef7-ab7a-a5bd228056a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a84d9cd-faa8-4ef7-ab7a-a5bd228056a4
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a84d9cd-faa8-4ef7-ab7a-a5bd228056a4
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-6a84d9cd-faa8-4ef7-ab7a-a5bd228056a4"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-b1dbd33a-7ea1-4a49-9936-2579406438d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1dbd33a-7ea1-4a49-9936-2579406438d5
Content-Type: application/json

--- response: 401 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1dbd33a-7ea1-4a49-9936-2579406438d5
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-b1dbd33a-7ea1-4a49-9936-2579406438d5"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-101ac88d-4f4a-4991-95c9-5a8553f0eac9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-101ac88d-4f4a-4991-95c9-5a8553f0eac9
Content-Type: application/json

--- request body ---
{"handle":"qa-bf21ba2e9237","password":"****"}

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-101ac88d-4f4a-4991-95c9-5a8553f0eac9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac9a50ee-f9a4-4c84-9abc-eb0ebfbbf24d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cac7c186-3d2a-4a80-8428-f21a8a9d41f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cac7c186-3d2a-4a80-8428-f21a8a9d41f0
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cac7c186-3d2a-4a80-8428-f21a8a9d41f0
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
correlation: qa-82f3b7b9-79e0-4ef3-bcbe-dc865832a1c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82f3b7b9-79e0-4ef3-bcbe-dc865832a1c8
Content-Type: application/json

--- request body ---
{"handle":"qa-bf21ba2e9237","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82f3b7b9-79e0-4ef3-bcbe-dc865832a1c8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82f3b7b9-79e0-4ef3-bcbe-dc865832a1c8"}
```
