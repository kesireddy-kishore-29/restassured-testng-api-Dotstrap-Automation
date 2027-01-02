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
| 1 | `POST /v1/accounts` | 201 | 423 | `qa-73abdb93-fecb-495f-b050-2e6bc089be06` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-41255922-f9a1-4306-a432-5bcc257750a1` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-4fb4aa3a-5b89-4493-8e67-40f64a785b09` |
| 4 | `POST /v1/auth/token` | 200 | 42 | `qa-19013b83-cfb5-4d38-b7bc-5b2b257e1fa8` |
| 5 | `GET /v1/accounts/me` | 200 | 27 | `qa-68af69ed-29b1-45a5-8450-0958b3652adf` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 32 | `qa-860aa9d0-a2df-4901-86dc-e473d6cb8b98` |
| 7 | `POST /v1/auth/token` | 200 | 19 | `qa-778a2009-87bf-4c0e-afd9-0ce39fe34464` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e952c177-2a3e-43f9-a260-963eb3648e58` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-968c99dd-5090-49d9-8586-afd9266f3174` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-8a223737-4dc2-4519-8a4c-9dcd6e8a864a` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-fbb6d1a5-9b53-429c-8496-679880422aa9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-73abdb93-fecb-495f-b050-2e6bc089be06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73abdb93-fecb-495f-b050-2e6bc089be06
Content-Type: application/json

--- request body ---
{"handle":"qa-bb333f195f10","displayName":"QA bb333f195f10","password":"****","region":"eu"}

--- response: 201 in 423 ms ---
Date: Wed, 30 Dec 2026 09:31:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-73abdb93-fecb-495f-b050-2e6bc089be06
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
Location: /v1/accounts/qa-bb333f195f10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_13401c23-8191-4e82-b058-d5b21d38eaba","handle":"qa-bb333f195f10","displayName":"QA bb333f195f10","region":"eu","role":"user","createdAt":"2026-12-30T09:31:26.836251874Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-41255922-f9a1-4306-a432-5bcc257750a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41255922-f9a1-4306-a432-5bcc257750a1
Content-Type: application/json

--- request body ---
{"handle":"qa-a5139c9d6efa","displayName":"QA a5139c9d6efa","password":"****","region":"us"}

--- response: 201 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-41255922-f9a1-4306-a432-5bcc257750a1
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
Location: /v1/accounts/qa-a5139c9d6efa
X-Served-Region: us
Content-Length: 181

{"id":"acc_292a08f4-5b77-422d-b2e9-0f2e7d386df5","handle":"qa-a5139c9d6efa","displayName":"QA a5139c9d6efa","region":"us","role":"user","createdAt":"2026-12-30T09:31:27.273239178Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4fb4aa3a-5b89-4493-8e67-40f64a785b09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fb4aa3a-5b89-4493-8e67-40f64a785b09
Content-Type: application/json

--- request body ---
{"handle":"qa-bb333f195f10","password":"****"}

--- response: 200 in 50 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fb4aa3a-5b89-4493-8e67-40f64a785b09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13401c23-8191-4e82-b058-d5b21d38eaba"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-19013b83-cfb5-4d38-b7bc-5b2b257e1fa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19013b83-cfb5-4d38-b7bc-5b2b257e1fa8
Content-Type: application/json

--- request body ---
{"handle":"qa-bb333f195f10","password":"****"}

--- response: 200 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-19013b83-cfb5-4d38-b7bc-5b2b257e1fa8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13401c23-8191-4e82-b058-d5b21d38eaba"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-68af69ed-29b1-45a5-8450-0958b3652adf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68af69ed-29b1-45a5-8450-0958b3652adf
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-68af69ed-29b1-45a5-8450-0958b3652adf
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

{"id":"acc_13401c23-8191-4e82-b058-d5b21d38eaba","handle":"qa-bb333f195f10","displayName":"QA bb333f195f10","region":"eu","role":"user","createdAt":"2026-12-30T09:31:26.836251874Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-a5139c9d6efa
correlation: qa-860aa9d0-a2df-4901-86dc-e473d6cb8b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-860aa9d0-a2df-4901-86dc-e473d6cb8b98
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-860aa9d0-a2df-4901-86dc-e473d6cb8b98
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

{"handle":"qa-a5139c9d6efa","displayName":"QA a5139c9d6efa","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-778a2009-87bf-4c0e-afd9-0ce39fe34464

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-778a2009-87bf-4c0e-afd9-0ce39fe34464
Content-Type: application/json

--- request body ---
{"handle":"qa-a5139c9d6efa","password":"****"}

--- response: 200 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-778a2009-87bf-4c0e-afd9-0ce39fe34464
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_292a08f4-5b77-422d-b2e9-0f2e7d386df5"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e952c177-2a3e-43f9-a260-963eb3648e58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e952c177-2a3e-43f9-a260-963eb3648e58
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e952c177-2a3e-43f9-a260-963eb3648e58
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
correlation: qa-968c99dd-5090-49d9-8586-afd9266f3174

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-968c99dd-5090-49d9-8586-afd9266f3174
Content-Type: application/json

--- request body ---
{"handle":"qa-a5139c9d6efa","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-968c99dd-5090-49d9-8586-afd9266f3174
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-968c99dd-5090-49d9-8586-afd9266f3174"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8a223737-4dc2-4519-8a4c-9dcd6e8a864a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a223737-4dc2-4519-8a4c-9dcd6e8a864a
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8a223737-4dc2-4519-8a4c-9dcd6e8a864a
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
correlation: qa-fbb6d1a5-9b53-429c-8496-679880422aa9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbb6d1a5-9b53-429c-8496-679880422aa9
Content-Type: application/json

--- request body ---
{"handle":"qa-bb333f195f10","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbb6d1a5-9b53-429c-8496-679880422aa9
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbb6d1a5-9b53-429c-8496-679880422aa9"}
```
