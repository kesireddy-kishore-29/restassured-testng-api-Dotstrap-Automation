# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-2db5d399-eb24-43ec-9974-60136b4b1e5c` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-73a92e59-dff6-4a9f-abc0-e200048a7b98` |
| 3 | `POST /v1/auth/token` | 200 | 58 | `qa-33cc5b93-f178-4735-a4e0-ab9290286e02` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-994bd147-4954-4a63-9996-159e6439797d` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 19 | `qa-88630b5a-a589-46d8-8c88-737eb94e6811` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-862c70e7-e1a6-4767-a2b9-af5bd0e229fd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-52eccbf8-eeb2-4033-b56a-543eacb6f30c` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-291ca726-9813-487e-8ae2-1f6bac7272eb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-cd2c5336-0e41-4c90-948e-27351337841e` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-8a2c4902-d79a-47e6-a4e1-5d4461719338` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2db5d399-eb24-43ec-9974-60136b4b1e5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2db5d399-eb24-43ec-9974-60136b4b1e5c
Content-Type: application/json

--- request body ---
{"handle":"qa-3c8afe22ce3b","displayName":"QA 3c8afe22ce3b","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2db5d399-eb24-43ec-9974-60136b4b1e5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 8
Location: /v1/accounts/qa-3c8afe22ce3b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f39cc6a2-93f7-41db-a29c-723b7aefbf93","handle":"qa-3c8afe22ce3b","displayName":"QA 3c8afe22ce3b","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.701978294Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-73a92e59-dff6-4a9f-abc0-e200048a7b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73a92e59-dff6-4a9f-abc0-e200048a7b98
Content-Type: application/json

--- request body ---
{"handle":"qa-58f460beb209","displayName":"QA 58f460beb209","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-73a92e59-dff6-4a9f-abc0-e200048a7b98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 8
Location: /v1/accounts/qa-58f460beb209
X-Served-Region: eu
Content-Length: 181

{"id":"acc_80eb3e01-bb30-4be7-be65-8468f7ce552b","handle":"qa-58f460beb209","displayName":"QA 58f460beb209","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.739434584Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-33cc5b93-f178-4735-a4e0-ab9290286e02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33cc5b93-f178-4735-a4e0-ab9290286e02
Content-Type: application/json

--- request body ---
{"handle":"qa-3c8afe22ce3b","password":"****"}

--- response: 200 in 58 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-33cc5b93-f178-4735-a4e0-ab9290286e02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f39cc6a2-93f7-41db-a29c-723b7aefbf93"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-994bd147-4954-4a63-9996-159e6439797d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-994bd147-4954-4a63-9996-159e6439797d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-58f460beb209","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-994bd147-4954-4a63-9996-159e6439797d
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
Location: /v1/conversations/cnv_f24bbab8-ee21-4149-a8ea-822ab1062f15
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f24bbab8-ee21-4149-a8ea-822ab1062f15","subject":"Error contract","status":"open","region":"eu","participants":["qa-3c8afe22ce3b","qa-58f460beb209"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.851909496Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f24bbab8-ee21-4149-a8ea-822ab1062f15/messages
correlation: qa-88630b5a-a589-46d8-8c88-737eb94e6811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88630b5a-a589-46d8-8c88-737eb94e6811
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88630b5a-a589-46d8-8c88-737eb94e6811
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_f24bbab8-ee21-4149-a8ea-822ab1062f15/messages","correlationId":"qa-88630b5a-a589-46d8-8c88-737eb94e6811"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-862c70e7-e1a6-4767-a2b9-af5bd0e229fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-862c70e7-e1a6-4767-a2b9-af5bd0e229fd
Content-Type: application/json

--- request body ---
{"handle":"qa-58f460beb209","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-862c70e7-e1a6-4767-a2b9-af5bd0e229fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_80eb3e01-bb30-4be7-be65-8468f7ce552b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52eccbf8-eeb2-4033-b56a-543eacb6f30c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52eccbf8-eeb2-4033-b56a-543eacb6f30c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52eccbf8-eeb2-4033-b56a-543eacb6f30c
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
correlation: qa-291ca726-9813-487e-8ae2-1f6bac7272eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-291ca726-9813-487e-8ae2-1f6bac7272eb
Content-Type: application/json

--- request body ---
{"handle":"qa-58f460beb209","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-291ca726-9813-487e-8ae2-1f6bac7272eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-291ca726-9813-487e-8ae2-1f6bac7272eb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cd2c5336-0e41-4c90-948e-27351337841e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd2c5336-0e41-4c90-948e-27351337841e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cd2c5336-0e41-4c90-948e-27351337841e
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
correlation: qa-8a2c4902-d79a-47e6-a4e1-5d4461719338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a2c4902-d79a-47e6-a4e1-5d4461719338
Content-Type: application/json

--- request body ---
{"handle":"qa-3c8afe22ce3b","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a2c4902-d79a-47e6-a4e1-5d4461719338
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a2c4902-d79a-47e6-a4e1-5d4461719338"}
```
