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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-b8f01740-76ba-4106-830e-bc17f8eb0dc8` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-7968fae0-51f7-4380-928d-16ac0d0b85be` |
| 3 | `POST /v1/auth/token` | 200 | 66 | `qa-a9d253df-f4e5-4c5a-8ee1-e62a0bdd951c` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-6901688e-b1fb-4255-a4a4-870cb994fbc0` |
| 5 | `PATCH /v1/accounts/me` | 415 | 24 | `qa-6ca2cc64-3a07-408f-9f2c-3f1757b52856` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-658c6eb0-d56f-447b-afe2-9363aa94a59d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d0680cb2-3da4-4127-bf6c-eab385c8f82c` |
| 8 | `POST /v1/auth/token` | 401 | 39 | `qa-69824bb6-3ea2-4331-9d23-2cd53ef28e66` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-716a4a86-e9db-476e-98c7-7d72dc58cdaa` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-58746288-f8ae-45f5-abe3-e360e21b9e54` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b8f01740-76ba-4106-830e-bc17f8eb0dc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8f01740-76ba-4106-830e-bc17f8eb0dc8
Content-Type: application/json

--- request body ---
{"handle":"qa-e73a1aca4e0f","displayName":"QA e73a1aca4e0f","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8f01740-76ba-4106-830e-bc17f8eb0dc8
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
Location: /v1/accounts/qa-e73a1aca4e0f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a95211fc-9a3b-4405-add1-4b66bb082be5","handle":"qa-e73a1aca4e0f","displayName":"QA e73a1aca4e0f","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.220965251Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7968fae0-51f7-4380-928d-16ac0d0b85be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7968fae0-51f7-4380-928d-16ac0d0b85be
Content-Type: application/json

--- request body ---
{"handle":"qa-20c636196cff","displayName":"QA 20c636196cff","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7968fae0-51f7-4380-928d-16ac0d0b85be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Location: /v1/accounts/qa-20c636196cff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c8e75c43-45e7-4fe1-b3b3-ee58c9a91e64","handle":"qa-20c636196cff","displayName":"QA 20c636196cff","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.305158872Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a9d253df-f4e5-4c5a-8ee1-e62a0bdd951c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9d253df-f4e5-4c5a-8ee1-e62a0bdd951c
Content-Type: application/json

--- request body ---
{"handle":"qa-e73a1aca4e0f","password":"****"}

--- response: 200 in 66 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9d253df-f4e5-4c5a-8ee1-e62a0bdd951c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a95211fc-9a3b-4405-add1-4b66bb082be5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6901688e-b1fb-4255-a4a4-870cb994fbc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6901688e-b1fb-4255-a4a4-870cb994fbc0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-20c636196cff","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6901688e-b1fb-4255-a4a4-870cb994fbc0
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
Location: /v1/conversations/cnv_f5e1b6e9-3ca0-4127-80a7-fac63b83497d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f5e1b6e9-3ca0-4127-80a7-fac63b83497d","subject":"Error contract","status":"open","region":"eu","participants":["qa-e73a1aca4e0f","qa-20c636196cff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.440905830Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-6ca2cc64-3a07-408f-9f2c-3f1757b52856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ca2cc64-3a07-408f-9f2c-3f1757b52856
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ca2cc64-3a07-408f-9f2c-3f1757b52856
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-6ca2cc64-3a07-408f-9f2c-3f1757b52856"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-658c6eb0-d56f-447b-afe2-9363aa94a59d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-658c6eb0-d56f-447b-afe2-9363aa94a59d
Content-Type: application/json

--- request body ---
{"handle":"qa-20c636196cff","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-658c6eb0-d56f-447b-afe2-9363aa94a59d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c8e75c43-45e7-4fe1-b3b3-ee58c9a91e64"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d0680cb2-3da4-4127-bf6c-eab385c8f82c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0680cb2-3da4-4127-bf6c-eab385c8f82c
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d0680cb2-3da4-4127-bf6c-eab385c8f82c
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
correlation: qa-69824bb6-3ea2-4331-9d23-2cd53ef28e66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69824bb6-3ea2-4331-9d23-2cd53ef28e66
Content-Type: application/json

--- request body ---
{"handle":"qa-20c636196cff","password":"****"}

--- response: 401 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69824bb6-3ea2-4331-9d23-2cd53ef28e66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69824bb6-3ea2-4331-9d23-2cd53ef28e66"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-716a4a86-e9db-476e-98c7-7d72dc58cdaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-716a4a86-e9db-476e-98c7-7d72dc58cdaa
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-716a4a86-e9db-476e-98c7-7d72dc58cdaa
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
correlation: qa-58746288-f8ae-45f5-abe3-e360e21b9e54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58746288-f8ae-45f5-abe3-e360e21b9e54
Content-Type: application/json

--- request body ---
{"handle":"qa-e73a1aca4e0f","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58746288-f8ae-45f5-abe3-e360e21b9e54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-58746288-f8ae-45f5-abe3-e360e21b9e54"}
```
