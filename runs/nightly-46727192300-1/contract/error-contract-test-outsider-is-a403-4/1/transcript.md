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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-9a7c63d4-3371-49f6-9e89-d7376b56be9c` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-5d605b27-4769-4006-a707-1c1ee498f68d` |
| 3 | `POST /v1/accounts` | 201 | 39 | `qa-a3907039-a879-46ae-beab-5f4856ad127f` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-0d17b828-3e4b-47f3-9402-3653c7a7c241` |
| 5 | `POST /v1/conversations` | 201 | 60 | `qa-56e63be4-b4fb-479f-93a8-c1c5067cb2b7` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-939692d2-fafd-4db0-955b-55fb56080b35` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 18 | `qa-20a7383e-9da9-4760-b20a-9c125e7e8103` |
| 8 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-d462ecc7-ef01-44b7-a3fc-b0005171a14e` |
| 9 | `POST /v1/auth/token` | 401 | 22 | `qa-80e5e934-de21-478f-83b2-61a07ab1045c` |
| 10 | `POST /v1/auth/token` | 200 | 33 | `qa-7ee0ec5c-119c-4366-a55c-cace3c320f8b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-43195da3-e988-407b-bf6b-f457b8665816` |
| 12 | `POST /v1/auth/token` | 401 | 13 | `qa-01d727b4-01c7-4e3b-a29d-1ec0615a367a` |
| 13 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-a2a0f446-1a56-4e4b-8c1b-e888d6f07a8b` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-f2f678f8-8d22-42fa-8752-867c77c5b06b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9a7c63d4-3371-49f6-9e89-d7376b56be9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a7c63d4-3371-49f6-9e89-d7376b56be9c
Content-Type: application/json

--- request body ---
{"handle":"qa-807712a41a8f","displayName":"QA 807712a41a8f","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a7c63d4-3371-49f6-9e89-d7376b56be9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 7
Location: /v1/accounts/qa-807712a41a8f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bcfec989-66d8-435b-800c-acf768237cdb","handle":"qa-807712a41a8f","displayName":"QA 807712a41a8f","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.888847575Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5d605b27-4769-4006-a707-1c1ee498f68d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d605b27-4769-4006-a707-1c1ee498f68d
Content-Type: application/json

--- request body ---
{"handle":"qa-2ff488436eca","displayName":"QA 2ff488436eca","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d605b27-4769-4006-a707-1c1ee498f68d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 7
Location: /v1/accounts/qa-2ff488436eca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1dfe8c10-d0aa-4097-89f1-d5d96eb50a05","handle":"qa-2ff488436eca","displayName":"QA 2ff488436eca","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.913408102Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-a3907039-a879-46ae-beab-5f4856ad127f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3907039-a879-46ae-beab-5f4856ad127f
Content-Type: application/json

--- request body ---
{"handle":"qa-0080d34d7866","displayName":"QA 0080d34d7866","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3907039-a879-46ae-beab-5f4856ad127f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 7
Location: /v1/accounts/qa-0080d34d7866
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4903951f-7f98-406d-9836-26faad8e32cc","handle":"qa-0080d34d7866","displayName":"QA 0080d34d7866","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.995785919Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-0d17b828-3e4b-47f3-9402-3653c7a7c241

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d17b828-3e4b-47f3-9402-3653c7a7c241
Content-Type: application/json

--- request body ---
{"handle":"qa-807712a41a8f","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d17b828-3e4b-47f3-9402-3653c7a7c241
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bcfec989-66d8-435b-800c-acf768237cdb"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-56e63be4-b4fb-479f-93a8-c1c5067cb2b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56e63be4-b4fb-479f-93a8-c1c5067cb2b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2ff488436eca","subject":"Error contract","message":"Hi"}

--- response: 201 in 60 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-56e63be4-b4fb-479f-93a8-c1c5067cb2b7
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
Location: /v1/conversations/cnv_c3bb3e3b-0040-4b7d-921a-4e3c9dea0c0a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c3bb3e3b-0040-4b7d-921a-4e3c9dea0c0a","subject":"Error contract","status":"open","region":"eu","participants":["qa-807712a41a8f","qa-2ff488436eca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.133563708Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-939692d2-fafd-4db0-955b-55fb56080b35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-939692d2-fafd-4db0-955b-55fb56080b35
Content-Type: application/json

--- request body ---
{"handle":"qa-0080d34d7866","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-939692d2-fafd-4db0-955b-55fb56080b35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4903951f-7f98-406d-9836-26faad8e32cc"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_c3bb3e3b-0040-4b7d-921a-4e3c9dea0c0a/close
correlation: qa-20a7383e-9da9-4760-b20a-9c125e7e8103

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20a7383e-9da9-4760-b20a-9c125e7e8103
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20a7383e-9da9-4760-b20a-9c125e7e8103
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c3bb3e3b-0040-4b7d-921a-4e3c9dea0c0a/close","correlationId":"qa-20a7383e-9da9-4760-b20a-9c125e7e8103"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d462ecc7-ef01-44b7-a3fc-b0005171a14e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d462ecc7-ef01-44b7-a3fc-b0005171a14e
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d462ecc7-ef01-44b7-a3fc-b0005171a14e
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
correlation: qa-80e5e934-de21-478f-83b2-61a07ab1045c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80e5e934-de21-478f-83b2-61a07ab1045c
Content-Type: application/json

--- request body ---
{"handle":"qa-0080d34d7866","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80e5e934-de21-478f-83b2-61a07ab1045c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80e5e934-de21-478f-83b2-61a07ab1045c"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7ee0ec5c-119c-4366-a55c-cace3c320f8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ee0ec5c-119c-4366-a55c-cace3c320f8b
Content-Type: application/json

--- request body ---
{"handle":"qa-2ff488436eca","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ee0ec5c-119c-4366-a55c-cace3c320f8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1dfe8c10-d0aa-4097-89f1-d5d96eb50a05"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-43195da3-e988-407b-bf6b-f457b8665816

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43195da3-e988-407b-bf6b-f457b8665816
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-43195da3-e988-407b-bf6b-f457b8665816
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
correlation: qa-01d727b4-01c7-4e3b-a29d-1ec0615a367a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01d727b4-01c7-4e3b-a29d-1ec0615a367a
Content-Type: application/json

--- request body ---
{"handle":"qa-2ff488436eca","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01d727b4-01c7-4e3b-a29d-1ec0615a367a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-01d727b4-01c7-4e3b-a29d-1ec0615a367a"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2a0f446-1a56-4e4b-8c1b-e888d6f07a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2a0f446-1a56-4e4b-8c1b-e888d6f07a8b
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2a0f446-1a56-4e4b-8c1b-e888d6f07a8b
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
correlation: qa-f2f678f8-8d22-42fa-8752-867c77c5b06b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2f678f8-8d22-42fa-8752-867c77c5b06b
Content-Type: application/json

--- request body ---
{"handle":"qa-807712a41a8f","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2f678f8-8d22-42fa-8752-867c77c5b06b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2f678f8-8d22-42fa-8752-867c77c5b06b"}
```
