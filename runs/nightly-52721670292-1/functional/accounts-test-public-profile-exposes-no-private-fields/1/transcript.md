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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-d2e9f8af-2971-4107-8b90-e693d43d92b6` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-2c7cbce2-2b9f-42a1-831d-b44a6ea6c147` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-da4bb210-92c5-4b4a-808e-93cc6bd29062` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 15 | `qa-af5ea840-0670-4953-8ea1-823750026c5c` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-42b079a0-6de4-4540-8ce3-1131e38778c8` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 6 | `qa-bea919a4-e6c1-43e1-9018-78971bc52a6f` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-6855e618-a2f4-490f-a6f0-cd314c2fddbd` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-508e6325-8f64-429e-998e-07cb2a4dfe78` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-62fdb8e5-b3e1-4e70-b9e9-2209a84ddb73` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-85dad838-5339-4f7e-938f-4882bcb7dd1d` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-bee763e9-90c1-4596-a9a8-75aa35162e71` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d2e9f8af-2971-4107-8b90-e693d43d92b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2e9f8af-2971-4107-8b90-e693d43d92b6
Content-Type: application/json

--- request body ---
{"handle":"qa-705690390c25","displayName":"QA 705690390c25","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2e9f8af-2971-4107-8b90-e693d43d92b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-705690390c25
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ca6ad4ef-6f29-4845-aa94-62ba9906a164","handle":"qa-705690390c25","displayName":"QA 705690390c25","region":"eu","role":"user","createdAt":"2026-12-30T09:31:14.731294483Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2c7cbce2-2b9f-42a1-831d-b44a6ea6c147

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c7cbce2-2b9f-42a1-831d-b44a6ea6c147
Content-Type: application/json

--- request body ---
{"handle":"qa-fae90d3a69c6","displayName":"QA fae90d3a69c6","password":"****","region":"us"}

--- response: 201 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c7cbce2-2b9f-42a1-831d-b44a6ea6c147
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
Location: /v1/accounts/qa-fae90d3a69c6
X-Served-Region: us
Content-Length: 181

{"id":"acc_c65a6de7-d948-4272-94d2-73261a307dd2","handle":"qa-fae90d3a69c6","displayName":"QA fae90d3a69c6","region":"us","role":"user","createdAt":"2026-12-30T09:31:14.757721126Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-da4bb210-92c5-4b4a-808e-93cc6bd29062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da4bb210-92c5-4b4a-808e-93cc6bd29062
Content-Type: application/json

--- request body ---
{"handle":"qa-705690390c25","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-da4bb210-92c5-4b4a-808e-93cc6bd29062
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ca6ad4ef-6f29-4845-aa94-62ba9906a164"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-fae90d3a69c6
correlation: qa-af5ea840-0670-4953-8ea1-823750026c5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af5ea840-0670-4953-8ea1-823750026c5c
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-af5ea840-0670-4953-8ea1-823750026c5c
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

{"handle":"qa-fae90d3a69c6","displayName":"QA fae90d3a69c6","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-fae90d3a69c6
correlation: qa-42b079a0-6de4-4540-8ce3-1131e38778c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42b079a0-6de4-4540-8ce3-1131e38778c8
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-42b079a0-6de4-4540-8ce3-1131e38778c8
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

{"handle":"qa-fae90d3a69c6","displayName":"QA fae90d3a69c6","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-fae90d3a69c6
correlation: qa-bea919a4-e6c1-43e1-9018-78971bc52a6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bea919a4-e6c1-43e1-9018-78971bc52a6f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-bea919a4-e6c1-43e1-9018-78971bc52a6f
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

{"handle":"qa-fae90d3a69c6","displayName":"QA fae90d3a69c6","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-6855e618-a2f4-490f-a6f0-cd314c2fddbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6855e618-a2f4-490f-a6f0-cd314c2fddbd
Content-Type: application/json

--- request body ---
{"handle":"qa-fae90d3a69c6","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-6855e618-a2f4-490f-a6f0-cd314c2fddbd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c65a6de7-d948-4272-94d2-73261a307dd2"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-508e6325-8f64-429e-998e-07cb2a4dfe78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-508e6325-8f64-429e-998e-07cb2a4dfe78
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-508e6325-8f64-429e-998e-07cb2a4dfe78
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
correlation: qa-62fdb8e5-b3e1-4e70-b9e9-2209a84ddb73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62fdb8e5-b3e1-4e70-b9e9-2209a84ddb73
Content-Type: application/json

--- request body ---
{"handle":"qa-fae90d3a69c6","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62fdb8e5-b3e1-4e70-b9e9-2209a84ddb73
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-62fdb8e5-b3e1-4e70-b9e9-2209a84ddb73"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85dad838-5339-4f7e-938f-4882bcb7dd1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85dad838-5339-4f7e-938f-4882bcb7dd1d
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-85dad838-5339-4f7e-938f-4882bcb7dd1d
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
correlation: qa-bee763e9-90c1-4596-a9a8-75aa35162e71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bee763e9-90c1-4596-a9a8-75aa35162e71
Content-Type: application/json

--- request body ---
{"handle":"qa-705690390c25","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bee763e9-90c1-4596-a9a8-75aa35162e71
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bee763e9-90c1-4596-a9a8-75aa35162e71"}
```
