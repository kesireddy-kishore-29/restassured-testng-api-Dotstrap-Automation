# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-1c19ce45-3179-487c-8071-12b06ce437e1` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-f1791a71-5eeb-4a48-8af0-4c9e454d37f8` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-f33e6aa7-c33e-4bfd-971f-95deb72029fd` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-058fc8a5-8e02-4387-b637-8a242cafcca0` |
| 5 | `PATCH /v1/accounts/me` | 415 | 14 | `qa-ec40ee99-88eb-4386-8fa1-416d5b1121a3` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-18a99049-0021-426b-bb7e-d4ad9b89cfcb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-6b441272-2fa8-4df4-ad5c-d4948b57b102` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-e94774d9-7e89-4a13-a701-b45c8a11ef3f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-1fef9987-6c72-4f15-bced-f3e747deed9a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-8ab8f61c-c76e-4718-b909-c6d38a011e92` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1c19ce45-3179-487c-8071-12b06ce437e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c19ce45-3179-487c-8071-12b06ce437e1
Content-Type: application/json

--- request body ---
{"handle":"qa-158fec373762","displayName":"QA 158fec373762","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c19ce45-3179-487c-8071-12b06ce437e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 9
Location: /v1/accounts/qa-158fec373762
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a4d221f-94ca-4059-b5a1-a1f9950f5783","handle":"qa-158fec373762","displayName":"QA 158fec373762","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.016811876Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f1791a71-5eeb-4a48-8af0-4c9e454d37f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1791a71-5eeb-4a48-8af0-4c9e454d37f8
Content-Type: application/json

--- request body ---
{"handle":"qa-a44887a95922","displayName":"QA a44887a95922","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1791a71-5eeb-4a48-8af0-4c9e454d37f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 9
Location: /v1/accounts/qa-a44887a95922
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73b706b3-d4df-45d9-b47b-84bcc2b8e068","handle":"qa-a44887a95922","displayName":"QA a44887a95922","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.093951966Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f33e6aa7-c33e-4bfd-971f-95deb72029fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f33e6aa7-c33e-4bfd-971f-95deb72029fd
Content-Type: application/json

--- request body ---
{"handle":"qa-158fec373762","password":"****"}

--- response: 200 in 53 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f33e6aa7-c33e-4bfd-971f-95deb72029fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a4d221f-94ca-4059-b5a1-a1f9950f5783"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-058fc8a5-8e02-4387-b637-8a242cafcca0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-058fc8a5-8e02-4387-b637-8a242cafcca0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a44887a95922","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-058fc8a5-8e02-4387-b637-8a242cafcca0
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
Location: /v1/conversations/cnv_4a1c2e41-6e3c-4501-83d4-5836fec0946b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4a1c2e41-6e3c-4501-83d4-5836fec0946b","subject":"Error contract","status":"open","region":"eu","participants":["qa-158fec373762","qa-a44887a95922"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.192449266Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ec40ee99-88eb-4386-8fa1-416d5b1121a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec40ee99-88eb-4386-8fa1-416d5b1121a3
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec40ee99-88eb-4386-8fa1-416d5b1121a3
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-ec40ee99-88eb-4386-8fa1-416d5b1121a3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-18a99049-0021-426b-bb7e-d4ad9b89cfcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18a99049-0021-426b-bb7e-d4ad9b89cfcb
Content-Type: application/json

--- request body ---
{"handle":"qa-a44887a95922","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-18a99049-0021-426b-bb7e-d4ad9b89cfcb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73b706b3-d4df-45d9-b47b-84bcc2b8e068"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b441272-2fa8-4df4-ad5c-d4948b57b102

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b441272-2fa8-4df4-ad5c-d4948b57b102
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b441272-2fa8-4df4-ad5c-d4948b57b102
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
correlation: qa-e94774d9-7e89-4a13-a701-b45c8a11ef3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e94774d9-7e89-4a13-a701-b45c8a11ef3f
Content-Type: application/json

--- request body ---
{"handle":"qa-a44887a95922","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e94774d9-7e89-4a13-a701-b45c8a11ef3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e94774d9-7e89-4a13-a701-b45c8a11ef3f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1fef9987-6c72-4f15-bced-f3e747deed9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fef9987-6c72-4f15-bced-f3e747deed9a
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1fef9987-6c72-4f15-bced-f3e747deed9a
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
correlation: qa-8ab8f61c-c76e-4718-b909-c6d38a011e92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ab8f61c-c76e-4718-b909-c6d38a011e92
Content-Type: application/json

--- request body ---
{"handle":"qa-158fec373762","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ab8f61c-c76e-4718-b909-c6d38a011e92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ab8f61c-c76e-4718-b909-c6d38a011e92"}
```
