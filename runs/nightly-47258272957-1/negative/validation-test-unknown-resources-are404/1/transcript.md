# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-0afc7188-1402-47d0-92e3-df1ff736c372` |
| 2 | `POST /v1/auth/token` | 200 | 61 | `qa-ca2fc5bd-00d5-4ecd-95dc-50b8941bdfa2` |
| 3 | `GET /v1/conversations/{id}` | 404 | 12 | `qa-55c3c3a1-c008-4883-8db1-5a22f57325c1` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 8 | `qa-080a4038-5bee-4f93-b63d-504a7c2c19d1` |
| 5 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-35799a78-cbe8-4e47-b9f3-ce04fc8bfdcf` |
| 6 | `POST /v1/auth/token` | 401 | 20 | `qa-f7ce742a-00bf-4f89-b9e0-c6ba4d9b0ec4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0afc7188-1402-47d0-92e3-df1ff736c372

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0afc7188-1402-47d0-92e3-df1ff736c372
Content-Type: application/json

--- request body ---
{"handle":"qa-2a25a14b835f","displayName":"QA 2a25a14b835f","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0afc7188-1402-47d0-92e3-df1ff736c372
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Location: /v1/accounts/qa-2a25a14b835f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd36acf8-5dbd-48a2-ac30-deb41d735776","handle":"qa-2a25a14b835f","displayName":"QA 2a25a14b835f","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.817735905Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ca2fc5bd-00d5-4ecd-95dc-50b8941bdfa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca2fc5bd-00d5-4ecd-95dc-50b8941bdfa2
Content-Type: application/json

--- request body ---
{"handle":"qa-2a25a14b835f","password":"****"}

--- response: 200 in 61 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca2fc5bd-00d5-4ecd-95dc-50b8941bdfa2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd36acf8-5dbd-48a2-ac30-deb41d735776"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-55c3c3a1-c008-4883-8db1-5a22f57325c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55c3c3a1-c008-4883-8db1-5a22f57325c1
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55c3c3a1-c008-4883-8db1-5a22f57325c1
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-55c3c3a1-c008-4883-8db1-5a22f57325c1"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-080a4038-5bee-4f93-b63d-504a7c2c19d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-080a4038-5bee-4f93-b63d-504a7c2c19d1
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-080a4038-5bee-4f93-b63d-504a7c2c19d1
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-080a4038-5bee-4f93-b63d-504a7c2c19d1"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35799a78-cbe8-4e47-b9f3-ce04fc8bfdcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35799a78-cbe8-4e47-b9f3-ce04fc8bfdcf
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35799a78-cbe8-4e47-b9f3-ce04fc8bfdcf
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f7ce742a-00bf-4f89-b9e0-c6ba4d9b0ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7ce742a-00bf-4f89-b9e0-c6ba4d9b0ec4
Content-Type: application/json

--- request body ---
{"handle":"qa-2a25a14b835f","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f7ce742a-00bf-4f89-b9e0-c6ba4d9b0ec4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f7ce742a-00bf-4f89-b9e0-c6ba4d9b0ec4"}
```
