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
| 1 | `POST /v1/accounts` | 201 | 406 | `qa-5a00325d-82e9-42b4-bc10-a83968e9f73c` |
| 2 | `POST /v1/auth/token` | 200 | 75 | `qa-c26ff1b4-3be9-42a5-8424-9237a5075771` |
| 3 | `GET /v1/accounts/me` | 200 | 71 | `qa-1bcca8ca-65db-4317-98ef-d78f15427b8c` |
| 4 | `GET /v1/accounts/me` | 200 | 17 | `qa-c20abf20-8bfb-4b4d-8a90-dc25091caa63` |
| 5 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-20af8ca7-d26e-4306-970a-f66d395a8e85` |
| 6 | `POST /v1/auth/token` | 401 | 26 | `qa-2ecf70c2-4855-493b-be1e-7bcd7bf04a11` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5a00325d-82e9-42b4-bc10-a83968e9f73c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a00325d-82e9-42b4-bc10-a83968e9f73c
Content-Type: application/json

--- request body ---
{"handle":"qa-9bcc3fdc3914","displayName":"QA 9bcc3fdc3914","password":"****","region":"eu"}

--- response: 201 in 406 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a00325d-82e9-42b4-bc10-a83968e9f73c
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
Location: /v1/accounts/qa-9bcc3fdc3914
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a772465-7c9a-40a4-a147-64c4d33d35b9","handle":"qa-9bcc3fdc3914","displayName":"QA 9bcc3fdc3914","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.483877572Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c26ff1b4-3be9-42a5-8424-9237a5075771

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c26ff1b4-3be9-42a5-8424-9237a5075771
Content-Type: application/json

--- request body ---
{"handle":"qa-9bcc3fdc3914","password":"****"}

--- response: 200 in 75 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c26ff1b4-3be9-42a5-8424-9237a5075771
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a772465-7c9a-40a4-a147-64c4d33d35b9"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1bcca8ca-65db-4317-98ef-d78f15427b8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bcca8ca-65db-4317-98ef-d78f15427b8c
Content-Type: application/json

--- response: 200 in 71 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bcca8ca-65db-4317-98ef-d78f15427b8c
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

{"id":"acc_5a772465-7c9a-40a4-a147-64c4d33d35b9","handle":"qa-9bcc3fdc3914","displayName":"QA 9bcc3fdc3914","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.483877572Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-c20abf20-8bfb-4b4d-8a90-dc25091caa63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c20abf20-8bfb-4b4d-8a90-dc25091caa63
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-c20abf20-8bfb-4b4d-8a90-dc25091caa63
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

{"id":"acc_5a772465-7c9a-40a4-a147-64c4d33d35b9","handle":"qa-9bcc3fdc3914","displayName":"QA 9bcc3fdc3914","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.483877572Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20af8ca7-d26e-4306-970a-f66d395a8e85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20af8ca7-d26e-4306-970a-f66d395a8e85
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20af8ca7-d26e-4306-970a-f66d395a8e85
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
correlation: qa-2ecf70c2-4855-493b-be1e-7bcd7bf04a11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ecf70c2-4855-493b-be1e-7bcd7bf04a11
Content-Type: application/json

--- request body ---
{"handle":"qa-9bcc3fdc3914","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ecf70c2-4855-493b-be1e-7bcd7bf04a11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2ecf70c2-4855-493b-be1e-7bcd7bf04a11"}
```
