# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 342 | `qa-c0dfb5b5-64fc-4fc4-8dda-145f840bbf05` |
| 2 | `POST /v1/auth/token` | 200 | 43 | `qa-3c06e6c3-69d2-4317-bec0-57302e32966d` |
| 3 | `GET /v1/accounts/me` | 200 | 26 | `qa-117ebeda-612e-4aab-89d6-1faffb95cd8a` |
| 4 | `GET /v1/accounts/me` | 200 | 15 | `qa-237e5c8e-a6c0-433f-8dc2-a36a7e1db357` |
| 5 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-031796f0-e3ed-4503-8a5a-36ec0522d3c9` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-fcf49483-fe89-40fa-9b44-66510fd10cf9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c0dfb5b5-64fc-4fc4-8dda-145f840bbf05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0dfb5b5-64fc-4fc4-8dda-145f840bbf05
Content-Type: application/json

--- request body ---
{"handle":"qa-9da29e1166e6","displayName":"QA 9da29e1166e6","password":"****","region":"eu"}

--- response: 201 in 342 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0dfb5b5-64fc-4fc4-8dda-145f840bbf05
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
Location: /v1/accounts/qa-9da29e1166e6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f997de83-cdeb-42d0-b405-6e441aaf8e4b","handle":"qa-9da29e1166e6","displayName":"QA 9da29e1166e6","region":"eu","role":"user","createdAt":"2026-12-18T08:27:54.374350829Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3c06e6c3-69d2-4317-bec0-57302e32966d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c06e6c3-69d2-4317-bec0-57302e32966d
Content-Type: application/json

--- request body ---
{"handle":"qa-9da29e1166e6","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c06e6c3-69d2-4317-bec0-57302e32966d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f997de83-cdeb-42d0-b405-6e441aaf8e4b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-117ebeda-612e-4aab-89d6-1faffb95cd8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-117ebeda-612e-4aab-89d6-1faffb95cd8a
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-117ebeda-612e-4aab-89d6-1faffb95cd8a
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

{"id":"acc_f997de83-cdeb-42d0-b405-6e441aaf8e4b","handle":"qa-9da29e1166e6","displayName":"QA 9da29e1166e6","region":"eu","role":"user","createdAt":"2026-12-18T08:27:54.374350829Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-237e5c8e-a6c0-433f-8dc2-a36a7e1db357

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-237e5c8e-a6c0-433f-8dc2-a36a7e1db357
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-237e5c8e-a6c0-433f-8dc2-a36a7e1db357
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

{"id":"acc_f997de83-cdeb-42d0-b405-6e441aaf8e4b","handle":"qa-9da29e1166e6","displayName":"QA 9da29e1166e6","region":"eu","role":"user","createdAt":"2026-12-18T08:27:54.374350829Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-031796f0-e3ed-4503-8a5a-36ec0522d3c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-031796f0-e3ed-4503-8a5a-36ec0522d3c9
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-031796f0-e3ed-4503-8a5a-36ec0522d3c9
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
correlation: qa-fcf49483-fe89-40fa-9b44-66510fd10cf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcf49483-fe89-40fa-9b44-66510fd10cf9
Content-Type: application/json

--- request body ---
{"handle":"qa-9da29e1166e6","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fcf49483-fe89-40fa-9b44-66510fd10cf9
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fcf49483-fe89-40fa-9b44-66510fd10cf9"}
```
