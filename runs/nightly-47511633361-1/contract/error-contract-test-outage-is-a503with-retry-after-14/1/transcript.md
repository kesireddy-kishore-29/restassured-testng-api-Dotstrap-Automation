# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-a8cc3418-594c-46f9-a5c5-5c65585fd0c1` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-5ca6c738-6bed-42b7-8d33-e7bf2e928eaa` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-2d36f31c-fbcc-4af2-8e61-19bb8e22ef4f` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-e3f91b99-c652-46e8-ae1f-ca3eb05874f2` |
| 5 | `GET /v1/credits/ledger` | 503 | 18 | `qa-3430696b-20be-438b-8b0f-2cfbf05fd8c6` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-2996d300-e09b-4ec1-b148-9fe45cc05bcc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-6ecea085-089c-4693-822e-ffb7ed9ce3af` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-f50f51e9-53b9-4631-9d9d-d8e65a161560` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-dd45b6cf-f87d-45f8-be7d-d8a7a14359fa` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-e84932c3-3f3d-4273-a857-14632f80760b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a8cc3418-594c-46f9-a5c5-5c65585fd0c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8cc3418-594c-46f9-a5c5-5c65585fd0c1
Content-Type: application/json

--- request body ---
{"handle":"qa-cd8c625ec2dc","displayName":"QA cd8c625ec2dc","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8cc3418-594c-46f9-a5c5-5c65585fd0c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Location: /v1/accounts/qa-cd8c625ec2dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b4ada03e-a1ad-4693-8ecc-14b4d2b97935","handle":"qa-cd8c625ec2dc","displayName":"QA cd8c625ec2dc","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.367228408Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5ca6c738-6bed-42b7-8d33-e7bf2e928eaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca6c738-6bed-42b7-8d33-e7bf2e928eaa
Content-Type: application/json

--- request body ---
{"handle":"qa-29c75e3ee2ae","displayName":"QA 29c75e3ee2ae","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ca6c738-6bed-42b7-8d33-e7bf2e928eaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Location: /v1/accounts/qa-29c75e3ee2ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e12ba652-555f-4253-b4fc-871dbe76414b","handle":"qa-29c75e3ee2ae","displayName":"QA 29c75e3ee2ae","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.388274439Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2d36f31c-fbcc-4af2-8e61-19bb8e22ef4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d36f31c-fbcc-4af2-8e61-19bb8e22ef4f
Content-Type: application/json

--- request body ---
{"handle":"qa-cd8c625ec2dc","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d36f31c-fbcc-4af2-8e61-19bb8e22ef4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b4ada03e-a1ad-4693-8ecc-14b4d2b97935"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e3f91b99-c652-46e8-ae1f-ca3eb05874f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3f91b99-c652-46e8-ae1f-ca3eb05874f2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-29c75e3ee2ae","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3f91b99-c652-46e8-ae1f-ca3eb05874f2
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
Location: /v1/conversations/cnv_a7de8c2f-06bc-4a42-bde9-4a29a28dddcf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a7de8c2f-06bc-4a42-bde9-4a29a28dddcf","subject":"Error contract","status":"open","region":"eu","participants":["qa-cd8c625ec2dc","qa-29c75e3ee2ae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.462599696Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3430696b-20be-438b-8b0f-2cfbf05fd8c6

--- request headers ---
Accept: application/json
X-Fault-Key: 6ce2d2a4-801a-4d50-927f-a6997c0d06e1
X-Fault: unavailable-once
X-Correlation-Id: qa-3430696b-20be-438b-8b0f-2cfbf05fd8c6
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3430696b-20be-438b-8b0f-2cfbf05fd8c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-3430696b-20be-438b-8b0f-2cfbf05fd8c6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2996d300-e09b-4ec1-b148-9fe45cc05bcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2996d300-e09b-4ec1-b148-9fe45cc05bcc
Content-Type: application/json

--- request body ---
{"handle":"qa-29c75e3ee2ae","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2996d300-e09b-4ec1-b148-9fe45cc05bcc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e12ba652-555f-4253-b4fc-871dbe76414b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ecea085-089c-4693-822e-ffb7ed9ce3af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ecea085-089c-4693-822e-ffb7ed9ce3af
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ecea085-089c-4693-822e-ffb7ed9ce3af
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
correlation: qa-f50f51e9-53b9-4631-9d9d-d8e65a161560

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f50f51e9-53b9-4631-9d9d-d8e65a161560
Content-Type: application/json

--- request body ---
{"handle":"qa-29c75e3ee2ae","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f50f51e9-53b9-4631-9d9d-d8e65a161560
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f50f51e9-53b9-4631-9d9d-d8e65a161560"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd45b6cf-f87d-45f8-be7d-d8a7a14359fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd45b6cf-f87d-45f8-be7d-d8a7a14359fa
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dd45b6cf-f87d-45f8-be7d-d8a7a14359fa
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
correlation: qa-e84932c3-3f3d-4273-a857-14632f80760b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e84932c3-3f3d-4273-a857-14632f80760b
Content-Type: application/json

--- request body ---
{"handle":"qa-cd8c625ec2dc","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e84932c3-3f3d-4273-a857-14632f80760b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e84932c3-3f3d-4273-a857-14632f80760b"}
```
