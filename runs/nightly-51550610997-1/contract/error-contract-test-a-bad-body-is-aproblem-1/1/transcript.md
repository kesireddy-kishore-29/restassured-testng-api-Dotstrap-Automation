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
| 1 | `POST /v1/accounts` | 201 | 469 | `qa-a1ac4031-6232-43bf-8597-976caa26bb90` |
| 2 | `POST /v1/accounts` | 201 | 72 | `qa-c6bd72ed-a181-4fdf-929c-303d855f29ed` |
| 3 | `POST /v1/auth/token` | 200 | 72 | `qa-87543caf-f9bd-4969-b590-6a716a547fed` |
| 4 | `POST /v1/conversations` | 201 | 73 | `qa-d86648c5-6a1f-47b1-9dde-127afc60c732` |
| 5 | `POST /v1/auth/token` | 415 | 48 | `qa-103f522c-295d-4b16-aaba-bd5fd4683fea` |
| 6 | `POST /v1/auth/token` | 200 | 71 | `qa-95e519c3-19a5-48b4-88d2-554ca68cdd64` |
| 7 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-a2b67108-c758-48ab-903e-2bd23aa34fab` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-d9eaa916-98db-454d-9e5d-59c78d8ed003` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-91d6056c-8f38-47f2-8a9f-ca76b8cd87d7` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-5423a37b-e336-4f42-8c09-37ff23839e1f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a1ac4031-6232-43bf-8597-976caa26bb90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1ac4031-6232-43bf-8597-976caa26bb90
Content-Type: application/json

--- request body ---
{"handle":"qa-63ebcc0f851b","displayName":"QA 63ebcc0f851b","password":"****","region":"eu"}

--- response: 201 in 469 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1ac4031-6232-43bf-8597-976caa26bb90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-63ebcc0f851b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cac85f81-865b-4e0a-a568-5240a346d43d","handle":"qa-63ebcc0f851b","displayName":"QA 63ebcc0f851b","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.393383070Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c6bd72ed-a181-4fdf-929c-303d855f29ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6bd72ed-a181-4fdf-929c-303d855f29ed
Content-Type: application/json

--- request body ---
{"handle":"qa-c6bd7c36f5a4","displayName":"QA c6bd7c36f5a4","password":"****","region":"eu"}

--- response: 201 in 72 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6bd72ed-a181-4fdf-929c-303d855f29ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-c6bd7c36f5a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4e8f5db-5718-47d7-84f6-5e4366360e2f","handle":"qa-c6bd7c36f5a4","displayName":"QA c6bd7c36f5a4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.881107846Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-87543caf-f9bd-4969-b590-6a716a547fed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87543caf-f9bd-4969-b590-6a716a547fed
Content-Type: application/json

--- request body ---
{"handle":"qa-63ebcc0f851b","password":"****"}

--- response: 200 in 72 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-87543caf-f9bd-4969-b590-6a716a547fed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cac85f81-865b-4e0a-a568-5240a346d43d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d86648c5-6a1f-47b1-9dde-127afc60c732

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d86648c5-6a1f-47b1-9dde-127afc60c732
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c6bd7c36f5a4","subject":"Error contract","message":"Hi"}

--- response: 201 in 73 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d86648c5-6a1f-47b1-9dde-127afc60c732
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
Location: /v1/conversations/cnv_2a7caebe-5e52-418f-b7e9-2e7ed493f190
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2a7caebe-5e52-418f-b7e9-2e7ed493f190","subject":"Error contract","status":"open","region":"eu","participants":["qa-63ebcc0f851b","qa-c6bd7c36f5a4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.094689182Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-103f522c-295d-4b16-aaba-bd5fd4683fea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-103f522c-295d-4b16-aaba-bd5fd4683fea
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 48 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-103f522c-295d-4b16-aaba-bd5fd4683fea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-103f522c-295d-4b16-aaba-bd5fd4683fea"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-95e519c3-19a5-48b4-88d2-554ca68cdd64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95e519c3-19a5-48b4-88d2-554ca68cdd64
Content-Type: application/json

--- request body ---
{"handle":"qa-c6bd7c36f5a4","password":"****"}

--- response: 200 in 71 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-95e519c3-19a5-48b4-88d2-554ca68cdd64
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4e8f5db-5718-47d7-84f6-5e4366360e2f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2b67108-c758-48ab-903e-2bd23aa34fab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2b67108-c758-48ab-903e-2bd23aa34fab
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2b67108-c758-48ab-903e-2bd23aa34fab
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
correlation: qa-d9eaa916-98db-454d-9e5d-59c78d8ed003

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9eaa916-98db-454d-9e5d-59c78d8ed003
Content-Type: application/json

--- request body ---
{"handle":"qa-c6bd7c36f5a4","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d9eaa916-98db-454d-9e5d-59c78d8ed003
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d9eaa916-98db-454d-9e5d-59c78d8ed003"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-91d6056c-8f38-47f2-8a9f-ca76b8cd87d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91d6056c-8f38-47f2-8a9f-ca76b8cd87d7
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-91d6056c-8f38-47f2-8a9f-ca76b8cd87d7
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
correlation: qa-5423a37b-e336-4f42-8c09-37ff23839e1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5423a37b-e336-4f42-8c09-37ff23839e1f
Content-Type: application/json

--- request body ---
{"handle":"qa-63ebcc0f851b","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5423a37b-e336-4f42-8c09-37ff23839e1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5423a37b-e336-4f42-8c09-37ff23839e1f"}
```
