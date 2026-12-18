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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-e78f94ef-6887-4e4c-a1df-62c1b65d4f76` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-00003d15-8ffa-4ccf-ac4c-9690d4114487` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-3f2b8d78-0da2-48d4-922c-0bd55bdf65ba` |
| 4 | `POST /v1/auth/token` | 200 | 23 | `qa-26bbed15-9913-466c-8735-173ffe049ad5` |
| 5 | `GET /v1/accounts/me` | 200 | 8 | `qa-e124bf70-dd89-4e82-a9ca-5fd9472ba3b7` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 18 | `qa-4abc8521-6457-4ba9-b7d9-05fef258dbcd` |
| 7 | `POST /v1/auth/token` | 200 | 26 | `qa-c79b9d8f-47a5-44bb-812b-4696bb0bda77` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8d389ded-bd02-4876-848b-920adaf8ff25` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-a5b89da8-b4a1-4a4d-ba01-3c1d2fff224c` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-397b9647-8056-4ebe-a85b-948c6155c4d2` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-54bb00e4-8e41-40a1-8425-682105f784cd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e78f94ef-6887-4e4c-a1df-62c1b65d4f76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e78f94ef-6887-4e4c-a1df-62c1b65d4f76
Content-Type: application/json

--- request body ---
{"handle":"qa-4092e0ee4679","displayName":"QA 4092e0ee4679","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-e78f94ef-6887-4e4c-a1df-62c1b65d4f76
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
Location: /v1/accounts/qa-4092e0ee4679
X-Served-Region: eu
Content-Length: 181

{"id":"acc_314de0eb-7a29-45c4-ac02-dddf1a228d16","handle":"qa-4092e0ee4679","displayName":"QA 4092e0ee4679","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.510643767Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-00003d15-8ffa-4ccf-ac4c-9690d4114487

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00003d15-8ffa-4ccf-ac4c-9690d4114487
Content-Type: application/json

--- request body ---
{"handle":"qa-fbd2f81504b2","displayName":"QA fbd2f81504b2","password":"****","region":"us"}

--- response: 201 in 25 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-00003d15-8ffa-4ccf-ac4c-9690d4114487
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
Location: /v1/accounts/qa-fbd2f81504b2
X-Served-Region: us
Content-Length: 181

{"id":"acc_27ec738f-05cf-47a8-9a21-3c7ff55e0837","handle":"qa-fbd2f81504b2","displayName":"QA fbd2f81504b2","region":"us","role":"user","createdAt":"2026-12-16T13:34:43.556135133Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3f2b8d78-0da2-48d4-922c-0bd55bdf65ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f2b8d78-0da2-48d4-922c-0bd55bdf65ba
Content-Type: application/json

--- request body ---
{"handle":"qa-4092e0ee4679","password":"****"}

--- response: 200 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f2b8d78-0da2-48d4-922c-0bd55bdf65ba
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_314de0eb-7a29-45c4-ac02-dddf1a228d16"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-26bbed15-9913-466c-8735-173ffe049ad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26bbed15-9913-466c-8735-173ffe049ad5
Content-Type: application/json

--- request body ---
{"handle":"qa-4092e0ee4679","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-26bbed15-9913-466c-8735-173ffe049ad5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_314de0eb-7a29-45c4-ac02-dddf1a228d16"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-e124bf70-dd89-4e82-a9ca-5fd9472ba3b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e124bf70-dd89-4e82-a9ca-5fd9472ba3b7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-e124bf70-dd89-4e82-a9ca-5fd9472ba3b7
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

{"id":"acc_314de0eb-7a29-45c4-ac02-dddf1a228d16","handle":"qa-4092e0ee4679","displayName":"QA 4092e0ee4679","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.510643767Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-fbd2f81504b2
correlation: qa-4abc8521-6457-4ba9-b7d9-05fef258dbcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4abc8521-6457-4ba9-b7d9-05fef258dbcd
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4abc8521-6457-4ba9-b7d9-05fef258dbcd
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

{"handle":"qa-fbd2f81504b2","displayName":"QA fbd2f81504b2","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-c79b9d8f-47a5-44bb-812b-4696bb0bda77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c79b9d8f-47a5-44bb-812b-4696bb0bda77
Content-Type: application/json

--- request body ---
{"handle":"qa-fbd2f81504b2","password":"****"}

--- response: 200 in 26 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c79b9d8f-47a5-44bb-812b-4696bb0bda77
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27ec738f-05cf-47a8-9a21-3c7ff55e0837"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d389ded-bd02-4876-848b-920adaf8ff25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d389ded-bd02-4876-848b-920adaf8ff25
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d389ded-bd02-4876-848b-920adaf8ff25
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
correlation: qa-a5b89da8-b4a1-4a4d-ba01-3c1d2fff224c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5b89da8-b4a1-4a4d-ba01-3c1d2fff224c
Content-Type: application/json

--- request body ---
{"handle":"qa-fbd2f81504b2","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5b89da8-b4a1-4a4d-ba01-3c1d2fff224c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a5b89da8-b4a1-4a4d-ba01-3c1d2fff224c"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-397b9647-8056-4ebe-a85b-948c6155c4d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-397b9647-8056-4ebe-a85b-948c6155c4d2
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-397b9647-8056-4ebe-a85b-948c6155c4d2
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
correlation: qa-54bb00e4-8e41-40a1-8425-682105f784cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54bb00e4-8e41-40a1-8425-682105f784cd
Content-Type: application/json

--- request body ---
{"handle":"qa-4092e0ee4679","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54bb00e4-8e41-40a1-8425-682105f784cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-54bb00e4-8e41-40a1-8425-682105f784cd"}
```
