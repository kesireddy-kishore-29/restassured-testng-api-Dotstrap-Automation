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
| 1 | `POST /v1/accounts` | 201 | 397 | `qa-fce25069-2030-4499-9d57-e52e4e0da4de` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-e67c70e1-c0ae-4c6f-be8a-c737f1497088` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-bd2a0389-85f8-4c39-afe8-54f14ca5b065` |
| 4 | `POST /v1/auth/token` | 200 | 22 | `qa-4a10feac-c547-4b2c-977c-2fbc87c1be82` |
| 5 | `GET /v1/accounts/me` | 200 | 19 | `qa-7447b5ef-ed00-48a3-bf5f-9ed702628f8a` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 55 | `qa-1a2c1ac0-0de7-40a8-8dba-0742cd711c89` |
| 7 | `POST /v1/auth/token` | 200 | 17 | `qa-5792d5f6-aa17-4c04-a5c2-00749703931e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-cb71f7ca-5b03-4b59-9bb6-196d90ecee57` |
| 9 | `POST /v1/auth/token` | 401 | 16 | `qa-548b8ec1-cd9d-410b-ab2c-21bc214bf271` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-85e9c5c6-cb90-448a-845c-92cf672b562a` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-99961357-ddae-4e4a-a847-a8c6f7a4ba2b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fce25069-2030-4499-9d57-e52e4e0da4de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fce25069-2030-4499-9d57-e52e4e0da4de
Content-Type: application/json

--- request body ---
{"handle":"qa-66f7113dedd8","displayName":"QA 66f7113dedd8","password":"****","region":"eu"}

--- response: 201 in 397 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-fce25069-2030-4499-9d57-e52e4e0da4de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-66f7113dedd8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_31520e22-86a9-4cea-b586-f3ac87145c07","handle":"qa-66f7113dedd8","displayName":"QA 66f7113dedd8","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.447061093Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e67c70e1-c0ae-4c6f-be8a-c737f1497088

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e67c70e1-c0ae-4c6f-be8a-c737f1497088
Content-Type: application/json

--- request body ---
{"handle":"qa-cd09075949d4","displayName":"QA cd09075949d4","password":"****","region":"us"}

--- response: 201 in 61 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e67c70e1-c0ae-4c6f-be8a-c737f1497088
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-cd09075949d4
X-Served-Region: us
Content-Length: 181

{"id":"acc_2b2cb70e-2bfd-404c-bc53-7fdf6f320532","handle":"qa-cd09075949d4","displayName":"QA cd09075949d4","region":"us","role":"user","createdAt":"2026-12-27T08:59:09.850576044Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bd2a0389-85f8-4c39-afe8-54f14ca5b065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd2a0389-85f8-4c39-afe8-54f14ca5b065
Content-Type: application/json

--- request body ---
{"handle":"qa-66f7113dedd8","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd2a0389-85f8-4c39-afe8-54f14ca5b065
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_31520e22-86a9-4cea-b586-f3ac87145c07"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4a10feac-c547-4b2c-977c-2fbc87c1be82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a10feac-c547-4b2c-977c-2fbc87c1be82
Content-Type: application/json

--- request body ---
{"handle":"qa-66f7113dedd8","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a10feac-c547-4b2c-977c-2fbc87c1be82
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_31520e22-86a9-4cea-b586-f3ac87145c07"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-7447b5ef-ed00-48a3-bf5f-9ed702628f8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7447b5ef-ed00-48a3-bf5f-9ed702628f8a
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-7447b5ef-ed00-48a3-bf5f-9ed702628f8a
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

{"id":"acc_31520e22-86a9-4cea-b586-f3ac87145c07","handle":"qa-66f7113dedd8","displayName":"QA 66f7113dedd8","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.447061093Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-cd09075949d4
correlation: qa-1a2c1ac0-0de7-40a8-8dba-0742cd711c89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a2c1ac0-0de7-40a8-8dba-0742cd711c89
Content-Type: application/json

--- response: 200 in 55 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a2c1ac0-0de7-40a8-8dba-0742cd711c89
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

{"handle":"qa-cd09075949d4","displayName":"QA cd09075949d4","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-5792d5f6-aa17-4c04-a5c2-00749703931e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5792d5f6-aa17-4c04-a5c2-00749703931e
Content-Type: application/json

--- request body ---
{"handle":"qa-cd09075949d4","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-5792d5f6-aa17-4c04-a5c2-00749703931e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2b2cb70e-2bfd-404c-bc53-7fdf6f320532"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb71f7ca-5b03-4b59-9bb6-196d90ecee57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb71f7ca-5b03-4b59-9bb6-196d90ecee57
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb71f7ca-5b03-4b59-9bb6-196d90ecee57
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
correlation: qa-548b8ec1-cd9d-410b-ab2c-21bc214bf271

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-548b8ec1-cd9d-410b-ab2c-21bc214bf271
Content-Type: application/json

--- request body ---
{"handle":"qa-cd09075949d4","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-548b8ec1-cd9d-410b-ab2c-21bc214bf271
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-548b8ec1-cd9d-410b-ab2c-21bc214bf271"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85e9c5c6-cb90-448a-845c-92cf672b562a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85e9c5c6-cb90-448a-845c-92cf672b562a
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-85e9c5c6-cb90-448a-845c-92cf672b562a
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
correlation: qa-99961357-ddae-4e4a-a847-a8c6f7a4ba2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99961357-ddae-4e4a-a847-a8c6f7a4ba2b
Content-Type: application/json

--- request body ---
{"handle":"qa-66f7113dedd8","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99961357-ddae-4e4a-a847-a8c6f7a4ba2b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99961357-ddae-4e4a-a847-a8c6f7a4ba2b"}
```
