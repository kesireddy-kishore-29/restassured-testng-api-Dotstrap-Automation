# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 555 | `qa-ba3b7334-b364-4c66-92c3-a5791a5ab970` |
| 2 | `POST /v1/accounts` | 201 | 73 | `qa-eb5ebe4c-5d98-4a5e-a2eb-ebcb66d9194e` |
| 3 | `POST /v1/accounts` | 201 | 42 | `qa-195be76a-6963-441f-bf64-ad092c09a1ac` |
| 4 | `POST /v1/auth/token` | 200 | 56 | `qa-bc698754-e189-4e46-b93a-f500307f401f` |
| 5 | `POST /v1/conversations` | 201 | 69 | `qa-12347297-3397-44a1-9bc8-6c3303ed58c4` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-c623288a-413b-4169-95bb-8f48ccef1e38` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 44 | `qa-87e83156-b088-4ab5-ab3e-2865029cdb05` |
| 8 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-7d1aa836-d529-47b9-85a5-f36276ddce1b` |
| 9 | `POST /v1/auth/token` | 401 | 38 | `qa-bcea3079-95b0-4974-933d-8b73c8f2dced` |
| 10 | `POST /v1/auth/token` | 200 | 49 | `qa-e63b27ec-3320-4d5a-afc7-e5bb728585a5` |
| 11 | `DELETE /v1/accounts/me` | 204 | 60 | `qa-be385a21-cb8a-4928-9a6e-68456150234e` |
| 12 | `POST /v1/auth/token` | 401 | 27 | `qa-51b448bf-d25f-4298-a281-324fb25e9448` |
| 13 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-eb768c6b-4e14-42fd-bd65-a211d973871e` |
| 14 | `POST /v1/auth/token` | 401 | 24 | `qa-a5f74e85-871d-470b-a576-2685af009f8c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ba3b7334-b364-4c66-92c3-a5791a5ab970

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba3b7334-b364-4c66-92c3-a5791a5ab970
Content-Type: application/json

--- request body ---
{"handle":"qa-a1f4cdcd4716","displayName":"QA a1f4cdcd4716","password":"****","region":"eu"}

--- response: 201 in 555 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba3b7334-b364-4c66-92c3-a5791a5ab970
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
Location: /v1/accounts/qa-a1f4cdcd4716
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7aa0dc02-7fb9-4340-ada1-7a36e6f399b0","handle":"qa-a1f4cdcd4716","displayName":"QA a1f4cdcd4716","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.617203161Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-eb5ebe4c-5d98-4a5e-a2eb-ebcb66d9194e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb5ebe4c-5d98-4a5e-a2eb-ebcb66d9194e
Content-Type: application/json

--- request body ---
{"handle":"qa-813a0b2698ec","displayName":"QA 813a0b2698ec","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb5ebe4c-5d98-4a5e-a2eb-ebcb66d9194e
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
Location: /v1/accounts/qa-813a0b2698ec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fcabf739-3ffa-4b62-8a5b-636c06e3de34","handle":"qa-813a0b2698ec","displayName":"QA 813a0b2698ec","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.937819778Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-195be76a-6963-441f-bf64-ad092c09a1ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-195be76a-6963-441f-bf64-ad092c09a1ac
Content-Type: application/json

--- request body ---
{"handle":"qa-7a839fadbb57","displayName":"QA 7a839fadbb57","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-195be76a-6963-441f-bf64-ad092c09a1ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-7a839fadbb57
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6989a70d-59b4-42bf-9d87-3517bb9048db","handle":"qa-7a839fadbb57","displayName":"QA 7a839fadbb57","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.008791733Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-bc698754-e189-4e46-b93a-f500307f401f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc698754-e189-4e46-b93a-f500307f401f
Content-Type: application/json

--- request body ---
{"handle":"qa-a1f4cdcd4716","password":"****"}

--- response: 200 in 56 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc698754-e189-4e46-b93a-f500307f401f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7aa0dc02-7fb9-4340-ada1-7a36e6f399b0"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-12347297-3397-44a1-9bc8-6c3303ed58c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12347297-3397-44a1-9bc8-6c3303ed58c4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-813a0b2698ec","subject":"Error contract","message":"Hi"}

--- response: 201 in 69 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-12347297-3397-44a1-9bc8-6c3303ed58c4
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
Location: /v1/conversations/cnv_05d7ba54-b335-4da2-97d4-b322586ef0f9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_05d7ba54-b335-4da2-97d4-b322586ef0f9","subject":"Error contract","status":"open","region":"eu","participants":["qa-a1f4cdcd4716","qa-813a0b2698ec"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.186173918Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c623288a-413b-4169-95bb-8f48ccef1e38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c623288a-413b-4169-95bb-8f48ccef1e38
Content-Type: application/json

--- request body ---
{"handle":"qa-7a839fadbb57","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-c623288a-413b-4169-95bb-8f48ccef1e38
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6989a70d-59b4-42bf-9d87-3517bb9048db"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_05d7ba54-b335-4da2-97d4-b322586ef0f9/messages
correlation: qa-87e83156-b088-4ab5-ab3e-2865029cdb05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87e83156-b088-4ab5-ab3e-2865029cdb05
Content-Type: application/json

--- response: 403 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87e83156-b088-4ab5-ab3e-2865029cdb05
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_05d7ba54-b335-4da2-97d4-b322586ef0f9/messages","correlationId":"qa-87e83156-b088-4ab5-ab3e-2865029cdb05"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7d1aa836-d529-47b9-85a5-f36276ddce1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d1aa836-d529-47b9-85a5-f36276ddce1b
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7d1aa836-d529-47b9-85a5-f36276ddce1b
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
correlation: qa-bcea3079-95b0-4974-933d-8b73c8f2dced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcea3079-95b0-4974-933d-8b73c8f2dced
Content-Type: application/json

--- request body ---
{"handle":"qa-7a839fadbb57","password":"****"}

--- response: 401 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcea3079-95b0-4974-933d-8b73c8f2dced
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcea3079-95b0-4974-933d-8b73c8f2dced"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e63b27ec-3320-4d5a-afc7-e5bb728585a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e63b27ec-3320-4d5a-afc7-e5bb728585a5
Content-Type: application/json

--- request body ---
{"handle":"qa-813a0b2698ec","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e63b27ec-3320-4d5a-afc7-e5bb728585a5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fcabf739-3ffa-4b62-8a5b-636c06e3de34"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be385a21-cb8a-4928-9a6e-68456150234e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be385a21-cb8a-4928-9a6e-68456150234e
Content-Type: application/json

--- response: 204 in 60 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be385a21-cb8a-4928-9a6e-68456150234e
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
correlation: qa-51b448bf-d25f-4298-a281-324fb25e9448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51b448bf-d25f-4298-a281-324fb25e9448
Content-Type: application/json

--- request body ---
{"handle":"qa-813a0b2698ec","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51b448bf-d25f-4298-a281-324fb25e9448
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51b448bf-d25f-4298-a281-324fb25e9448"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb768c6b-4e14-42fd-bd65-a211d973871e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb768c6b-4e14-42fd-bd65-a211d973871e
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb768c6b-4e14-42fd-bd65-a211d973871e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-a5f74e85-871d-470b-a576-2685af009f8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5f74e85-871d-470b-a576-2685af009f8c
Content-Type: application/json

--- request body ---
{"handle":"qa-a1f4cdcd4716","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5f74e85-871d-470b-a576-2685af009f8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a5f74e85-871d-470b-a576-2685af009f8c"}
```
