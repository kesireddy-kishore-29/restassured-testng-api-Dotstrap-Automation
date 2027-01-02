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
| 1 | `POST /v1/accounts` | 201 | 318 | `qa-4e23b46b-d1cd-45e7-ad21-fa5a3e45e5f4` |
| 2 | `POST /v1/auth/token` | 200 | 74 | `qa-196a7845-a0f4-44fd-9e8b-0320932e13c3` |
| 3 | `GET /v1/admin/stats` | 403 | 33 | `qa-9f954b3f-4275-4eea-bf70-33e086ca0145` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-33ce4c03-c4dd-4873-acb5-7fae317d6c0f` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-005755e1-8aa5-47b6-afbf-b0febc11e918` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4e23b46b-d1cd-45e7-ad21-fa5a3e45e5f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e23b46b-d1cd-45e7-ad21-fa5a3e45e5f4
Content-Type: application/json

--- request body ---
{"handle":"qa-320a3f21c279","displayName":"QA 320a3f21c279","password":"****","region":"eu"}

--- response: 201 in 318 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e23b46b-d1cd-45e7-ad21-fa5a3e45e5f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-320a3f21c279
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e896f9e2-4448-46f2-b7c7-f35b598ae569","handle":"qa-320a3f21c279","displayName":"QA 320a3f21c279","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.202261677Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-196a7845-a0f4-44fd-9e8b-0320932e13c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-196a7845-a0f4-44fd-9e8b-0320932e13c3
Content-Type: application/json

--- request body ---
{"handle":"qa-320a3f21c279","password":"****"}

--- response: 200 in 74 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-196a7845-a0f4-44fd-9e8b-0320932e13c3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e896f9e2-4448-46f2-b7c7-f35b598ae569"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-9f954b3f-4275-4eea-bf70-33e086ca0145

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f954b3f-4275-4eea-bf70-33e086ca0145
Content-Type: application/json

--- response: 403 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f954b3f-4275-4eea-bf70-33e086ca0145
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-9f954b3f-4275-4eea-bf70-33e086ca0145"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33ce4c03-c4dd-4873-acb5-7fae317d6c0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33ce4c03-c4dd-4873-acb5-7fae317d6c0f
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33ce4c03-c4dd-4873-acb5-7fae317d6c0f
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
correlation: qa-005755e1-8aa5-47b6-afbf-b0febc11e918

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-005755e1-8aa5-47b6-afbf-b0febc11e918
Content-Type: application/json

--- request body ---
{"handle":"qa-320a3f21c279","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-005755e1-8aa5-47b6-afbf-b0febc11e918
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-005755e1-8aa5-47b6-afbf-b0febc11e918"}
```
