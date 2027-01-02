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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-d188ec42-094a-41c9-a423-145a1532430f` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-0b5ea571-9cd2-4d31-a4fa-418ffa706909` |
| 3 | `POST /v1/auth/token` | 200 | 8 | `qa-09a42b01-678f-4862-9d69-682eee094b2d` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-c863e53b-f9e7-45bc-ab29-055baf12230f` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 15 | `qa-4553f832-d40c-414f-8daa-a97e9b0de077` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-77dc7f23-de89-45ff-8ebf-984089316a4e` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-747c298f-2a69-4dd9-a636-a44404a4e0cd` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-af4a7fc1-130f-4a13-a17d-38639b36479d` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-3b431c76-b9e1-400a-bc31-73cb24754620` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b8c432ad-c4ed-4cbe-a06d-ba224eee12f9` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-89a057f5-44da-42f2-98ca-d802f6f87dc6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d188ec42-094a-41c9-a423-145a1532430f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d188ec42-094a-41c9-a423-145a1532430f
Content-Type: application/json

--- request body ---
{"handle":"qa-f26f491bab23","displayName":"QA f26f491bab23","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d188ec42-094a-41c9-a423-145a1532430f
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
Location: /v1/accounts/qa-f26f491bab23
X-Served-Region: eu
Content-Length: 181

{"id":"acc_529dc1d3-f828-4f49-bd68-a9d99893dc3a","handle":"qa-f26f491bab23","displayName":"QA f26f491bab23","region":"eu","role":"user","createdAt":"2026-12-24T08:59:10.036377305Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0b5ea571-9cd2-4d31-a4fa-418ffa706909

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b5ea571-9cd2-4d31-a4fa-418ffa706909
Content-Type: application/json

--- request body ---
{"handle":"qa-ee16be187506","displayName":"QA ee16be187506","password":"****","region":"us"}

--- response: 201 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b5ea571-9cd2-4d31-a4fa-418ffa706909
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
Location: /v1/accounts/qa-ee16be187506
X-Served-Region: us
Content-Length: 181

{"id":"acc_3b644c84-658e-473d-aa81-79b5bb22ce71","handle":"qa-ee16be187506","displayName":"QA ee16be187506","region":"us","role":"user","createdAt":"2026-12-24T08:59:10.053281213Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-09a42b01-678f-4862-9d69-682eee094b2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09a42b01-678f-4862-9d69-682eee094b2d
Content-Type: application/json

--- request body ---
{"handle":"qa-f26f491bab23","password":"****"}

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-09a42b01-678f-4862-9d69-682eee094b2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_529dc1d3-f828-4f49-bd68-a9d99893dc3a"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-ee16be187506
correlation: qa-c863e53b-f9e7-45bc-ab29-055baf12230f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c863e53b-f9e7-45bc-ab29-055baf12230f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c863e53b-f9e7-45bc-ab29-055baf12230f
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

{"handle":"qa-ee16be187506","displayName":"QA ee16be187506","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-ee16be187506
correlation: qa-4553f832-d40c-414f-8daa-a97e9b0de077

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4553f832-d40c-414f-8daa-a97e9b0de077
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-4553f832-d40c-414f-8daa-a97e9b0de077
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

{"handle":"qa-ee16be187506","displayName":"QA ee16be187506","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-ee16be187506
correlation: qa-77dc7f23-de89-45ff-8ebf-984089316a4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77dc7f23-de89-45ff-8ebf-984089316a4e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-77dc7f23-de89-45ff-8ebf-984089316a4e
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

{"handle":"qa-ee16be187506","displayName":"QA ee16be187506","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-747c298f-2a69-4dd9-a636-a44404a4e0cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-747c298f-2a69-4dd9-a636-a44404a4e0cd
Content-Type: application/json

--- request body ---
{"handle":"qa-ee16be187506","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-747c298f-2a69-4dd9-a636-a44404a4e0cd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b644c84-658e-473d-aa81-79b5bb22ce71"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af4a7fc1-130f-4a13-a17d-38639b36479d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af4a7fc1-130f-4a13-a17d-38639b36479d
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af4a7fc1-130f-4a13-a17d-38639b36479d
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
correlation: qa-3b431c76-b9e1-400a-bc31-73cb24754620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b431c76-b9e1-400a-bc31-73cb24754620
Content-Type: application/json

--- request body ---
{"handle":"qa-ee16be187506","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b431c76-b9e1-400a-bc31-73cb24754620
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b431c76-b9e1-400a-bc31-73cb24754620"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8c432ad-c4ed-4cbe-a06d-ba224eee12f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8c432ad-c4ed-4cbe-a06d-ba224eee12f9
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8c432ad-c4ed-4cbe-a06d-ba224eee12f9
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
correlation: qa-89a057f5-44da-42f2-98ca-d802f6f87dc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89a057f5-44da-42f2-98ca-d802f6f87dc6
Content-Type: application/json

--- request body ---
{"handle":"qa-f26f491bab23","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89a057f5-44da-42f2-98ca-d802f6f87dc6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89a057f5-44da-42f2-98ca-d802f6f87dc6"}
```
