# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-e1c56c05-fac5-463e-ad51-5aee8e2a91e9` |
| 2 | `POST /v1/accounts` | 409 | 23 | `qa-1d6d81a2-d294-40b5-b72f-19a3f4c69761` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-25cf0eb3-f1e8-4f88-8ba7-aa449d7f987e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-e43fc697-1697-43a4-ba01-a4961d993075` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-c9e6a939-e8af-4ed8-a7a9-0c6fdd854891` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e1c56c05-fac5-463e-ad51-5aee8e2a91e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1c56c05-fac5-463e-ad51-5aee8e2a91e9
Content-Type: application/json

--- request body ---
{"handle":"qa-36c67f3859c0","displayName":"QA 36c67f3859c0","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1c56c05-fac5-463e-ad51-5aee8e2a91e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Location: /v1/accounts/qa-36c67f3859c0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7922955b-4006-4bab-bfcc-8db52b5972dc","handle":"qa-36c67f3859c0","displayName":"QA 36c67f3859c0","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.689598931Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1d6d81a2-d294-40b5-b72f-19a3f4c69761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d6d81a2-d294-40b5-b72f-19a3f4c69761
Content-Type: application/json

--- request body ---
{"handle":"qa-36c67f3859c0","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d6d81a2-d294-40b5-b72f-19a3f4c69761
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-36c67f3859c0' is in use.","instance":"/v1/accounts","correlationId":"qa-1d6d81a2-d294-40b5-b72f-19a3f4c69761"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-25cf0eb3-f1e8-4f88-8ba7-aa449d7f987e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25cf0eb3-f1e8-4f88-8ba7-aa449d7f987e
Content-Type: application/json

--- request body ---
{"handle":"qa-36c67f3859c0","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-25cf0eb3-f1e8-4f88-8ba7-aa449d7f987e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7922955b-4006-4bab-bfcc-8db52b5972dc"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e43fc697-1697-43a4-ba01-a4961d993075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e43fc697-1697-43a4-ba01-a4961d993075
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e43fc697-1697-43a4-ba01-a4961d993075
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c9e6a939-e8af-4ed8-a7a9-0c6fdd854891

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9e6a939-e8af-4ed8-a7a9-0c6fdd854891
Content-Type: application/json

--- request body ---
{"handle":"qa-36c67f3859c0","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9e6a939-e8af-4ed8-a7a9-0c6fdd854891
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c9e6a939-e8af-4ed8-a7a9-0c6fdd854891"}
```
