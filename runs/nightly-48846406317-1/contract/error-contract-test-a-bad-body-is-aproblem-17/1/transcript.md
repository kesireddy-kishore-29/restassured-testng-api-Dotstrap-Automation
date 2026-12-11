# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-f78e37a1-9ce3-48c9-aca4-1092d22708a5` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-86e7c439-16ea-4b51-adf3-7342274ac8d0` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-eecba1a6-9a87-4f26-b01a-099c0d2f81b5` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-cb1b5421-5068-49e1-b8e9-f7997cd646eb` |
| 5 | `POST /v1/credits/purchases` | 422 | 8 | `qa-5b40f9a6-3b7e-486b-80e1-c85ebac01998` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-c5b749a7-256f-4444-bc73-6c974c8920f1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d6e47502-42b7-4ea0-8716-61e4ca1b054d` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-b055634c-537d-4ed5-b56d-3ff06b4845d9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-d3797ea2-d1f6-4ef6-8cc3-5f06db3f6aaf` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-476bbdc5-73f1-4b0c-8894-a7353a9dcd79` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f78e37a1-9ce3-48c9-aca4-1092d22708a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f78e37a1-9ce3-48c9-aca4-1092d22708a5
Content-Type: application/json

--- request body ---
{"handle":"qa-6792b3440ddd","displayName":"QA 6792b3440ddd","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f78e37a1-9ce3-48c9-aca4-1092d22708a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Location: /v1/accounts/qa-6792b3440ddd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fbb14f26-428c-4565-8182-f31f2ae02438","handle":"qa-6792b3440ddd","displayName":"QA 6792b3440ddd","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.161773235Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-86e7c439-16ea-4b51-adf3-7342274ac8d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86e7c439-16ea-4b51-adf3-7342274ac8d0
Content-Type: application/json

--- request body ---
{"handle":"qa-7eccc816d6d2","displayName":"QA 7eccc816d6d2","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-86e7c439-16ea-4b51-adf3-7342274ac8d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Location: /v1/accounts/qa-7eccc816d6d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aeae1a92-3640-4be5-b0e3-39b0f0989347","handle":"qa-7eccc816d6d2","displayName":"QA 7eccc816d6d2","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.188430034Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eecba1a6-9a87-4f26-b01a-099c0d2f81b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eecba1a6-9a87-4f26-b01a-099c0d2f81b5
Content-Type: application/json

--- request body ---
{"handle":"qa-6792b3440ddd","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-eecba1a6-9a87-4f26-b01a-099c0d2f81b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fbb14f26-428c-4565-8182-f31f2ae02438"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cb1b5421-5068-49e1-b8e9-f7997cd646eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb1b5421-5068-49e1-b8e9-f7997cd646eb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7eccc816d6d2","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb1b5421-5068-49e1-b8e9-f7997cd646eb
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
Location: /v1/conversations/cnv_2b8b1fb7-74d8-4380-9860-355ecdabf3d1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2b8b1fb7-74d8-4380-9860-355ecdabf3d1","subject":"Error contract","status":"open","region":"eu","participants":["qa-6792b3440ddd","qa-7eccc816d6d2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:19.235268198Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5b40f9a6-3b7e-486b-80e1-c85ebac01998

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e1df9f14de424f289d11e0ab2bb576c6
X-Correlation-Id: qa-5b40f9a6-3b7e-486b-80e1-c85ebac01998
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b40f9a6-3b7e-486b-80e1-c85ebac01998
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-5b40f9a6-3b7e-486b-80e1-c85ebac01998","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c5b749a7-256f-4444-bc73-6c974c8920f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5b749a7-256f-4444-bc73-6c974c8920f1
Content-Type: application/json

--- request body ---
{"handle":"qa-7eccc816d6d2","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5b749a7-256f-4444-bc73-6c974c8920f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aeae1a92-3640-4be5-b0e3-39b0f0989347"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6e47502-42b7-4ea0-8716-61e4ca1b054d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6e47502-42b7-4ea0-8716-61e4ca1b054d
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6e47502-42b7-4ea0-8716-61e4ca1b054d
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
correlation: qa-b055634c-537d-4ed5-b56d-3ff06b4845d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b055634c-537d-4ed5-b56d-3ff06b4845d9
Content-Type: application/json

--- request body ---
{"handle":"qa-7eccc816d6d2","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b055634c-537d-4ed5-b56d-3ff06b4845d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b055634c-537d-4ed5-b56d-3ff06b4845d9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d3797ea2-d1f6-4ef6-8cc3-5f06db3f6aaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3797ea2-d1f6-4ef6-8cc3-5f06db3f6aaf
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d3797ea2-d1f6-4ef6-8cc3-5f06db3f6aaf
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
correlation: qa-476bbdc5-73f1-4b0c-8894-a7353a9dcd79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-476bbdc5-73f1-4b0c-8894-a7353a9dcd79
Content-Type: application/json

--- request body ---
{"handle":"qa-6792b3440ddd","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-476bbdc5-73f1-4b0c-8894-a7353a9dcd79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-476bbdc5-73f1-4b0c-8894-a7353a9dcd79"}
```
