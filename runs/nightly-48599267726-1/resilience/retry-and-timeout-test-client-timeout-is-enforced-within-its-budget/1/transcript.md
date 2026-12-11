# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-b1815d88-6b9c-465d-9133-b85a9b294322` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-94d5af62-3bb5-4318-acc0-e06b9acb8eaf` |
| 3 | `GET /v1/accounts/me` | error | 815 | `qa-339d81aa-0e6a-4101-bb61-c6e3bfcddacd` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-e140825f-e8fb-4ad6-91e5-4e78b2c0ef37` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-071e4303-c6ff-4645-8fb8-d28a9c9b2044` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-c34aee87-66cd-44db-ad13-f74ced9b3fc2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b1815d88-6b9c-465d-9133-b85a9b294322

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1815d88-6b9c-465d-9133-b85a9b294322
Content-Type: application/json

--- request body ---
{"handle":"qa-f21baf5321ac","displayName":"QA f21baf5321ac","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1815d88-6b9c-465d-9133-b85a9b294322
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
Location: /v1/accounts/qa-f21baf5321ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4cad4e58-acc3-4e46-a5a9-f3c1bbac5dd5","handle":"qa-f21baf5321ac","displayName":"QA f21baf5321ac","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.580944889Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-94d5af62-3bb5-4318-acc0-e06b9acb8eaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94d5af62-3bb5-4318-acc0-e06b9acb8eaf
Content-Type: application/json

--- request body ---
{"handle":"qa-f21baf5321ac","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-94d5af62-3bb5-4318-acc0-e06b9acb8eaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4cad4e58-acc3-4e46-a5a9-f3c1bbac5dd5"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-339d81aa-0e6a-4101-bb61-c6e3bfcddacd

--- request headers ---
Accept: application/json
X-Fault-Key: 3c04035e-e2b6-402c-aa00-95a16e8f7736
X-Fault: latency=4000
X-Correlation-Id: qa-339d81aa-0e6a-4101-bb61-c6e3bfcddacd
Content-Type: application/json

--- response: none in 815 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-e140825f-e8fb-4ad6-91e5-4e78b2c0ef37

--- request headers ---
Accept: application/json
X-Fault-Key: 3c04035e-e2b6-402c-aa00-95a16e8f7736
X-Fault: latency=4000
X-Correlation-Id: qa-e140825f-e8fb-4ad6-91e5-4e78b2c0ef37
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-071e4303-c6ff-4645-8fb8-d28a9c9b2044

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-071e4303-c6ff-4645-8fb8-d28a9c9b2044
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-071e4303-c6ff-4645-8fb8-d28a9c9b2044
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c34aee87-66cd-44db-ad13-f74ced9b3fc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c34aee87-66cd-44db-ad13-f74ced9b3fc2
Content-Type: application/json

--- request body ---
{"handle":"qa-f21baf5321ac","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c34aee87-66cd-44db-ad13-f74ced9b3fc2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c34aee87-66cd-44db-ad13-f74ced9b3fc2"}
```
