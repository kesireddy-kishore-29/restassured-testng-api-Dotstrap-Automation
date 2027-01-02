# Transcript: A 503 with Retry-After is retried after the wait

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#unavailableIsRetriedAfterRetryAfter` |
| Features | FEAT-RES-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 372 | `qa-e13488fb-f9ce-426a-93d0-207d1d1aa6be` |
| 2 | `POST /v1/auth/token` | 200 | 74 | `qa-b3f2ee51-abe3-4395-8514-ac027494ab5e` |
| 3 | `GET /v1/accounts/me` | 503 | 86 | `qa-ed6702c3-88a4-4625-8aef-13aa55300dc6` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-dc9ae61d-1e5a-4c40-9ceb-109b7c7222b3` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e32c92c9-7f1b-4124-a71b-04a36f460755` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-3e46b8fd-0cf0-4867-bb70-28a177e79cc8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e13488fb-f9ce-426a-93d0-207d1d1aa6be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e13488fb-f9ce-426a-93d0-207d1d1aa6be
Content-Type: application/json

--- request body ---
{"handle":"qa-1809cb7d33c6","displayName":"QA 1809cb7d33c6","password":"****","region":"eu"}

--- response: 201 in 372 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e13488fb-f9ce-426a-93d0-207d1d1aa6be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-1809cb7d33c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0da26df8-4ef0-4680-984f-fd41fd9be488","handle":"qa-1809cb7d33c6","displayName":"QA 1809cb7d33c6","region":"eu","role":"user","createdAt":"2026-12-30T09:31:20.732463685Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b3f2ee51-abe3-4395-8514-ac027494ab5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3f2ee51-abe3-4395-8514-ac027494ab5e
Content-Type: application/json

--- request body ---
{"handle":"qa-1809cb7d33c6","password":"****"}

--- response: 200 in 74 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3f2ee51-abe3-4395-8514-ac027494ab5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0da26df8-4ef0-4680-984f-fd41fd9be488"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed6702c3-88a4-4625-8aef-13aa55300dc6

--- request headers ---
Accept: application/json
X-Fault-Key: 7fba9070-07de-431c-8f16-1f4521b6cedf
X-Fault: unavailable-once
X-Correlation-Id: qa-ed6702c3-88a4-4625-8aef-13aa55300dc6
Content-Type: application/json

--- response: 503 in 86 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed6702c3-88a4-4625-8aef-13aa55300dc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-ed6702c3-88a4-4625-8aef-13aa55300dc6"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc9ae61d-1e5a-4c40-9ceb-109b7c7222b3

--- request headers ---
Accept: application/json
X-Fault-Key: 7fba9070-07de-431c-8f16-1f4521b6cedf
X-Fault: unavailable-once
X-Correlation-Id: qa-dc9ae61d-1e5a-4c40-9ceb-109b7c7222b3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc9ae61d-1e5a-4c40-9ceb-109b7c7222b3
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

{"id":"acc_0da26df8-4ef0-4680-984f-fd41fd9be488","handle":"qa-1809cb7d33c6","displayName":"QA 1809cb7d33c6","region":"eu","role":"user","createdAt":"2026-12-30T09:31:20.732463685Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e32c92c9-7f1b-4124-a71b-04a36f460755

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e32c92c9-7f1b-4124-a71b-04a36f460755
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e32c92c9-7f1b-4124-a71b-04a36f460755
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3e46b8fd-0cf0-4867-bb70-28a177e79cc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e46b8fd-0cf0-4867-bb70-28a177e79cc8
Content-Type: application/json

--- request body ---
{"handle":"qa-1809cb7d33c6","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e46b8fd-0cf0-4867-bb70-28a177e79cc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3e46b8fd-0cf0-4867-bb70-28a177e79cc8"}
```
