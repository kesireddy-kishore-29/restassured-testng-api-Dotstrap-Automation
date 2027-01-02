# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-2bc054f3-4f76-44d1-ad71-2ab72eaaeb75` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-15e9cdc4-b4b5-4787-8604-9f1f293bdb49` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-7b422de6-dcc4-4d04-9476-7fca1777bb27` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-1a5b3f35-6ea8-4692-b31e-a53647cf4a38` |
| 5 | `POST /v1/conversations` | 201 | 37 | `qa-d31c1dd0-b23e-47b1-b407-be5745b1db65` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-bc83585e-06b2-45a2-8938-475c0d8b1f09` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 23 | `qa-77fc639d-3c10-4c2e-af8a-f7d62fdd051a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f054f35a-102e-461e-adc3-e5e7d755eee4` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-a6b785a0-29b8-4769-8bfe-ccb12b0bda14` |
| 10 | `POST /v1/auth/token` | 200 | 24 | `qa-d525999a-aaf8-4b72-8a5c-c7659ec9aabf` |
| 11 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3a8adc4d-dcb1-4caf-a1b0-36608b9f9b52` |
| 12 | `POST /v1/auth/token` | 401 | 26 | `qa-5fd405fc-4a56-4f21-946f-d63e4459ab22` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-a91a0c60-44ea-4f88-a3c4-b98add000e27` |
| 14 | `POST /v1/auth/token` | 401 | 57 | `qa-4050325f-99a3-4e93-bce7-16f66dbd1cae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2bc054f3-4f76-44d1-ad71-2ab72eaaeb75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc054f3-4f76-44d1-ad71-2ab72eaaeb75
Content-Type: application/json

--- request body ---
{"handle":"qa-928964ede5d9","displayName":"QA 928964ede5d9","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bc054f3-4f76-44d1-ad71-2ab72eaaeb75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 9
Location: /v1/accounts/qa-928964ede5d9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f11049a-80c0-49ec-9558-588bab53a1f1","handle":"qa-928964ede5d9","displayName":"QA 928964ede5d9","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.793002573Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-15e9cdc4-b4b5-4787-8604-9f1f293bdb49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15e9cdc4-b4b5-4787-8604-9f1f293bdb49
Content-Type: application/json

--- request body ---
{"handle":"qa-1b615ea7f367","displayName":"QA 1b615ea7f367","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-15e9cdc4-b4b5-4787-8604-9f1f293bdb49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 9
Location: /v1/accounts/qa-1b615ea7f367
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1ee32a1-21f4-4a9f-8f4f-80c75ef6844b","handle":"qa-1b615ea7f367","displayName":"QA 1b615ea7f367","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.845535020Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-7b422de6-dcc4-4d04-9476-7fca1777bb27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b422de6-dcc4-4d04-9476-7fca1777bb27
Content-Type: application/json

--- request body ---
{"handle":"qa-cc50e59ed38b","displayName":"QA cc50e59ed38b","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b422de6-dcc4-4d04-9476-7fca1777bb27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-cc50e59ed38b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4b2a0bfc-343f-49c7-bfed-a5b188921555","handle":"qa-cc50e59ed38b","displayName":"QA cc50e59ed38b","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.904779214Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-1a5b3f35-6ea8-4692-b31e-a53647cf4a38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a5b3f35-6ea8-4692-b31e-a53647cf4a38
Content-Type: application/json

--- request body ---
{"handle":"qa-928964ede5d9","password":"****"}

--- response: 200 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a5b3f35-6ea8-4692-b31e-a53647cf4a38
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f11049a-80c0-49ec-9558-588bab53a1f1"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d31c1dd0-b23e-47b1-b407-be5745b1db65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d31c1dd0-b23e-47b1-b407-be5745b1db65
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1b615ea7f367","subject":"Error contract","message":"Hi"}

--- response: 201 in 37 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d31c1dd0-b23e-47b1-b407-be5745b1db65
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
Location: /v1/conversations/cnv_40059249-b35b-45d8-a203-9d44f4bfd193
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_40059249-b35b-45d8-a203-9d44f4bfd193","subject":"Error contract","status":"open","region":"eu","participants":["qa-928964ede5d9","qa-1b615ea7f367"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.025002377Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bc83585e-06b2-45a2-8938-475c0d8b1f09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc83585e-06b2-45a2-8938-475c0d8b1f09
Content-Type: application/json

--- request body ---
{"handle":"qa-cc50e59ed38b","password":"****"}

--- response: 200 in 41 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc83585e-06b2-45a2-8938-475c0d8b1f09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b2a0bfc-343f-49c7-bfed-a5b188921555"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_40059249-b35b-45d8-a203-9d44f4bfd193/close
correlation: qa-77fc639d-3c10-4c2e-af8a-f7d62fdd051a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77fc639d-3c10-4c2e-af8a-f7d62fdd051a
Content-Type: application/json

--- response: 403 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77fc639d-3c10-4c2e-af8a-f7d62fdd051a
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_40059249-b35b-45d8-a203-9d44f4bfd193/close","correlationId":"qa-77fc639d-3c10-4c2e-af8a-f7d62fdd051a"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f054f35a-102e-461e-adc3-e5e7d755eee4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f054f35a-102e-461e-adc3-e5e7d755eee4
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f054f35a-102e-461e-adc3-e5e7d755eee4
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a6b785a0-29b8-4769-8bfe-ccb12b0bda14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6b785a0-29b8-4769-8bfe-ccb12b0bda14
Content-Type: application/json

--- request body ---
{"handle":"qa-cc50e59ed38b","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6b785a0-29b8-4769-8bfe-ccb12b0bda14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a6b785a0-29b8-4769-8bfe-ccb12b0bda14"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d525999a-aaf8-4b72-8a5c-c7659ec9aabf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d525999a-aaf8-4b72-8a5c-c7659ec9aabf
Content-Type: application/json

--- request body ---
{"handle":"qa-1b615ea7f367","password":"****"}

--- response: 200 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d525999a-aaf8-4b72-8a5c-c7659ec9aabf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1ee32a1-21f4-4a9f-8f4f-80c75ef6844b"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a8adc4d-dcb1-4caf-a1b0-36608b9f9b52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a8adc4d-dcb1-4caf-a1b0-36608b9f9b52
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a8adc4d-dcb1-4caf-a1b0-36608b9f9b52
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-5fd405fc-4a56-4f21-946f-d63e4459ab22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fd405fc-4a56-4f21-946f-d63e4459ab22
Content-Type: application/json

--- request body ---
{"handle":"qa-1b615ea7f367","password":"****"}

--- response: 401 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5fd405fc-4a56-4f21-946f-d63e4459ab22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5fd405fc-4a56-4f21-946f-d63e4459ab22"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a91a0c60-44ea-4f88-a3c4-b98add000e27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a91a0c60-44ea-4f88-a3c4-b98add000e27
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a91a0c60-44ea-4f88-a3c4-b98add000e27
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-4050325f-99a3-4e93-bce7-16f66dbd1cae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4050325f-99a3-4e93-bce7-16f66dbd1cae
Content-Type: application/json

--- request body ---
{"handle":"qa-928964ede5d9","password":"****"}

--- response: 401 in 57 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4050325f-99a3-4e93-bce7-16f66dbd1cae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4050325f-99a3-4e93-bce7-16f66dbd1cae"}
```
