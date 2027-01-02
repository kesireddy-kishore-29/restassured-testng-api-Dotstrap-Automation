# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 375 | `qa-5189c753-1ddb-46cb-9c38-34a682f3b310` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-bfb07b34-42a5-4f77-876d-7ad3fb10ebff` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-ba9a48e2-707e-4927-b975-e0c57f17bb1b` |
| 4 | `POST /v1/conversations` | 201 | 52 | `qa-433ae54c-427f-4898-9579-ff08f5c7a64f` |
| 5 | `POST /v1/auth/token` | 422 | 57 | `qa-b8823f95-3045-4619-9ca6-79d4bdf8d59e` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-acc2d71c-6926-4fa0-a94b-2b19407c70a7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-cc678bf5-730a-4130-9618-6bec6b4295e6` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-dee736fc-cc63-444a-821d-197757c5df02` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-35b43f5f-1c72-4c6b-b611-bce24d4495b5` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-0e4b298d-a19d-4696-aa2a-cccf7300cf82` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5189c753-1ddb-46cb-9c38-34a682f3b310

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5189c753-1ddb-46cb-9c38-34a682f3b310
Content-Type: application/json

--- request body ---
{"handle":"qa-23bfd81ab1fa","displayName":"QA 23bfd81ab1fa","password":"****","region":"eu"}

--- response: 201 in 375 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-5189c753-1ddb-46cb-9c38-34a682f3b310
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-23bfd81ab1fa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96e89b34-ebeb-4f84-ae05-e67100809843","handle":"qa-23bfd81ab1fa","displayName":"QA 23bfd81ab1fa","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.063890531Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bfb07b34-42a5-4f77-876d-7ad3fb10ebff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfb07b34-42a5-4f77-876d-7ad3fb10ebff
Content-Type: application/json

--- request body ---
{"handle":"qa-7602a8fff9cf","displayName":"QA 7602a8fff9cf","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfb07b34-42a5-4f77-876d-7ad3fb10ebff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-7602a8fff9cf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e59a036f-9511-4c9b-bedb-b1b1a49edafa","handle":"qa-7602a8fff9cf","displayName":"QA 7602a8fff9cf","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.373723931Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ba9a48e2-707e-4927-b975-e0c57f17bb1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba9a48e2-707e-4927-b975-e0c57f17bb1b
Content-Type: application/json

--- request body ---
{"handle":"qa-23bfd81ab1fa","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba9a48e2-707e-4927-b975-e0c57f17bb1b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96e89b34-ebeb-4f84-ae05-e67100809843"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-433ae54c-427f-4898-9579-ff08f5c7a64f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-433ae54c-427f-4898-9579-ff08f5c7a64f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7602a8fff9cf","subject":"Error contract","message":"Hi"}

--- response: 201 in 52 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-433ae54c-427f-4898-9579-ff08f5c7a64f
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
Location: /v1/conversations/cnv_bba9eaeb-83ed-4a88-98c0-9d245ce40e70
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bba9eaeb-83ed-4a88-98c0-9d245ce40e70","subject":"Error contract","status":"open","region":"eu","participants":["qa-23bfd81ab1fa","qa-7602a8fff9cf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.527877058Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b8823f95-3045-4619-9ca6-79d4bdf8d59e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8823f95-3045-4619-9ca6-79d4bdf8d59e
Content-Type: application/json

--- request body ---
{"handle":"qa-23bfd81ab1fa","password":"****","ttlSeconds":0}

--- response: 422 in 57 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8823f95-3045-4619-9ca6-79d4bdf8d59e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-b8823f95-3045-4619-9ca6-79d4bdf8d59e","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-acc2d71c-6926-4fa0-a94b-2b19407c70a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acc2d71c-6926-4fa0-a94b-2b19407c70a7
Content-Type: application/json

--- request body ---
{"handle":"qa-7602a8fff9cf","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-acc2d71c-6926-4fa0-a94b-2b19407c70a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e59a036f-9511-4c9b-bedb-b1b1a49edafa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cc678bf5-730a-4130-9618-6bec6b4295e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc678bf5-730a-4130-9618-6bec6b4295e6
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cc678bf5-730a-4130-9618-6bec6b4295e6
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
correlation: qa-dee736fc-cc63-444a-821d-197757c5df02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dee736fc-cc63-444a-821d-197757c5df02
Content-Type: application/json

--- request body ---
{"handle":"qa-7602a8fff9cf","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dee736fc-cc63-444a-821d-197757c5df02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dee736fc-cc63-444a-821d-197757c5df02"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35b43f5f-1c72-4c6b-b611-bce24d4495b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35b43f5f-1c72-4c6b-b611-bce24d4495b5
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35b43f5f-1c72-4c6b-b611-bce24d4495b5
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
correlation: qa-0e4b298d-a19d-4696-aa2a-cccf7300cf82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e4b298d-a19d-4696-aa2a-cccf7300cf82
Content-Type: application/json

--- request body ---
{"handle":"qa-23bfd81ab1fa","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e4b298d-a19d-4696-aa2a-cccf7300cf82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e4b298d-a19d-4696-aa2a-cccf7300cf82"}
```
