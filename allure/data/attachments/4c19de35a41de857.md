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
| 1 | `POST /v1/accounts` | 201 | 291 | `qa-44c7dffd-7c3b-4828-bf1b-49ec17522ae6` |
| 2 | `POST /v1/auth/token` | 200 | 73 | `qa-e44a17aa-28a3-4676-aafa-34580cdeaf5f` |
| 3 | `GET /v1/accounts/me` | 503 | 64 | `qa-28db7411-42ed-4823-9875-5df9c02ea007` |
| 4 | `GET /v1/accounts/me` | 200 | 6 | `qa-0a42331e-a9be-4888-bd9a-2ed671e25c22` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-eb0b5441-2040-4fb2-b84c-9cab195eba1c` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-12996dac-29b5-4ecf-a61d-342d32eb3a82` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-44c7dffd-7c3b-4828-bf1b-49ec17522ae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44c7dffd-7c3b-4828-bf1b-49ec17522ae6
Content-Type: application/json

--- request body ---
{"handle":"qa-03db38489503","displayName":"QA 03db38489503","password":"****","region":"eu"}

--- response: 201 in 291 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-44c7dffd-7c3b-4828-bf1b-49ec17522ae6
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
Location: /v1/accounts/qa-03db38489503
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77a35192-4675-4078-ad46-d3f0123dcc4b","handle":"qa-03db38489503","displayName":"QA 03db38489503","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.190215399Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e44a17aa-28a3-4676-aafa-34580cdeaf5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e44a17aa-28a3-4676-aafa-34580cdeaf5f
Content-Type: application/json

--- request body ---
{"handle":"qa-03db38489503","password":"****"}

--- response: 200 in 73 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e44a17aa-28a3-4676-aafa-34580cdeaf5f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77a35192-4675-4078-ad46-d3f0123dcc4b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-28db7411-42ed-4823-9875-5df9c02ea007

--- request headers ---
Accept: application/json
X-Fault-Key: b66d549c-d60a-4842-9f21-ae09adea5a9e
X-Fault: unavailable-once
X-Correlation-Id: qa-28db7411-42ed-4823-9875-5df9c02ea007
Content-Type: application/json

--- response: 503 in 64 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28db7411-42ed-4823-9875-5df9c02ea007
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-28db7411-42ed-4823-9875-5df9c02ea007"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a42331e-a9be-4888-bd9a-2ed671e25c22

--- request headers ---
Accept: application/json
X-Fault-Key: b66d549c-d60a-4842-9f21-ae09adea5a9e
X-Fault: unavailable-once
X-Correlation-Id: qa-0a42331e-a9be-4888-bd9a-2ed671e25c22
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a42331e-a9be-4888-bd9a-2ed671e25c22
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

{"id":"acc_77a35192-4675-4078-ad46-d3f0123dcc4b","handle":"qa-03db38489503","displayName":"QA 03db38489503","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.190215399Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb0b5441-2040-4fb2-b84c-9cab195eba1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb0b5441-2040-4fb2-b84c-9cab195eba1c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb0b5441-2040-4fb2-b84c-9cab195eba1c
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
correlation: qa-12996dac-29b5-4ecf-a61d-342d32eb3a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12996dac-29b5-4ecf-a61d-342d32eb3a82
Content-Type: application/json

--- request body ---
{"handle":"qa-03db38489503","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12996dac-29b5-4ecf-a61d-342d32eb3a82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-12996dac-29b5-4ecf-a61d-342d32eb3a82"}
```
