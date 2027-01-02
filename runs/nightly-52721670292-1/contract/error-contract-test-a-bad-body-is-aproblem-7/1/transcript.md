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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-bbdad51e-ab01-4f9b-a5e0-847c4f53d0bc` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-44beb3fc-f1df-4bf4-901e-80b6ec381e22` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-37b2fa46-7403-461e-8cd2-e4126300f077` |
| 4 | `POST /v1/conversations` | 201 | 40 | `qa-0a3a49ef-da4e-461a-a090-956c18e9c193` |
| 5 | `PATCH /v1/accounts/me` | 415 | 15 | `qa-11095543-5efc-4aed-be3a-09bfa342aebb` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-31169036-884a-4441-88d9-523893e5e856` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-efc43bb2-3334-4b9e-9e4b-829bf671afc2` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-7ea16f45-9c40-4c10-aae4-03ff617b584f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-dff0cfb5-cd1d-495a-a703-81f69096df81` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-f2a227e0-3d9b-4c63-840c-1800ef1943d1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bbdad51e-ab01-4f9b-a5e0-847c4f53d0bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbdad51e-ab01-4f9b-a5e0-847c4f53d0bc
Content-Type: application/json

--- request body ---
{"handle":"qa-1f1c5907e6ae","displayName":"QA 1f1c5907e6ae","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbdad51e-ab01-4f9b-a5e0-847c4f53d0bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 9
Location: /v1/accounts/qa-1f1c5907e6ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a18bb9c5-4f3c-4dcb-a0e4-46fded2cd382","handle":"qa-1f1c5907e6ae","displayName":"QA 1f1c5907e6ae","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.084742855Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-44beb3fc-f1df-4bf4-901e-80b6ec381e22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44beb3fc-f1df-4bf4-901e-80b6ec381e22
Content-Type: application/json

--- request body ---
{"handle":"qa-ff202cb350de","displayName":"QA ff202cb350de","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-44beb3fc-f1df-4bf4-901e-80b6ec381e22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 9
Location: /v1/accounts/qa-ff202cb350de
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c7852c4f-d4a4-40ef-8554-99417b6f9364","handle":"qa-ff202cb350de","displayName":"QA ff202cb350de","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.138433379Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-37b2fa46-7403-461e-8cd2-e4126300f077

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37b2fa46-7403-461e-8cd2-e4126300f077
Content-Type: application/json

--- request body ---
{"handle":"qa-1f1c5907e6ae","password":"****"}

--- response: 200 in 56 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-37b2fa46-7403-461e-8cd2-e4126300f077
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a18bb9c5-4f3c-4dcb-a0e4-46fded2cd382"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0a3a49ef-da4e-461a-a090-956c18e9c193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a3a49ef-da4e-461a-a090-956c18e9c193
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ff202cb350de","subject":"Error contract","message":"Hi"}

--- response: 201 in 40 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a3a49ef-da4e-461a-a090-956c18e9c193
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
Location: /v1/conversations/cnv_5689edbf-2c9a-4b5b-a139-679058f44332
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5689edbf-2c9a-4b5b-a139-679058f44332","subject":"Error contract","status":"open","region":"eu","participants":["qa-1f1c5907e6ae","qa-ff202cb350de"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.266357573Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-11095543-5efc-4aed-be3a-09bfa342aebb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11095543-5efc-4aed-be3a-09bfa342aebb
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11095543-5efc-4aed-be3a-09bfa342aebb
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-11095543-5efc-4aed-be3a-09bfa342aebb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-31169036-884a-4441-88d9-523893e5e856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31169036-884a-4441-88d9-523893e5e856
Content-Type: application/json

--- request body ---
{"handle":"qa-ff202cb350de","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-31169036-884a-4441-88d9-523893e5e856
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c7852c4f-d4a4-40ef-8554-99417b6f9364"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-efc43bb2-3334-4b9e-9e4b-829bf671afc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efc43bb2-3334-4b9e-9e4b-829bf671afc2
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-efc43bb2-3334-4b9e-9e4b-829bf671afc2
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
correlation: qa-7ea16f45-9c40-4c10-aae4-03ff617b584f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ea16f45-9c40-4c10-aae4-03ff617b584f
Content-Type: application/json

--- request body ---
{"handle":"qa-ff202cb350de","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ea16f45-9c40-4c10-aae4-03ff617b584f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ea16f45-9c40-4c10-aae4-03ff617b584f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dff0cfb5-cd1d-495a-a703-81f69096df81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dff0cfb5-cd1d-495a-a703-81f69096df81
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dff0cfb5-cd1d-495a-a703-81f69096df81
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
correlation: qa-f2a227e0-3d9b-4c63-840c-1800ef1943d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2a227e0-3d9b-4c63-840c-1800ef1943d1
Content-Type: application/json

--- request body ---
{"handle":"qa-1f1c5907e6ae","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2a227e0-3d9b-4c63-840c-1800ef1943d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2a227e0-3d9b-4c63-840c-1800ef1943d1"}
```
