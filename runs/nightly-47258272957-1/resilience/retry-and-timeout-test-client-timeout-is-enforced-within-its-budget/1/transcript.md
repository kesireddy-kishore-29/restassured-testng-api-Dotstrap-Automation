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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-ff867e17-8637-41ab-99eb-bc9b5c9843c9` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-35fa5e44-d02a-46dd-b04d-7631734d2981` |
| 3 | `GET /v1/accounts/me` | error | 821 | `qa-baf53eb9-8cf0-4db3-92f9-eaa1bd6d72b9` |
| 4 | `GET /v1/accounts/me` | error | 804 | `qa-11585025-71ba-4436-a529-2cc003e86be7` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-f420cf3f-2ce0-4300-b37e-6e6fb702f953` |
| 6 | `POST /v1/auth/token` | 401 | 3 | `qa-eb6739b2-777f-417f-84d1-f190a26b8962` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ff867e17-8637-41ab-99eb-bc9b5c9843c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff867e17-8637-41ab-99eb-bc9b5c9843c9
Content-Type: application/json

--- request body ---
{"handle":"qa-37812ef1ac48","displayName":"QA 37812ef1ac48","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff867e17-8637-41ab-99eb-bc9b5c9843c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-37812ef1ac48
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c117b301-c001-4f51-a8a3-261e6a9af756","handle":"qa-37812ef1ac48","displayName":"QA 37812ef1ac48","region":"eu","role":"user","createdAt":"2026-12-04T03:19:50.624317315Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-35fa5e44-d02a-46dd-b04d-7631734d2981

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35fa5e44-d02a-46dd-b04d-7631734d2981
Content-Type: application/json

--- request body ---
{"handle":"qa-37812ef1ac48","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-35fa5e44-d02a-46dd-b04d-7631734d2981
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c117b301-c001-4f51-a8a3-261e6a9af756"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-baf53eb9-8cf0-4db3-92f9-eaa1bd6d72b9

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 80ced62b-9d96-4a8c-bd30-134decb99105
X-Correlation-Id: qa-baf53eb9-8cf0-4db3-92f9-eaa1bd6d72b9
Content-Type: application/json

--- response: none in 821 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-11585025-71ba-4436-a529-2cc003e86be7

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 80ced62b-9d96-4a8c-bd30-134decb99105
X-Correlation-Id: qa-11585025-71ba-4436-a529-2cc003e86be7
Content-Type: application/json

--- response: none in 804 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f420cf3f-2ce0-4300-b37e-6e6fb702f953

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f420cf3f-2ce0-4300-b37e-6e6fb702f953
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f420cf3f-2ce0-4300-b37e-6e6fb702f953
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
correlation: qa-eb6739b2-777f-417f-84d1-f190a26b8962

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb6739b2-777f-417f-84d1-f190a26b8962
Content-Type: application/json

--- request body ---
{"handle":"qa-37812ef1ac48","password":"****"}

--- response: 401 in 3 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb6739b2-777f-417f-84d1-f190a26b8962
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb6739b2-777f-417f-84d1-f190a26b8962"}
```
