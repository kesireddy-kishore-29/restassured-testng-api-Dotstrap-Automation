# Transcript: A token stops working when it expires

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#expiredTokenIsRefused` |
| Features | FEAT-SEC-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 324 | `qa-740e0cc3-e435-4356-bb3f-a206017c1b03` |
| 2 | `POST /v1/auth/token` | 200 | 69 | `qa-4d4dabfb-5310-4416-805f-f015ae3b8fa5` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-767d1364-958b-4ccb-a210-a058498ec79a` |
| 4 | `GET /v1/accounts/me` | 200 | 6 | `qa-5b6ac55e-bb1b-4f96-8fb7-5c39a916f7fd` |
| 5 | `GET /v1/accounts/me` | 200 | 6 | `qa-92e52139-da03-4066-98a0-5d5dda54ddb3` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-995cc345-b3c1-4eea-be1a-be3056fd53df` |
| 7 | `GET /v1/accounts/me` | 401 | 4 | `qa-f70eaaa7-b56b-4156-9563-5d8441d22e10` |
| 8 | `POST /v1/auth/token` | 200 | 7 | `qa-eb831e24-c54d-45b9-9007-575783a42149` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0fcd7c15-a7ff-4edb-987f-e46352ab29b8` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-50fd514a-b739-4490-bb38-91b2453bcf51` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-740e0cc3-e435-4356-bb3f-a206017c1b03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-740e0cc3-e435-4356-bb3f-a206017c1b03
Content-Type: application/json

--- request body ---
{"handle":"qa-87d9c63b66b1","displayName":"QA 87d9c63b66b1","password":"****","region":"eu"}

--- response: 201 in 324 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-740e0cc3-e435-4356-bb3f-a206017c1b03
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
Location: /v1/accounts/qa-87d9c63b66b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6905e13b-dc92-43e3-8bd7-3347fc8be461","handle":"qa-87d9c63b66b1","displayName":"QA 87d9c63b66b1","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.202777299Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4d4dabfb-5310-4416-805f-f015ae3b8fa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d4dabfb-5310-4416-805f-f015ae3b8fa5
Content-Type: application/json

--- request body ---
{"handle":"qa-87d9c63b66b1","password":"****","ttlSeconds":1}

--- response: 200 in 69 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d4dabfb-5310-4416-805f-f015ae3b8fa5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_6905e13b-dc92-43e3-8bd7-3347fc8be461"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-767d1364-958b-4ccb-a210-a058498ec79a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-767d1364-958b-4ccb-a210-a058498ec79a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-767d1364-958b-4ccb-a210-a058498ec79a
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

{"id":"acc_6905e13b-dc92-43e3-8bd7-3347fc8be461","handle":"qa-87d9c63b66b1","displayName":"QA 87d9c63b66b1","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.202777299Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b6ac55e-bb1b-4f96-8fb7-5c39a916f7fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b6ac55e-bb1b-4f96-8fb7-5c39a916f7fd
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b6ac55e-bb1b-4f96-8fb7-5c39a916f7fd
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

{"id":"acc_6905e13b-dc92-43e3-8bd7-3347fc8be461","handle":"qa-87d9c63b66b1","displayName":"QA 87d9c63b66b1","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.202777299Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-92e52139-da03-4066-98a0-5d5dda54ddb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92e52139-da03-4066-98a0-5d5dda54ddb3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-92e52139-da03-4066-98a0-5d5dda54ddb3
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
Content-Length: 181

{"id":"acc_6905e13b-dc92-43e3-8bd7-3347fc8be461","handle":"qa-87d9c63b66b1","displayName":"QA 87d9c63b66b1","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.202777299Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-995cc345-b3c1-4eea-be1a-be3056fd53df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-995cc345-b3c1-4eea-be1a-be3056fd53df
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-995cc345-b3c1-4eea-be1a-be3056fd53df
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
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-995cc345-b3c1-4eea-be1a-be3056fd53df"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-f70eaaa7-b56b-4156-9563-5d8441d22e10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f70eaaa7-b56b-4156-9563-5d8441d22e10
Content-Type: application/json

--- response: 401 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f70eaaa7-b56b-4156-9563-5d8441d22e10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-f70eaaa7-b56b-4156-9563-5d8441d22e10"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-eb831e24-c54d-45b9-9007-575783a42149

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb831e24-c54d-45b9-9007-575783a42149
Content-Type: application/json

--- request body ---
{"handle":"qa-87d9c63b66b1","password":"****"}

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb831e24-c54d-45b9-9007-575783a42149
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6905e13b-dc92-43e3-8bd7-3347fc8be461"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0fcd7c15-a7ff-4edb-987f-e46352ab29b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fcd7c15-a7ff-4edb-987f-e46352ab29b8
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0fcd7c15-a7ff-4edb-987f-e46352ab29b8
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-50fd514a-b739-4490-bb38-91b2453bcf51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50fd514a-b739-4490-bb38-91b2453bcf51
Content-Type: application/json

--- request body ---
{"handle":"qa-87d9c63b66b1","password":"****"}

--- response: 401 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50fd514a-b739-4490-bb38-91b2453bcf51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-50fd514a-b739-4490-bb38-91b2453bcf51"}
```
