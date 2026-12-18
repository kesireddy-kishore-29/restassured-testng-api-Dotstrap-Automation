# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-73aa95c0-33b7-483e-b5a6-21623bbd5412` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-671165af-7a7e-4de0-9dcb-4c61a6ccdc22` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-a881de13-e744-43ff-946c-073748d7ae9f` |
| 4 | `POST /v1/auth/token` | 200 | 23 | `qa-b41469d4-ece0-4148-a850-1b8b44ec7706` |
| 5 | `GET /v1/accounts/me` | 200 | 8 | `qa-421364ca-561d-48cd-a15d-5288148142df` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-23c9d8fb-9896-4211-9e7b-d874d49b7273` |
| 7 | `POST /v1/auth/token` | 200 | 11 | `qa-e1389a8a-d737-43f8-b02a-381992b844f7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-f27741ea-c7ba-436a-ab2c-3116ec08730c` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-eca61c99-21b7-4396-adb2-28dc633c46b7` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-5017842a-cf2e-48e9-bc71-6e2d7bcb3816` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-9205c5a6-909b-40ab-a122-5f9c8bf41cb4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-73aa95c0-33b7-483e-b5a6-21623bbd5412

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73aa95c0-33b7-483e-b5a6-21623bbd5412
Content-Type: application/json

--- request body ---
{"handle":"qa-004ccc0777fd","displayName":"QA 004ccc0777fd","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-73aa95c0-33b7-483e-b5a6-21623bbd5412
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
Location: /v1/accounts/qa-004ccc0777fd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a944c904-fbf5-43cf-aba4-10a57b8d2557","handle":"qa-004ccc0777fd","displayName":"QA 004ccc0777fd","region":"eu","role":"user","createdAt":"2026-12-17T08:35:41.155608091Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-671165af-7a7e-4de0-9dcb-4c61a6ccdc22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-671165af-7a7e-4de0-9dcb-4c61a6ccdc22
Content-Type: application/json

--- request body ---
{"handle":"qa-c7969f79569a","displayName":"QA c7969f79569a","password":"****","region":"us"}

--- response: 201 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-671165af-7a7e-4de0-9dcb-4c61a6ccdc22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-c7969f79569a
X-Served-Region: us
Content-Length: 181

{"id":"acc_0801fd36-7c59-4d08-bdf5-1c6bdeb69614","handle":"qa-c7969f79569a","displayName":"QA c7969f79569a","region":"us","role":"user","createdAt":"2026-12-17T08:35:41.195091760Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a881de13-e744-43ff-946c-073748d7ae9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a881de13-e744-43ff-946c-073748d7ae9f
Content-Type: application/json

--- request body ---
{"handle":"qa-004ccc0777fd","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a881de13-e744-43ff-946c-073748d7ae9f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a944c904-fbf5-43cf-aba4-10a57b8d2557"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b41469d4-ece0-4148-a850-1b8b44ec7706

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b41469d4-ece0-4148-a850-1b8b44ec7706
Content-Type: application/json

--- request body ---
{"handle":"qa-004ccc0777fd","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b41469d4-ece0-4148-a850-1b8b44ec7706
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a944c904-fbf5-43cf-aba4-10a57b8d2557"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-421364ca-561d-48cd-a15d-5288148142df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-421364ca-561d-48cd-a15d-5288148142df
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-421364ca-561d-48cd-a15d-5288148142df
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

{"id":"acc_a944c904-fbf5-43cf-aba4-10a57b8d2557","handle":"qa-004ccc0777fd","displayName":"QA 004ccc0777fd","region":"eu","role":"user","createdAt":"2026-12-17T08:35:41.155608091Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-c7969f79569a
correlation: qa-23c9d8fb-9896-4211-9e7b-d874d49b7273

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23c9d8fb-9896-4211-9e7b-d874d49b7273
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-23c9d8fb-9896-4211-9e7b-d874d49b7273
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

{"handle":"qa-c7969f79569a","displayName":"QA c7969f79569a","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-e1389a8a-d737-43f8-b02a-381992b844f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1389a8a-d737-43f8-b02a-381992b844f7
Content-Type: application/json

--- request body ---
{"handle":"qa-c7969f79569a","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1389a8a-d737-43f8-b02a-381992b844f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0801fd36-7c59-4d08-bdf5-1c6bdeb69614"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f27741ea-c7ba-436a-ab2c-3116ec08730c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f27741ea-c7ba-436a-ab2c-3116ec08730c
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f27741ea-c7ba-436a-ab2c-3116ec08730c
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
correlation: qa-eca61c99-21b7-4396-adb2-28dc633c46b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eca61c99-21b7-4396-adb2-28dc633c46b7
Content-Type: application/json

--- request body ---
{"handle":"qa-c7969f79569a","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eca61c99-21b7-4396-adb2-28dc633c46b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eca61c99-21b7-4396-adb2-28dc633c46b7"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5017842a-cf2e-48e9-bc71-6e2d7bcb3816

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5017842a-cf2e-48e9-bc71-6e2d7bcb3816
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5017842a-cf2e-48e9-bc71-6e2d7bcb3816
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-9205c5a6-909b-40ab-a122-5f9c8bf41cb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9205c5a6-909b-40ab-a122-5f9c8bf41cb4
Content-Type: application/json

--- request body ---
{"handle":"qa-004ccc0777fd","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9205c5a6-909b-40ab-a122-5f9c8bf41cb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9205c5a6-909b-40ab-a122-5f9c8bf41cb4"}
```
