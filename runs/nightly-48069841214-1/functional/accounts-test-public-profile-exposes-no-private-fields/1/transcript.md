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
| 1 | `POST /v1/accounts` | 201 | 349 | `qa-a383f401-f57f-4413-b925-8e340cf29469` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-7862a380-b047-467a-8f5b-5617a96d9ddf` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-970b2536-8f8c-4660-990e-9a89a98b6052` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 23 | `qa-2366de12-b801-46de-a268-334d2181ac25` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-ac03295c-16a1-4115-a9e2-84911cd488d9` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-d2bb5dd6-0c3d-4f1b-9d75-1182043bca4c` |
| 7 | `POST /v1/auth/token` | 200 | 14 | `qa-d32cf090-f6a5-43e6-8c39-3fc93a21bd3c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e9ec834e-cf93-48cc-b35a-d25fd8d45f64` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-68bc5143-913b-4cd0-991d-194631f88f1a` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ffa5e9ab-78e5-4d2c-bcc8-2a6da36a1c12` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-3fb89bb3-d44b-426f-b407-38afabef9573` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a383f401-f57f-4413-b925-8e340cf29469

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a383f401-f57f-4413-b925-8e340cf29469
Content-Type: application/json

--- request body ---
{"handle":"qa-9de90ebe0667","displayName":"QA 9de90ebe0667","password":"****","region":"eu"}

--- response: 201 in 349 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a383f401-f57f-4413-b925-8e340cf29469
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-9de90ebe0667
X-Served-Region: eu
Content-Length: 181

{"id":"acc_93e1aa53-ad2b-4306-8e8d-594cecb9bc5e","handle":"qa-9de90ebe0667","displayName":"QA 9de90ebe0667","region":"eu","role":"user","createdAt":"2026-12-08T13:25:12.478028442Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7862a380-b047-467a-8f5b-5617a96d9ddf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7862a380-b047-467a-8f5b-5617a96d9ddf
Content-Type: application/json

--- request body ---
{"handle":"qa-dc8792ba4112","displayName":"QA dc8792ba4112","password":"****","region":"us"}

--- response: 201 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7862a380-b047-467a-8f5b-5617a96d9ddf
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
Location: /v1/accounts/qa-dc8792ba4112
X-Served-Region: us
Content-Length: 181

{"id":"acc_5ccb3cb1-77f9-446d-8af4-f01ea7c9b42f","handle":"qa-dc8792ba4112","displayName":"QA dc8792ba4112","region":"us","role":"user","createdAt":"2026-12-08T13:25:12.756217675Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-970b2536-8f8c-4660-990e-9a89a98b6052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-970b2536-8f8c-4660-990e-9a89a98b6052
Content-Type: application/json

--- request body ---
{"handle":"qa-9de90ebe0667","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-970b2536-8f8c-4660-990e-9a89a98b6052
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93e1aa53-ad2b-4306-8e8d-594cecb9bc5e"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-dc8792ba4112
correlation: qa-2366de12-b801-46de-a268-334d2181ac25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2366de12-b801-46de-a268-334d2181ac25
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2366de12-b801-46de-a268-334d2181ac25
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

{"handle":"qa-dc8792ba4112","displayName":"QA dc8792ba4112","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-dc8792ba4112
correlation: qa-ac03295c-16a1-4115-a9e2-84911cd488d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac03295c-16a1-4115-a9e2-84911cd488d9
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac03295c-16a1-4115-a9e2-84911cd488d9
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

{"handle":"qa-dc8792ba4112","displayName":"QA dc8792ba4112","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-dc8792ba4112
correlation: qa-d2bb5dd6-0c3d-4f1b-9d75-1182043bca4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2bb5dd6-0c3d-4f1b-9d75-1182043bca4c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2bb5dd6-0c3d-4f1b-9d75-1182043bca4c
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

{"handle":"qa-dc8792ba4112","displayName":"QA dc8792ba4112","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-d32cf090-f6a5-43e6-8c39-3fc93a21bd3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d32cf090-f6a5-43e6-8c39-3fc93a21bd3c
Content-Type: application/json

--- request body ---
{"handle":"qa-dc8792ba4112","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d32cf090-f6a5-43e6-8c39-3fc93a21bd3c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5ccb3cb1-77f9-446d-8af4-f01ea7c9b42f"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e9ec834e-cf93-48cc-b35a-d25fd8d45f64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9ec834e-cf93-48cc-b35a-d25fd8d45f64
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e9ec834e-cf93-48cc-b35a-d25fd8d45f64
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
correlation: qa-68bc5143-913b-4cd0-991d-194631f88f1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68bc5143-913b-4cd0-991d-194631f88f1a
Content-Type: application/json

--- request body ---
{"handle":"qa-dc8792ba4112","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68bc5143-913b-4cd0-991d-194631f88f1a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-68bc5143-913b-4cd0-991d-194631f88f1a"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ffa5e9ab-78e5-4d2c-bcc8-2a6da36a1c12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffa5e9ab-78e5-4d2c-bcc8-2a6da36a1c12
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ffa5e9ab-78e5-4d2c-bcc8-2a6da36a1c12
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
correlation: qa-3fb89bb3-d44b-426f-b407-38afabef9573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fb89bb3-d44b-426f-b407-38afabef9573
Content-Type: application/json

--- request body ---
{"handle":"qa-9de90ebe0667","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3fb89bb3-d44b-426f-b407-38afabef9573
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3fb89bb3-d44b-426f-b407-38afabef9573"}
```
