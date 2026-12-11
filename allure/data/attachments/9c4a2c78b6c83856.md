# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 419 | `qa-b4fc96ed-6e7f-4552-bb6a-6079dfc303ee` |
| 2 | `POST /v1/auth/token` | 200 | 37 | `qa-995f8818-17a9-457d-879e-ddabab059bef` |
| 3 | `PATCH /v1/accounts/me` | 200 | 45 | `qa-acfe2ed3-e1ce-484b-8537-fbb372051f6d` |
| 4 | `GET /v1/accounts/me` | 200 | 16 | `qa-64fbf659-0cdf-4e35-987f-c234516073a0` |
| 5 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-e2f02ef8-af5a-4c3e-8e65-657a7f306e6b` |
| 6 | `POST /v1/auth/token` | 401 | 24 | `qa-a5e60652-1894-4275-bce5-4bc5fe9c20b1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b4fc96ed-6e7f-4552-bb6a-6079dfc303ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4fc96ed-6e7f-4552-bb6a-6079dfc303ee
Content-Type: application/json

--- request body ---
{"handle":"qa-911b2d197d93","displayName":"QA 911b2d197d93","password":"****","region":"eu"}

--- response: 201 in 419 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4fc96ed-6e7f-4552-bb6a-6079dfc303ee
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
Location: /v1/accounts/qa-911b2d197d93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_897ed544-6d9a-41c5-a6ef-97df9c93eafc","handle":"qa-911b2d197d93","displayName":"QA 911b2d197d93","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.501199066Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-995f8818-17a9-457d-879e-ddabab059bef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-995f8818-17a9-457d-879e-ddabab059bef
Content-Type: application/json

--- request body ---
{"handle":"qa-911b2d197d93","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-995f8818-17a9-457d-879e-ddabab059bef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_897ed544-6d9a-41c5-a6ef-97df9c93eafc"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-acfe2ed3-e1ce-484b-8537-fbb372051f6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acfe2ed3-e1ce-484b-8537-fbb372051f6d
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-acfe2ed3-e1ce-484b-8537-fbb372051f6d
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
Content-Length: 179

{"id":"acc_897ed544-6d9a-41c5-a6ef-97df9c93eafc","handle":"qa-911b2d197d93","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.501199066Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-64fbf659-0cdf-4e35-987f-c234516073a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64fbf659-0cdf-4e35-987f-c234516073a0
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-64fbf659-0cdf-4e35-987f-c234516073a0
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
Content-Length: 179

{"id":"acc_897ed544-6d9a-41c5-a6ef-97df9c93eafc","handle":"qa-911b2d197d93","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.501199066Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e2f02ef8-af5a-4c3e-8e65-657a7f306e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2f02ef8-af5a-4c3e-8e65-657a7f306e6b
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e2f02ef8-af5a-4c3e-8e65-657a7f306e6b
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
correlation: qa-a5e60652-1894-4275-bce5-4bc5fe9c20b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5e60652-1894-4275-bce5-4bc5fe9c20b1
Content-Type: application/json

--- request body ---
{"handle":"qa-911b2d197d93","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5e60652-1894-4275-bce5-4bc5fe9c20b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a5e60652-1894-4275-bce5-4bc5fe9c20b1"}
```
