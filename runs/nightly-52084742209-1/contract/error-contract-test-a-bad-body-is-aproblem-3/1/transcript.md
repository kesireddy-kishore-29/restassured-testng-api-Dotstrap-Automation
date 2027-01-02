# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 346 | `qa-2b1f65c3-3efa-47f4-8355-5d32e91602da` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-38a78030-83fc-42c9-9f35-d8c89b0f64e5` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-179b478e-9e69-465c-a4b9-9f00f1f984ec` |
| 4 | `POST /v1/conversations` | 201 | 43 | `qa-11120947-9609-4de7-83e8-40472fdf0533` |
| 5 | `POST /v1/accounts` | 400 | 17 | `qa-dee8b976-618c-4fb3-a1fc-1e670ea217cb` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-1f0757e0-5406-47d0-aab9-2b2b34315a3a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-e0f67faa-f9a7-4872-9e60-63f29e021639` |
| 8 | `POST /v1/auth/token` | 401 | 35 | `qa-02652aa6-2abb-4f3d-b64d-9f422c933d24` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e9db829e-9fc6-4f2a-b3b3-c485ae848b05` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-13cd5272-78d4-4fc4-9f2a-e8cd7fec7963` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2b1f65c3-3efa-47f4-8355-5d32e91602da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b1f65c3-3efa-47f4-8355-5d32e91602da
Content-Type: application/json

--- request body ---
{"handle":"qa-e87fe43221b2","displayName":"QA e87fe43221b2","password":"****","region":"eu"}

--- response: 201 in 346 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b1f65c3-3efa-47f4-8355-5d32e91602da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-e87fe43221b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7b177a23-74aa-406e-b240-a97b84bd13ee","handle":"qa-e87fe43221b2","displayName":"QA e87fe43221b2","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.005519869Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-38a78030-83fc-42c9-9f35-d8c89b0f64e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38a78030-83fc-42c9-9f35-d8c89b0f64e5
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc45e33d0d8","displayName":"QA 6bc45e33d0d8","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-38a78030-83fc-42c9-9f35-d8c89b0f64e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-6bc45e33d0d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f99ae4da-ba39-4060-a52b-c58703f96e0b","handle":"qa-6bc45e33d0d8","displayName":"QA 6bc45e33d0d8","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.355327234Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-179b478e-9e69-465c-a4b9-9f00f1f984ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-179b478e-9e69-465c-a4b9-9f00f1f984ec
Content-Type: application/json

--- request body ---
{"handle":"qa-e87fe43221b2","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-179b478e-9e69-465c-a4b9-9f00f1f984ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b177a23-74aa-406e-b240-a97b84bd13ee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-11120947-9609-4de7-83e8-40472fdf0533

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11120947-9609-4de7-83e8-40472fdf0533
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6bc45e33d0d8","subject":"Error contract","message":"Hi"}

--- response: 201 in 43 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-11120947-9609-4de7-83e8-40472fdf0533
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
Location: /v1/conversations/cnv_98ca3cee-cc65-43f7-855a-c8a3cb34da3f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_98ca3cee-cc65-43f7-855a-c8a3cb34da3f","subject":"Error contract","status":"open","region":"eu","participants":["qa-e87fe43221b2","qa-6bc45e33d0d8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.532725448Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-dee8b976-618c-4fb3-a1fc-1e670ea217cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dee8b976-618c-4fb3-a1fc-1e670ea217cb
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dee8b976-618c-4fb3-a1fc-1e670ea217cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-dee8b976-618c-4fb3-a1fc-1e670ea217cb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1f0757e0-5406-47d0-aab9-2b2b34315a3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f0757e0-5406-47d0-aab9-2b2b34315a3a
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc45e33d0d8","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f0757e0-5406-47d0-aab9-2b2b34315a3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f99ae4da-ba39-4060-a52b-c58703f96e0b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e0f67faa-f9a7-4872-9e60-63f29e021639

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0f67faa-f9a7-4872-9e60-63f29e021639
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e0f67faa-f9a7-4872-9e60-63f29e021639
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
correlation: qa-02652aa6-2abb-4f3d-b64d-9f422c933d24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02652aa6-2abb-4f3d-b64d-9f422c933d24
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc45e33d0d8","password":"****"}

--- response: 401 in 35 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02652aa6-2abb-4f3d-b64d-9f422c933d24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02652aa6-2abb-4f3d-b64d-9f422c933d24"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e9db829e-9fc6-4f2a-b3b3-c485ae848b05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9db829e-9fc6-4f2a-b3b3-c485ae848b05
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e9db829e-9fc6-4f2a-b3b3-c485ae848b05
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
correlation: qa-13cd5272-78d4-4fc4-9f2a-e8cd7fec7963

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13cd5272-78d4-4fc4-9f2a-e8cd7fec7963
Content-Type: application/json

--- request body ---
{"handle":"qa-e87fe43221b2","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13cd5272-78d4-4fc4-9f2a-e8cd7fec7963
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-13cd5272-78d4-4fc4-9f2a-e8cd7fec7963"}
```
