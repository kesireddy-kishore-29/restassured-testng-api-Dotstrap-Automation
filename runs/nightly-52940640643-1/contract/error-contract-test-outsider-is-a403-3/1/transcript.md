# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 578 | `qa-4e1dc770-1a2c-4bf0-b917-0005e656ac39` |
| 2 | `POST /v1/accounts` | 201 | 72 | `qa-39800f86-c7a0-4690-b562-a13e62dbb65f` |
| 3 | `POST /v1/accounts` | 201 | 70 | `qa-18fe8249-29f5-45a4-a6ee-d936e9f008a3` |
| 4 | `POST /v1/auth/token` | 200 | 44 | `qa-c9d4a3ce-a72e-4a8d-bc81-28650dc1c0da` |
| 5 | `POST /v1/conversations` | 201 | 30 | `qa-7f82938a-192f-424d-aed5-e580491729ba` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-e4bca771-3159-4456-9ec6-98b53832bc4f` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 7 | `qa-0d4724e1-f106-4487-b44f-0d4c53d039ac` |
| 8 | `DELETE /v1/accounts/me` | 204 | 42 | `qa-f29cd35e-fdbe-40fc-afa0-001f90fd39d1` |
| 9 | `POST /v1/auth/token` | 401 | 26 | `qa-9b0bde4e-e06e-402c-b607-6abea84c007d` |
| 10 | `POST /v1/auth/token` | 200 | 47 | `qa-ce226892-b5f6-4bdb-9fc5-cc95dff12173` |
| 11 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-ee686117-c4be-4039-b7b6-02936f705c91` |
| 12 | `POST /v1/auth/token` | 401 | 25 | `qa-819eb910-af65-431d-b3c2-6e48155fd47f` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-2437d080-29e5-4909-aa78-774e3de86202` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-74fcdb00-2635-4459-b02f-1da41c8f666c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4e1dc770-1a2c-4bf0-b917-0005e656ac39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e1dc770-1a2c-4bf0-b917-0005e656ac39
Content-Type: application/json

--- request body ---
{"handle":"qa-8663fd331978","displayName":"QA 8663fd331978","password":"****","region":"eu"}

--- response: 201 in 578 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e1dc770-1a2c-4bf0-b917-0005e656ac39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-8663fd331978
X-Served-Region: eu
Content-Length: 181

{"id":"acc_419ac380-1a74-4ff0-bd8e-eb37700f129c","handle":"qa-8663fd331978","displayName":"QA 8663fd331978","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.572095044Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-39800f86-c7a0-4690-b562-a13e62dbb65f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39800f86-c7a0-4690-b562-a13e62dbb65f
Content-Type: application/json

--- request body ---
{"handle":"qa-0392360d65fe","displayName":"QA 0392360d65fe","password":"****","region":"eu"}

--- response: 201 in 72 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-39800f86-c7a0-4690-b562-a13e62dbb65f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-0392360d65fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_adf9d3f6-60b6-4897-b466-2bd7a3767591","handle":"qa-0392360d65fe","displayName":"QA 0392360d65fe","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.050619472Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-18fe8249-29f5-45a4-a6ee-d936e9f008a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18fe8249-29f5-45a4-a6ee-d936e9f008a3
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b083e8b79d","displayName":"QA a0b083e8b79d","password":"****","region":"eu"}

--- response: 201 in 70 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-18fe8249-29f5-45a4-a6ee-d936e9f008a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-a0b083e8b79d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5513a530-adbd-4550-bd91-b951c97e37e7","handle":"qa-a0b083e8b79d","displayName":"QA a0b083e8b79d","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.157373913Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-c9d4a3ce-a72e-4a8d-bc81-28650dc1c0da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9d4a3ce-a72e-4a8d-bc81-28650dc1c0da
Content-Type: application/json

--- request body ---
{"handle":"qa-8663fd331978","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9d4a3ce-a72e-4a8d-bc81-28650dc1c0da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_419ac380-1a74-4ff0-bd8e-eb37700f129c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7f82938a-192f-424d-aed5-e580491729ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f82938a-192f-424d-aed5-e580491729ba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0392360d65fe","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f82938a-192f-424d-aed5-e580491729ba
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
Location: /v1/conversations/cnv_237a2391-fc13-4c2e-b5b9-26cd5d347890
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_237a2391-fc13-4c2e-b5b9-26cd5d347890","subject":"Error contract","status":"open","region":"eu","participants":["qa-8663fd331978","qa-0392360d65fe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.305452691Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e4bca771-3159-4456-9ec6-98b53832bc4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4bca771-3159-4456-9ec6-98b53832bc4f
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b083e8b79d","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4bca771-3159-4456-9ec6-98b53832bc4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5513a530-adbd-4550-bd91-b951c97e37e7"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_237a2391-fc13-4c2e-b5b9-26cd5d347890/read
correlation: qa-0d4724e1-f106-4487-b44f-0d4c53d039ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d4724e1-f106-4487-b44f-0d4c53d039ac
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d4724e1-f106-4487-b44f-0d4c53d039ac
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_237a2391-fc13-4c2e-b5b9-26cd5d347890/read","correlationId":"qa-0d4724e1-f106-4487-b44f-0d4c53d039ac"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f29cd35e-fdbe-40fc-afa0-001f90fd39d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f29cd35e-fdbe-40fc-afa0-001f90fd39d1
Content-Type: application/json

--- response: 204 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f29cd35e-fdbe-40fc-afa0-001f90fd39d1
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
correlation: qa-9b0bde4e-e06e-402c-b607-6abea84c007d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b0bde4e-e06e-402c-b607-6abea84c007d
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b083e8b79d","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b0bde4e-e06e-402c-b607-6abea84c007d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b0bde4e-e06e-402c-b607-6abea84c007d"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ce226892-b5f6-4bdb-9fc5-cc95dff12173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce226892-b5f6-4bdb-9fc5-cc95dff12173
Content-Type: application/json

--- request body ---
{"handle":"qa-0392360d65fe","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce226892-b5f6-4bdb-9fc5-cc95dff12173
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_adf9d3f6-60b6-4897-b466-2bd7a3767591"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ee686117-c4be-4039-b7b6-02936f705c91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee686117-c4be-4039-b7b6-02936f705c91
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ee686117-c4be-4039-b7b6-02936f705c91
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
correlation: qa-819eb910-af65-431d-b3c2-6e48155fd47f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-819eb910-af65-431d-b3c2-6e48155fd47f
Content-Type: application/json

--- request body ---
{"handle":"qa-0392360d65fe","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-819eb910-af65-431d-b3c2-6e48155fd47f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-819eb910-af65-431d-b3c2-6e48155fd47f"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2437d080-29e5-4909-aa78-774e3de86202

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2437d080-29e5-4909-aa78-774e3de86202
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2437d080-29e5-4909-aa78-774e3de86202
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-74fcdb00-2635-4459-b02f-1da41c8f666c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74fcdb00-2635-4459-b02f-1da41c8f666c
Content-Type: application/json

--- request body ---
{"handle":"qa-8663fd331978","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74fcdb00-2635-4459-b02f-1da41c8f666c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-74fcdb00-2635-4459-b02f-1da41c8f666c"}
```
