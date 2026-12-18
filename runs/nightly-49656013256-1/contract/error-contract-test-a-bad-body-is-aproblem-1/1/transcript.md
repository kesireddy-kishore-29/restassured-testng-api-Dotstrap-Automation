# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 61 | `qa-017b9910-8df3-4347-953d-3e28e799a2bf` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-3c17edf7-b2ab-4046-adf1-293b4fc7040e` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-90262b5a-7eb6-49e3-a8c6-8ce8fe56cb95` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-1a295d5f-b59e-40fe-a5b0-07eec8e9e988` |
| 5 | `POST /v1/auth/token` | 415 | 39 | `qa-db1ea6ce-8c13-4a3d-acbe-9fb9406dcb9d` |
| 6 | `POST /v1/auth/token` | 200 | 86 | `qa-543e4beb-afe3-4091-a3ed-4262e8538d83` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-d4d8ddaa-22f2-44ad-a1bb-51464df22e0b` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-766273bf-e71b-41e0-8ce9-bafce96866eb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-73e277a9-8f14-4191-9de0-f303918f6ec5` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-9daf85a4-ed3e-474f-8730-170aba1c3112` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-017b9910-8df3-4347-953d-3e28e799a2bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-017b9910-8df3-4347-953d-3e28e799a2bf
Content-Type: application/json

--- request body ---
{"handle":"qa-1d2144a82145","displayName":"QA 1d2144a82145","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-017b9910-8df3-4347-953d-3e28e799a2bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-1d2144a82145
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c0832f25-06e4-404e-8875-ce930d716431","handle":"qa-1d2144a82145","displayName":"QA 1d2144a82145","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.833533775Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c17edf7-b2ab-4046-adf1-293b4fc7040e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c17edf7-b2ab-4046-adf1-293b4fc7040e
Content-Type: application/json

--- request body ---
{"handle":"qa-f9b404c2e714","displayName":"QA f9b404c2e714","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c17edf7-b2ab-4046-adf1-293b4fc7040e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Location: /v1/accounts/qa-f9b404c2e714
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c451161d-81fd-4462-a5c7-603e96ca497d","handle":"qa-f9b404c2e714","displayName":"QA f9b404c2e714","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.915510257Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-90262b5a-7eb6-49e3-a8c6-8ce8fe56cb95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90262b5a-7eb6-49e3-a8c6-8ce8fe56cb95
Content-Type: application/json

--- request body ---
{"handle":"qa-1d2144a82145","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-90262b5a-7eb6-49e3-a8c6-8ce8fe56cb95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c0832f25-06e4-404e-8875-ce930d716431"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1a295d5f-b59e-40fe-a5b0-07eec8e9e988

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a295d5f-b59e-40fe-a5b0-07eec8e9e988
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f9b404c2e714","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a295d5f-b59e-40fe-a5b0-07eec8e9e988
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
Location: /v1/conversations/cnv_e1f9d6a7-2183-4037-9119-24cb81c81bc7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e1f9d6a7-2183-4037-9119-24cb81c81bc7","subject":"Error contract","status":"open","region":"eu","participants":["qa-1d2144a82145","qa-f9b404c2e714"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.017131938Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-db1ea6ce-8c13-4a3d-acbe-9fb9406dcb9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db1ea6ce-8c13-4a3d-acbe-9fb9406dcb9d
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db1ea6ce-8c13-4a3d-acbe-9fb9406dcb9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-db1ea6ce-8c13-4a3d-acbe-9fb9406dcb9d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-543e4beb-afe3-4091-a3ed-4262e8538d83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-543e4beb-afe3-4091-a3ed-4262e8538d83
Content-Type: application/json

--- request body ---
{"handle":"qa-f9b404c2e714","password":"****"}

--- response: 200 in 86 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-543e4beb-afe3-4091-a3ed-4262e8538d83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c451161d-81fd-4462-a5c7-603e96ca497d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d4d8ddaa-22f2-44ad-a1bb-51464df22e0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4d8ddaa-22f2-44ad-a1bb-51464df22e0b
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d4d8ddaa-22f2-44ad-a1bb-51464df22e0b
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
correlation: qa-766273bf-e71b-41e0-8ce9-bafce96866eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-766273bf-e71b-41e0-8ce9-bafce96866eb
Content-Type: application/json

--- request body ---
{"handle":"qa-f9b404c2e714","password":"****"}

--- response: 401 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-766273bf-e71b-41e0-8ce9-bafce96866eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-766273bf-e71b-41e0-8ce9-bafce96866eb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-73e277a9-8f14-4191-9de0-f303918f6ec5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73e277a9-8f14-4191-9de0-f303918f6ec5
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-73e277a9-8f14-4191-9de0-f303918f6ec5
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9daf85a4-ed3e-474f-8730-170aba1c3112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9daf85a4-ed3e-474f-8730-170aba1c3112
Content-Type: application/json

--- request body ---
{"handle":"qa-1d2144a82145","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9daf85a4-ed3e-474f-8730-170aba1c3112
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9daf85a4-ed3e-474f-8730-170aba1c3112"}
```
