# Transcript: Requests are served by the home region, whichever edge they arrive at [US, in]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[2]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 483 | `qa-13438c6b-2ab8-4567-bbcc-8150fa49f7a0` |
| 2 | `POST /v1/auth/token` | 200 | 120 | `qa-4960bc82-bf65-4c2c-9e10-eb14b430ebab` |
| 3 | `GET /v1/accounts/me` | 200 | 86 | `qa-5ba04633-955a-46d5-9ed5-75dee259daff` |
| 4 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-d8ff0b48-2b6b-4b8e-bc8a-86e8613faf29` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-a914d4df-8243-426c-b310-b99d4aa0f7da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-13438c6b-2ab8-4567-bbcc-8150fa49f7a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13438c6b-2ab8-4567-bbcc-8150fa49f7a0
Content-Type: application/json

--- request body ---
{"handle":"qa-95c168b51aba","displayName":"QA 95c168b51aba","password":"****","region":"us"}

--- response: 201 in 483 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-13438c6b-2ab8-4567-bbcc-8150fa49f7a0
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
Location: /v1/accounts/qa-95c168b51aba
X-Served-Region: us
Content-Length: 181

{"id":"acc_299528eb-402e-4425-bde9-fa490f719e60","handle":"qa-95c168b51aba","displayName":"QA 95c168b51aba","region":"us","role":"user","createdAt":"2026-12-26T08:47:52.893055324Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4960bc82-bf65-4c2c-9e10-eb14b430ebab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4960bc82-bf65-4c2c-9e10-eb14b430ebab
Content-Type: application/json

--- request body ---
{"handle":"qa-95c168b51aba","password":"****"}

--- response: 200 in 120 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4960bc82-bf65-4c2c-9e10-eb14b430ebab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_299528eb-402e-4425-bde9-fa490f719e60"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ba04633-955a-46d5-9ed5-75dee259daff

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-5ba04633-955a-46d5-9ed5-75dee259daff
Content-Type: application/json

--- response: 200 in 86 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ba04633-955a-46d5-9ed5-75dee259daff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: in
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 181

{"id":"acc_299528eb-402e-4425-bde9-fa490f719e60","handle":"qa-95c168b51aba","displayName":"QA 95c168b51aba","region":"us","role":"user","createdAt":"2026-12-26T08:47:52.893055324Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d8ff0b48-2b6b-4b8e-bc8a-86e8613faf29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8ff0b48-2b6b-4b8e-bc8a-86e8613faf29
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d8ff0b48-2b6b-4b8e-bc8a-86e8613faf29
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
X-Served-Region: us
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a914d4df-8243-426c-b310-b99d4aa0f7da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a914d4df-8243-426c-b310-b99d4aa0f7da
Content-Type: application/json

--- request body ---
{"handle":"qa-95c168b51aba","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a914d4df-8243-426c-b310-b99d4aa0f7da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a914d4df-8243-426c-b310-b99d4aa0f7da"}
```
