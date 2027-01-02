# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-9ecfeceb-ae89-403f-ae79-96154462127c` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-39b680ac-8609-4a3a-9f51-7fbc853836fd` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-5a5d6c00-ff06-44ec-a9dd-690e3fd61e28` |
| 4 | `POST /v1/conversations` | 201 | 55 | `qa-89852edf-4acd-4d29-8d99-0fb81d85c88a` |
| 5 | `POST /v1/accounts` | 415 | 26 | `qa-451c044e-55b7-4fc3-a898-c55d875581da` |
| 6 | `POST /v1/auth/token` | 200 | 58 | `qa-9fea547a-628a-4ae7-b3f5-68165ad09b5e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-298c9e13-3aa1-46e9-a75e-40a6847fb080` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-ef3926ef-1910-41a9-b9e3-8576e79adedb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-d6213c62-c28e-44bd-990f-76c656c0844f` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-799f5d3e-0b5e-40ee-9255-4bd0f33cbb2b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9ecfeceb-ae89-403f-ae79-96154462127c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ecfeceb-ae89-403f-ae79-96154462127c
Content-Type: application/json

--- request body ---
{"handle":"qa-7936d7e73836","displayName":"QA 7936d7e73836","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ecfeceb-ae89-403f-ae79-96154462127c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 9
Location: /v1/accounts/qa-7936d7e73836
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e2b374e1-562c-46b9-8d4d-092adc129281","handle":"qa-7936d7e73836","displayName":"QA 7936d7e73836","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.105081744Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-39b680ac-8609-4a3a-9f51-7fbc853836fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39b680ac-8609-4a3a-9f51-7fbc853836fd
Content-Type: application/json

--- request body ---
{"handle":"qa-82d5eef1645f","displayName":"QA 82d5eef1645f","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-39b680ac-8609-4a3a-9f51-7fbc853836fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 9
Location: /v1/accounts/qa-82d5eef1645f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_251ea9a1-6eaf-4e84-b90e-ac255fd27e78","handle":"qa-82d5eef1645f","displayName":"QA 82d5eef1645f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.197674276Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5a5d6c00-ff06-44ec-a9dd-690e3fd61e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a5d6c00-ff06-44ec-a9dd-690e3fd61e28
Content-Type: application/json

--- request body ---
{"handle":"qa-7936d7e73836","password":"****"}

--- response: 200 in 37 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a5d6c00-ff06-44ec-a9dd-690e3fd61e28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e2b374e1-562c-46b9-8d4d-092adc129281"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-89852edf-4acd-4d29-8d99-0fb81d85c88a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89852edf-4acd-4d29-8d99-0fb81d85c88a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-82d5eef1645f","subject":"Error contract","message":"Hi"}

--- response: 201 in 55 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-89852edf-4acd-4d29-8d99-0fb81d85c88a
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
Location: /v1/conversations/cnv_c5d81c6c-3bf3-436e-96b6-977e55d21b1f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c5d81c6c-3bf3-436e-96b6-977e55d21b1f","subject":"Error contract","status":"open","region":"eu","participants":["qa-7936d7e73836","qa-82d5eef1645f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.315534878Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-451c044e-55b7-4fc3-a898-c55d875581da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-451c044e-55b7-4fc3-a898-c55d875581da
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-451c044e-55b7-4fc3-a898-c55d875581da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-451c044e-55b7-4fc3-a898-c55d875581da"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9fea547a-628a-4ae7-b3f5-68165ad09b5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fea547a-628a-4ae7-b3f5-68165ad09b5e
Content-Type: application/json

--- request body ---
{"handle":"qa-82d5eef1645f","password":"****"}

--- response: 200 in 58 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fea547a-628a-4ae7-b3f5-68165ad09b5e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_251ea9a1-6eaf-4e84-b90e-ac255fd27e78"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-298c9e13-3aa1-46e9-a75e-40a6847fb080

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-298c9e13-3aa1-46e9-a75e-40a6847fb080
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-298c9e13-3aa1-46e9-a75e-40a6847fb080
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
correlation: qa-ef3926ef-1910-41a9-b9e3-8576e79adedb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef3926ef-1910-41a9-b9e3-8576e79adedb
Content-Type: application/json

--- request body ---
{"handle":"qa-82d5eef1645f","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef3926ef-1910-41a9-b9e3-8576e79adedb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef3926ef-1910-41a9-b9e3-8576e79adedb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6213c62-c28e-44bd-990f-76c656c0844f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6213c62-c28e-44bd-990f-76c656c0844f
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6213c62-c28e-44bd-990f-76c656c0844f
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-799f5d3e-0b5e-40ee-9255-4bd0f33cbb2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-799f5d3e-0b5e-40ee-9255-4bd0f33cbb2b
Content-Type: application/json

--- request body ---
{"handle":"qa-7936d7e73836","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-799f5d3e-0b5e-40ee-9255-4bd0f33cbb2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-799f5d3e-0b5e-40ee-9255-4bd0f33cbb2b"}
```
