# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-c60ed0ac-7057-40d1-9d2b-8a54205355fd` |
| 2 | `POST /v1/accounts` | 201 | 60 | `qa-6c70362f-3ec9-4bdd-95d0-976cb93e0afa` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-80fb7040-abcd-4171-a323-a72dbd6028d1` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-303008d2-e2bc-48fc-904c-7fd7f9537c3c` |
| 5 | `PATCH /v1/accounts/me` | 400 | 35 | `qa-4eab4040-4a04-4e6e-9d83-ff21a5beca0c` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-b109b9b7-3725-4490-a059-680a3c301166` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-88ecbc62-683a-4655-9ce7-331971ce2f28` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-dce0ebfd-8054-4d48-8e34-62e00fdbd24c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-30095abc-e66c-4faf-a6de-038cdf3a8bc1` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-8e31d618-7e29-4ffd-9190-a43194499749` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c60ed0ac-7057-40d1-9d2b-8a54205355fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c60ed0ac-7057-40d1-9d2b-8a54205355fd
Content-Type: application/json

--- request body ---
{"handle":"qa-7c5f07394364","displayName":"QA 7c5f07394364","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c60ed0ac-7057-40d1-9d2b-8a54205355fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 9
Location: /v1/accounts/qa-7c5f07394364
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1dc41ed5-483d-4e67-90ff-2e7704687125","handle":"qa-7c5f07394364","displayName":"QA 7c5f07394364","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.072005369Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6c70362f-3ec9-4bdd-95d0-976cb93e0afa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c70362f-3ec9-4bdd-95d0-976cb93e0afa
Content-Type: application/json

--- request body ---
{"handle":"qa-29d0b2d943d6","displayName":"QA 29d0b2d943d6","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c70362f-3ec9-4bdd-95d0-976cb93e0afa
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
Location: /v1/accounts/qa-29d0b2d943d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e9ccc82-0777-4f58-948e-b36ebdc648f4","handle":"qa-29d0b2d943d6","displayName":"QA 29d0b2d943d6","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.148901627Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-80fb7040-abcd-4171-a323-a72dbd6028d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80fb7040-abcd-4171-a323-a72dbd6028d1
Content-Type: application/json

--- request body ---
{"handle":"qa-7c5f07394364","password":"****"}

--- response: 200 in 48 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-80fb7040-abcd-4171-a323-a72dbd6028d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1dc41ed5-483d-4e67-90ff-2e7704687125"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-303008d2-e2bc-48fc-904c-7fd7f9537c3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-303008d2-e2bc-48fc-904c-7fd7f9537c3c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-29d0b2d943d6","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-303008d2-e2bc-48fc-904c-7fd7f9537c3c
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
Location: /v1/conversations/cnv_95304623-2044-4103-8a4b-eaf1dbfed637
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_95304623-2044-4103-8a4b-eaf1dbfed637","subject":"Error contract","status":"open","region":"eu","participants":["qa-7c5f07394364","qa-29d0b2d943d6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.251856109Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-4eab4040-4a04-4e6e-9d83-ff21a5beca0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eab4040-4a04-4e6e-9d83-ff21a5beca0c
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4eab4040-4a04-4e6e-9d83-ff21a5beca0c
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-4eab4040-4a04-4e6e-9d83-ff21a5beca0c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b109b9b7-3725-4490-a059-680a3c301166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b109b9b7-3725-4490-a059-680a3c301166
Content-Type: application/json

--- request body ---
{"handle":"qa-29d0b2d943d6","password":"****"}

--- response: 200 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b109b9b7-3725-4490-a059-680a3c301166
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e9ccc82-0777-4f58-948e-b36ebdc648f4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-88ecbc62-683a-4655-9ce7-331971ce2f28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88ecbc62-683a-4655-9ce7-331971ce2f28
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-88ecbc62-683a-4655-9ce7-331971ce2f28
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
correlation: qa-dce0ebfd-8054-4d48-8e34-62e00fdbd24c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dce0ebfd-8054-4d48-8e34-62e00fdbd24c
Content-Type: application/json

--- request body ---
{"handle":"qa-29d0b2d943d6","password":"****"}

--- response: 401 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dce0ebfd-8054-4d48-8e34-62e00fdbd24c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dce0ebfd-8054-4d48-8e34-62e00fdbd24c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30095abc-e66c-4faf-a6de-038cdf3a8bc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30095abc-e66c-4faf-a6de-038cdf3a8bc1
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30095abc-e66c-4faf-a6de-038cdf3a8bc1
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
correlation: qa-8e31d618-7e29-4ffd-9190-a43194499749

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e31d618-7e29-4ffd-9190-a43194499749
Content-Type: application/json

--- request body ---
{"handle":"qa-7c5f07394364","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e31d618-7e29-4ffd-9190-a43194499749
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e31d618-7e29-4ffd-9190-a43194499749"}
```
