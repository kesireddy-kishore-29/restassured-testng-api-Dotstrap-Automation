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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-563b1545-a92c-4f6c-9c7e-16c5594695b8` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-827ca010-feb3-4a5d-870a-2caccff01c26` |
| 3 | `GET /v1/accounts/me` | 200 | 16 | `qa-28028aac-d19f-4e0b-9d90-1269361b9280` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-cccd2b9f-0380-4809-a15d-7311f5c64f12` |
| 5 | `GET /v1/accounts/me` | 200 | 6 | `qa-46cc71fc-2103-4cb7-ae98-00f7069fc635` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-53689221-1099-4218-b682-0f25c26ff7b2` |
| 7 | `GET /v1/accounts/me` | 401 | 4 | `qa-bb694004-a81e-4fc6-988e-80255f566c02` |
| 8 | `POST /v1/auth/token` | 200 | 7 | `qa-e2faf9f9-45a9-4ce3-ac4d-e61c2e31cac0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-4906ea3d-44d2-4815-8008-6e8e32b31c6e` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-969603f8-2ed4-4812-80b3-cb4de195c946` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-563b1545-a92c-4f6c-9c7e-16c5594695b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-563b1545-a92c-4f6c-9c7e-16c5594695b8
Content-Type: application/json

--- request body ---
{"handle":"qa-9252159a6aa1","displayName":"QA 9252159a6aa1","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-563b1545-a92c-4f6c-9c7e-16c5594695b8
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
Location: /v1/accounts/qa-9252159a6aa1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40233ba8-fc91-4f8a-a4b0-8d1c07f6d47a","handle":"qa-9252159a6aa1","displayName":"QA 9252159a6aa1","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.902227880Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-827ca010-feb3-4a5d-870a-2caccff01c26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-827ca010-feb3-4a5d-870a-2caccff01c26
Content-Type: application/json

--- request body ---
{"handle":"qa-9252159a6aa1","password":"****","ttlSeconds":1}

--- response: 200 in 20 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-827ca010-feb3-4a5d-870a-2caccff01c26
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_40233ba8-fc91-4f8a-a4b0-8d1c07f6d47a"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-28028aac-d19f-4e0b-9d90-1269361b9280

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28028aac-d19f-4e0b-9d90-1269361b9280
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-28028aac-d19f-4e0b-9d90-1269361b9280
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

{"id":"acc_40233ba8-fc91-4f8a-a4b0-8d1c07f6d47a","handle":"qa-9252159a6aa1","displayName":"QA 9252159a6aa1","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.902227880Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-cccd2b9f-0380-4809-a15d-7311f5c64f12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cccd2b9f-0380-4809-a15d-7311f5c64f12
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-cccd2b9f-0380-4809-a15d-7311f5c64f12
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

{"id":"acc_40233ba8-fc91-4f8a-a4b0-8d1c07f6d47a","handle":"qa-9252159a6aa1","displayName":"QA 9252159a6aa1","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.902227880Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-46cc71fc-2103-4cb7-ae98-00f7069fc635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46cc71fc-2103-4cb7-ae98-00f7069fc635
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-46cc71fc-2103-4cb7-ae98-00f7069fc635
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

{"id":"acc_40233ba8-fc91-4f8a-a4b0-8d1c07f6d47a","handle":"qa-9252159a6aa1","displayName":"QA 9252159a6aa1","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.902227880Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-53689221-1099-4218-b682-0f25c26ff7b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53689221-1099-4218-b682-0f25c26ff7b2
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53689221-1099-4218-b682-0f25c26ff7b2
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-53689221-1099-4218-b682-0f25c26ff7b2"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb694004-a81e-4fc6-988e-80255f566c02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb694004-a81e-4fc6-988e-80255f566c02
Content-Type: application/json

--- response: 401 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb694004-a81e-4fc6-988e-80255f566c02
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-bb694004-a81e-4fc6-988e-80255f566c02"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-e2faf9f9-45a9-4ce3-ac4d-e61c2e31cac0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2faf9f9-45a9-4ce3-ac4d-e61c2e31cac0
Content-Type: application/json

--- request body ---
{"handle":"qa-9252159a6aa1","password":"****"}

--- response: 200 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2faf9f9-45a9-4ce3-ac4d-e61c2e31cac0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40233ba8-fc91-4f8a-a4b0-8d1c07f6d47a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4906ea3d-44d2-4815-8008-6e8e32b31c6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4906ea3d-44d2-4815-8008-6e8e32b31c6e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4906ea3d-44d2-4815-8008-6e8e32b31c6e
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
correlation: qa-969603f8-2ed4-4812-80b3-cb4de195c946

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-969603f8-2ed4-4812-80b3-cb4de195c946
Content-Type: application/json

--- request body ---
{"handle":"qa-9252159a6aa1","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-969603f8-2ed4-4812-80b3-cb4de195c946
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-969603f8-2ed4-4812-80b3-cb4de195c946"}
```
