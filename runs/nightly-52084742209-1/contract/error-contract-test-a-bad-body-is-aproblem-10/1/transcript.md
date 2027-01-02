# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-fbb46a09-82d5-4d87-b35a-3e6e0b4308f3` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-6b228761-0000-4e1b-97ac-a20749a0c2af` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-f675f15d-b1dc-45f2-bd34-c7aa05e474c6` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-89380ea7-6ede-45cf-b15e-1cfbc15a3105` |
| 5 | `POST /v1/conversations` | 415 | 13 | `qa-4ca03ad6-48b7-44fc-a5e4-9fae44af25f7` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-e9f2a71f-89be-42a4-8bbc-232655878d9d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-4d8b6942-918e-4cca-9780-749da6773121` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-16036125-a633-41f1-8b4c-930d0026f1fb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-048ab41f-68e6-43f4-8274-fa38339181e3` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-d7667a80-a4de-4c67-b1ab-e795e2db6656` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fbb46a09-82d5-4d87-b35a-3e6e0b4308f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbb46a09-82d5-4d87-b35a-3e6e0b4308f3
Content-Type: application/json

--- request body ---
{"handle":"qa-3aaa25e09da7","displayName":"QA 3aaa25e09da7","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbb46a09-82d5-4d87-b35a-3e6e0b4308f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 9
Location: /v1/accounts/qa-3aaa25e09da7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8329fb64-a506-46b2-94bd-b9e5604a9da9","handle":"qa-3aaa25e09da7","displayName":"QA 3aaa25e09da7","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.954388299Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6b228761-0000-4e1b-97ac-a20749a0c2af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b228761-0000-4e1b-97ac-a20749a0c2af
Content-Type: application/json

--- request body ---
{"handle":"qa-a2917b0a4c87","displayName":"QA a2917b0a4c87","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b228761-0000-4e1b-97ac-a20749a0c2af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Location: /v1/accounts/qa-a2917b0a4c87
X-Served-Region: eu
Content-Length: 181

{"id":"acc_198292fd-885e-4674-8fe8-29694fe89173","handle":"qa-a2917b0a4c87","displayName":"QA a2917b0a4c87","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.003216892Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f675f15d-b1dc-45f2-bd34-c7aa05e474c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f675f15d-b1dc-45f2-bd34-c7aa05e474c6
Content-Type: application/json

--- request body ---
{"handle":"qa-3aaa25e09da7","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f675f15d-b1dc-45f2-bd34-c7aa05e474c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8329fb64-a506-46b2-94bd-b9e5604a9da9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-89380ea7-6ede-45cf-b15e-1cfbc15a3105

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89380ea7-6ede-45cf-b15e-1cfbc15a3105
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a2917b0a4c87","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-89380ea7-6ede-45cf-b15e-1cfbc15a3105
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
Location: /v1/conversations/cnv_8c7f37c0-5814-4c29-b658-30a4d36a3822
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8c7f37c0-5814-4c29-b658-30a4d36a3822","subject":"Error contract","status":"open","region":"eu","participants":["qa-3aaa25e09da7","qa-a2917b0a4c87"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.055105262Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4ca03ad6-48b7-44fc-a5e4-9fae44af25f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ca03ad6-48b7-44fc-a5e4-9fae44af25f7
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ca03ad6-48b7-44fc-a5e4-9fae44af25f7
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-4ca03ad6-48b7-44fc-a5e4-9fae44af25f7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e9f2a71f-89be-42a4-8bbc-232655878d9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9f2a71f-89be-42a4-8bbc-232655878d9d
Content-Type: application/json

--- request body ---
{"handle":"qa-a2917b0a4c87","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9f2a71f-89be-42a4-8bbc-232655878d9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_198292fd-885e-4674-8fe8-29694fe89173"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4d8b6942-918e-4cca-9780-749da6773121

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d8b6942-918e-4cca-9780-749da6773121
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4d8b6942-918e-4cca-9780-749da6773121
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
correlation: qa-16036125-a633-41f1-8b4c-930d0026f1fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16036125-a633-41f1-8b4c-930d0026f1fb
Content-Type: application/json

--- request body ---
{"handle":"qa-a2917b0a4c87","password":"****"}

--- response: 401 in 25 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16036125-a633-41f1-8b4c-930d0026f1fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16036125-a633-41f1-8b4c-930d0026f1fb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-048ab41f-68e6-43f4-8274-fa38339181e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-048ab41f-68e6-43f4-8274-fa38339181e3
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-048ab41f-68e6-43f4-8274-fa38339181e3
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d7667a80-a4de-4c67-b1ab-e795e2db6656

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7667a80-a4de-4c67-b1ab-e795e2db6656
Content-Type: application/json

--- request body ---
{"handle":"qa-3aaa25e09da7","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7667a80-a4de-4c67-b1ab-e795e2db6656
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7667a80-a4de-4c67-b1ab-e795e2db6656"}
```
