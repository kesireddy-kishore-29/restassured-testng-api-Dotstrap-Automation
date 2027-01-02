# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-c9c5888b-e2de-467d-a2ac-978814a7cc68` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-cb245441-5eda-4443-b714-d885b9e43498` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-0885489f-eea3-4cba-ae84-d4395588c024` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-df8565e6-d4ff-49a5-a9f0-d96687e5dee9` |
| 5 | `PATCH /v1/accounts/me` | 422 | 21 | `qa-7b38bf22-0b3e-46f7-8982-95447f964d78` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-67c6d322-e2f1-4182-babf-bb3f092f5ceb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-71265151-5aec-4c9d-a649-51f8dfb3331f` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-471bcc92-70eb-4a16-be59-8941034363d2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-fe86e37b-7b36-4542-8398-e79aae16800d` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-6e5a299e-aaca-40f9-b4ff-84a46f09af28` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c9c5888b-e2de-467d-a2ac-978814a7cc68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9c5888b-e2de-467d-a2ac-978814a7cc68
Content-Type: application/json

--- request body ---
{"handle":"qa-3d99d64403b3","displayName":"QA 3d99d64403b3","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9c5888b-e2de-467d-a2ac-978814a7cc68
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
Location: /v1/accounts/qa-3d99d64403b3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_abb31415-8c9d-4e07-8e8c-183a8708a5c6","handle":"qa-3d99d64403b3","displayName":"QA 3d99d64403b3","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.150338562Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cb245441-5eda-4443-b714-d885b9e43498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb245441-5eda-4443-b714-d885b9e43498
Content-Type: application/json

--- request body ---
{"handle":"qa-b6968326f593","displayName":"QA b6968326f593","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb245441-5eda-4443-b714-d885b9e43498
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Location: /v1/accounts/qa-b6968326f593
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3c628b0-0df7-47aa-9af1-97b16279a5ae","handle":"qa-b6968326f593","displayName":"QA b6968326f593","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.209134272Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0885489f-eea3-4cba-ae84-d4395588c024

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0885489f-eea3-4cba-ae84-d4395588c024
Content-Type: application/json

--- request body ---
{"handle":"qa-3d99d64403b3","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0885489f-eea3-4cba-ae84-d4395588c024
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb31415-8c9d-4e07-8e8c-183a8708a5c6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-df8565e6-d4ff-49a5-a9f0-d96687e5dee9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df8565e6-d4ff-49a5-a9f0-d96687e5dee9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b6968326f593","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-df8565e6-d4ff-49a5-a9f0-d96687e5dee9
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
Location: /v1/conversations/cnv_8fce7f2a-303b-4d86-8889-77b78609144e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8fce7f2a-303b-4d86-8889-77b78609144e","subject":"Error contract","status":"open","region":"eu","participants":["qa-3d99d64403b3","qa-b6968326f593"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.270519676Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-7b38bf22-0b3e-46f7-8982-95447f964d78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b38bf22-0b3e-46f7-8982-95447f964d78
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b38bf22-0b3e-46f7-8982-95447f964d78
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-7b38bf22-0b3e-46f7-8982-95447f964d78","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-67c6d322-e2f1-4182-babf-bb3f092f5ceb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67c6d322-e2f1-4182-babf-bb3f092f5ceb
Content-Type: application/json

--- request body ---
{"handle":"qa-b6968326f593","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-67c6d322-e2f1-4182-babf-bb3f092f5ceb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3c628b0-0df7-47aa-9af1-97b16279a5ae"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-71265151-5aec-4c9d-a649-51f8dfb3331f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71265151-5aec-4c9d-a649-51f8dfb3331f
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-71265151-5aec-4c9d-a649-51f8dfb3331f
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
correlation: qa-471bcc92-70eb-4a16-be59-8941034363d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-471bcc92-70eb-4a16-be59-8941034363d2
Content-Type: application/json

--- request body ---
{"handle":"qa-b6968326f593","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-471bcc92-70eb-4a16-be59-8941034363d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-471bcc92-70eb-4a16-be59-8941034363d2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fe86e37b-7b36-4542-8398-e79aae16800d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe86e37b-7b36-4542-8398-e79aae16800d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fe86e37b-7b36-4542-8398-e79aae16800d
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
correlation: qa-6e5a299e-aaca-40f9-b4ff-84a46f09af28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e5a299e-aaca-40f9-b4ff-84a46f09af28
Content-Type: application/json

--- request body ---
{"handle":"qa-3d99d64403b3","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e5a299e-aaca-40f9-b4ff-84a46f09af28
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6e5a299e-aaca-40f9-b4ff-84a46f09af28"}
```
