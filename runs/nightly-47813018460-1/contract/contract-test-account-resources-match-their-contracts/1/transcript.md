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
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-b20fe0d5-cdad-4b74-b0ea-197f403d2f42` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-16843f88-22c0-4877-b5b9-5cc0b54a62e3` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-3fab4b9a-f04d-40f7-ad26-473284e1efac` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-d9ef2128-ba5e-4f4c-88a8-13474d53dc79` |
| 5 | `GET /v1/accounts/me` | 200 | 14 | `qa-c13ec34f-625e-4e52-9920-2f9bb9fd1491` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-8221103e-6c84-4b50-9b71-8e7a8da13f22` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-fa790656-96b6-481f-ab14-2c2e51bae852` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c3fa269e-b279-44b3-a0d8-4187c5ca4632` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-266ed009-3b18-47ca-b29d-b2055eb29680` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-1b0fcacb-7a77-4f47-923d-fb9fab08c7c0` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-22403e42-5d5d-463a-a2ce-a2e6aa476c62` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b20fe0d5-cdad-4b74-b0ea-197f403d2f42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b20fe0d5-cdad-4b74-b0ea-197f403d2f42
Content-Type: application/json

--- request body ---
{"handle":"qa-f7546270f1b1","displayName":"QA f7546270f1b1","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-b20fe0d5-cdad-4b74-b0ea-197f403d2f42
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
Location: /v1/accounts/qa-f7546270f1b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_32038b20-bd00-4810-9554-53052533c2e3","handle":"qa-f7546270f1b1","displayName":"QA f7546270f1b1","region":"eu","role":"user","createdAt":"2026-12-07T11:44:46.312712358Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-16843f88-22c0-4877-b5b9-5cc0b54a62e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16843f88-22c0-4877-b5b9-5cc0b54a62e3
Content-Type: application/json

--- request body ---
{"handle":"qa-1f6dc03335aa","displayName":"QA 1f6dc03335aa","password":"****","region":"us"}

--- response: 201 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-16843f88-22c0-4877-b5b9-5cc0b54a62e3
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
Location: /v1/accounts/qa-1f6dc03335aa
X-Served-Region: us
Content-Length: 181

{"id":"acc_f9197dcb-fe82-4281-94a9-1f802f49acf7","handle":"qa-1f6dc03335aa","displayName":"QA 1f6dc03335aa","region":"us","role":"user","createdAt":"2026-12-07T11:44:46.360441338Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3fab4b9a-f04d-40f7-ad26-473284e1efac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fab4b9a-f04d-40f7-ad26-473284e1efac
Content-Type: application/json

--- request body ---
{"handle":"qa-f7546270f1b1","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fab4b9a-f04d-40f7-ad26-473284e1efac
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32038b20-bd00-4810-9554-53052533c2e3"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d9ef2128-ba5e-4f4c-88a8-13474d53dc79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9ef2128-ba5e-4f4c-88a8-13474d53dc79
Content-Type: application/json

--- request body ---
{"handle":"qa-f7546270f1b1","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9ef2128-ba5e-4f4c-88a8-13474d53dc79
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32038b20-bd00-4810-9554-53052533c2e3"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-c13ec34f-625e-4e52-9920-2f9bb9fd1491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c13ec34f-625e-4e52-9920-2f9bb9fd1491
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-c13ec34f-625e-4e52-9920-2f9bb9fd1491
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

{"id":"acc_32038b20-bd00-4810-9554-53052533c2e3","handle":"qa-f7546270f1b1","displayName":"QA f7546270f1b1","region":"eu","role":"user","createdAt":"2026-12-07T11:44:46.312712358Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-1f6dc03335aa
correlation: qa-8221103e-6c84-4b50-9b71-8e7a8da13f22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8221103e-6c84-4b50-9b71-8e7a8da13f22
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-8221103e-6c84-4b50-9b71-8e7a8da13f22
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

{"handle":"qa-1f6dc03335aa","displayName":"QA 1f6dc03335aa","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-fa790656-96b6-481f-ab14-2c2e51bae852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa790656-96b6-481f-ab14-2c2e51bae852
Content-Type: application/json

--- request body ---
{"handle":"qa-1f6dc03335aa","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa790656-96b6-481f-ab14-2c2e51bae852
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f9197dcb-fe82-4281-94a9-1f802f49acf7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3fa269e-b279-44b3-a0d8-4187c5ca4632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3fa269e-b279-44b3-a0d8-4187c5ca4632
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3fa269e-b279-44b3-a0d8-4187c5ca4632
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
correlation: qa-266ed009-3b18-47ca-b29d-b2055eb29680

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-266ed009-3b18-47ca-b29d-b2055eb29680
Content-Type: application/json

--- request body ---
{"handle":"qa-1f6dc03335aa","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-266ed009-3b18-47ca-b29d-b2055eb29680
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-266ed009-3b18-47ca-b29d-b2055eb29680"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1b0fcacb-7a77-4f47-923d-fb9fab08c7c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b0fcacb-7a77-4f47-923d-fb9fab08c7c0
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1b0fcacb-7a77-4f47-923d-fb9fab08c7c0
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
correlation: qa-22403e42-5d5d-463a-a2ce-a2e6aa476c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22403e42-5d5d-463a-a2ce-a2e6aa476c62
Content-Type: application/json

--- request body ---
{"handle":"qa-f7546270f1b1","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22403e42-5d5d-463a-a2ce-a2e6aa476c62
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22403e42-5d5d-463a-a2ce-a2e6aa476c62"}
```
