# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 435 | `qa-34390318-8a41-4664-b1b0-c9975829c93e` |
| 2 | `POST /v1/accounts` | 201 | 79 | `qa-c85ec1ff-eb00-4dc6-917f-2d5782a4a21e` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-7a8fc434-5081-4ad4-a5ae-6cd8886c1843` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-82dc2e6e-2a2a-4925-b333-a17be5bdecbc` |
| 5 | `POST /v1/accounts` | 503 | 26 | `qa-a8eb8021-47f2-4d44-8383-e2a134b8cfc6` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-35373497-0510-4b6e-953e-ac2b7e1fde95` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-2a663aab-e85b-4394-bb33-2ded3b8d4be3` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-a46dc1d5-6d90-458a-b134-fa219a2ae09b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-0cd869bb-788b-45dc-8903-29b66e0cdf8f` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-591d947f-6a9d-4beb-afb2-65979d0f1c65` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34390318-8a41-4664-b1b0-c9975829c93e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34390318-8a41-4664-b1b0-c9975829c93e
Content-Type: application/json

--- request body ---
{"handle":"qa-2b5437ff738f","displayName":"QA 2b5437ff738f","password":"****","region":"eu"}

--- response: 201 in 435 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-34390318-8a41-4664-b1b0-c9975829c93e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-2b5437ff738f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c82914b2-cc97-4b31-ac77-b26e46541773","handle":"qa-2b5437ff738f","displayName":"QA 2b5437ff738f","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.017989032Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c85ec1ff-eb00-4dc6-917f-2d5782a4a21e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c85ec1ff-eb00-4dc6-917f-2d5782a4a21e
Content-Type: application/json

--- request body ---
{"handle":"qa-5c33086565c3","displayName":"QA 5c33086565c3","password":"****","region":"eu"}

--- response: 201 in 79 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c85ec1ff-eb00-4dc6-917f-2d5782a4a21e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-5c33086565c3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e7eb6ec-9df4-40c8-8f10-4d3d5690b6cc","handle":"qa-5c33086565c3","displayName":"QA 5c33086565c3","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.392560139Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7a8fc434-5081-4ad4-a5ae-6cd8886c1843

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a8fc434-5081-4ad4-a5ae-6cd8886c1843
Content-Type: application/json

--- request body ---
{"handle":"qa-2b5437ff738f","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a8fc434-5081-4ad4-a5ae-6cd8886c1843
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c82914b2-cc97-4b31-ac77-b26e46541773"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-82dc2e6e-2a2a-4925-b333-a17be5bdecbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82dc2e6e-2a2a-4925-b333-a17be5bdecbc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5c33086565c3","subject":"Error contract","message":"Hi"}

--- response: 201 in 59 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-82dc2e6e-2a2a-4925-b333-a17be5bdecbc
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
Location: /v1/conversations/cnv_36562c9a-7dd3-4d3f-8b12-e7c6c284d530
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_36562c9a-7dd3-4d3f-8b12-e7c6c284d530","subject":"Error contract","status":"open","region":"eu","participants":["qa-2b5437ff738f","qa-5c33086565c3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.547221744Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-a8eb8021-47f2-4d44-8383-e2a134b8cfc6

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d44e1442-0ba3-4f13-94aa-e2dd9ba93082
X-Correlation-Id: qa-a8eb8021-47f2-4d44-8383-e2a134b8cfc6
Content-Type: application/json

--- request body ---
{"handle":"qa-a0ead850cd9b","displayName":"QA a0ead850cd9b","password":"****","region":"eu"}

--- response: 503 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8eb8021-47f2-4d44-8383-e2a134b8cfc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-a8eb8021-47f2-4d44-8383-e2a134b8cfc6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-35373497-0510-4b6e-953e-ac2b7e1fde95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35373497-0510-4b6e-953e-ac2b7e1fde95
Content-Type: application/json

--- request body ---
{"handle":"qa-5c33086565c3","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-35373497-0510-4b6e-953e-ac2b7e1fde95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e7eb6ec-9df4-40c8-8f10-4d3d5690b6cc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2a663aab-e85b-4394-bb33-2ded3b8d4be3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a663aab-e85b-4394-bb33-2ded3b8d4be3
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2a663aab-e85b-4394-bb33-2ded3b8d4be3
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-a46dc1d5-6d90-458a-b134-fa219a2ae09b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a46dc1d5-6d90-458a-b134-fa219a2ae09b
Content-Type: application/json

--- request body ---
{"handle":"qa-5c33086565c3","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a46dc1d5-6d90-458a-b134-fa219a2ae09b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a46dc1d5-6d90-458a-b134-fa219a2ae09b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0cd869bb-788b-45dc-8903-29b66e0cdf8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cd869bb-788b-45dc-8903-29b66e0cdf8f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0cd869bb-788b-45dc-8903-29b66e0cdf8f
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-591d947f-6a9d-4beb-afb2-65979d0f1c65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-591d947f-6a9d-4beb-afb2-65979d0f1c65
Content-Type: application/json

--- request body ---
{"handle":"qa-2b5437ff738f","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-591d947f-6a9d-4beb-afb2-65979d0f1c65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-591d947f-6a9d-4beb-afb2-65979d0f1c65"}
```
