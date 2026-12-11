# Transcript: Anyone signed in sees a public profile with no private fields

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#publicProfileExposesNoPrivateFields` |
| Features | FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-4e24f2d5-04db-4163-9d7a-cbc46b7460a6` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-211afcc8-3c90-40bc-9d6c-7f00b52f914e` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-c0cf033f-11bb-4f85-b72c-3915218ed16a` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 13 | `qa-1dc09c41-7916-414b-989b-17481c47dd32` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-b663cba7-da65-4463-9e98-fbb0bc33471f` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-69d0c8cf-a8b9-4cc5-bfc9-02a90d7f2ab5` |
| 7 | `POST /v1/auth/token` | 200 | 13 | `qa-e7d09f5b-eb12-4fb1-af46-e7b5145abb03` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-9b16a81f-7599-433d-9f75-dd7d6e934fdd` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-621cfbe9-935d-4d4b-bb04-ab70545f2910` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c148706e-d9cf-4b80-b61c-54cc065a3f85` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-c6b4d319-2827-4d3f-94e1-5203aa6eb5f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4e24f2d5-04db-4163-9d7a-cbc46b7460a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e24f2d5-04db-4163-9d7a-cbc46b7460a6
Content-Type: application/json

--- request body ---
{"handle":"qa-a8ac346b90a3","displayName":"QA a8ac346b90a3","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e24f2d5-04db-4163-9d7a-cbc46b7460a6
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
Location: /v1/accounts/qa-a8ac346b90a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6a9771f-b0ec-415b-90d5-e6257950fc8b","handle":"qa-a8ac346b90a3","displayName":"QA a8ac346b90a3","region":"eu","role":"user","createdAt":"2026-12-06T10:32:55.588164035Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-211afcc8-3c90-40bc-9d6c-7f00b52f914e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-211afcc8-3c90-40bc-9d6c-7f00b52f914e
Content-Type: application/json

--- request body ---
{"handle":"qa-6e16308d946a","displayName":"QA 6e16308d946a","password":"****","region":"us"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-211afcc8-3c90-40bc-9d6c-7f00b52f914e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-6e16308d946a
X-Served-Region: us
Content-Length: 181

{"id":"acc_a9b1656e-cfe5-4cd4-8b0a-eb77f08b81bd","handle":"qa-6e16308d946a","displayName":"QA 6e16308d946a","region":"us","role":"user","createdAt":"2026-12-06T10:32:55.629368253Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c0cf033f-11bb-4f85-b72c-3915218ed16a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0cf033f-11bb-4f85-b72c-3915218ed16a
Content-Type: application/json

--- request body ---
{"handle":"qa-a8ac346b90a3","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0cf033f-11bb-4f85-b72c-3915218ed16a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6a9771f-b0ec-415b-90d5-e6257950fc8b"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-6e16308d946a
correlation: qa-1dc09c41-7916-414b-989b-17481c47dd32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dc09c41-7916-414b-989b-17481c47dd32
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dc09c41-7916-414b-989b-17481c47dd32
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
Content-Length: 74

{"handle":"qa-6e16308d946a","displayName":"QA 6e16308d946a","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-6e16308d946a
correlation: qa-b663cba7-da65-4463-9e98-fbb0bc33471f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b663cba7-da65-4463-9e98-fbb0bc33471f
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-b663cba7-da65-4463-9e98-fbb0bc33471f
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
Content-Length: 74

{"handle":"qa-6e16308d946a","displayName":"QA 6e16308d946a","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-6e16308d946a
correlation: qa-69d0c8cf-a8b9-4cc5-bfc9-02a90d7f2ab5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69d0c8cf-a8b9-4cc5-bfc9-02a90d7f2ab5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-69d0c8cf-a8b9-4cc5-bfc9-02a90d7f2ab5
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
Content-Length: 74

{"handle":"qa-6e16308d946a","displayName":"QA 6e16308d946a","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-e7d09f5b-eb12-4fb1-af46-e7b5145abb03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7d09f5b-eb12-4fb1-af46-e7b5145abb03
Content-Type: application/json

--- request body ---
{"handle":"qa-6e16308d946a","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7d09f5b-eb12-4fb1-af46-e7b5145abb03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9b1656e-cfe5-4cd4-8b0a-eb77f08b81bd"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b16a81f-7599-433d-9f75-dd7d6e934fdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b16a81f-7599-433d-9f75-dd7d6e934fdd
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b16a81f-7599-433d-9f75-dd7d6e934fdd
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-621cfbe9-935d-4d4b-bb04-ab70545f2910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-621cfbe9-935d-4d4b-bb04-ab70545f2910
Content-Type: application/json

--- request body ---
{"handle":"qa-6e16308d946a","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-621cfbe9-935d-4d4b-bb04-ab70545f2910
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-621cfbe9-935d-4d4b-bb04-ab70545f2910"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c148706e-d9cf-4b80-b61c-54cc065a3f85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c148706e-d9cf-4b80-b61c-54cc065a3f85
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c148706e-d9cf-4b80-b61c-54cc065a3f85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-c6b4d319-2827-4d3f-94e1-5203aa6eb5f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6b4d319-2827-4d3f-94e1-5203aa6eb5f6
Content-Type: application/json

--- request body ---
{"handle":"qa-a8ac346b90a3","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6b4d319-2827-4d3f-94e1-5203aa6eb5f6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c6b4d319-2827-4d3f-94e1-5203aa6eb5f6"}
```
