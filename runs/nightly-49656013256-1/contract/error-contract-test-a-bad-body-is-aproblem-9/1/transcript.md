# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-52163757-44e6-46a4-9b67-4f50f4fe0f2c` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-62a87a54-24a8-4d13-87ff-0395616fbab7` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-e4b115e0-c713-4bd4-8849-17920d12cada` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-f7e1913f-800f-4704-bda1-44013def8329` |
| 5 | `POST /v1/conversations` | 400 | 10 | `qa-c55316fd-10e4-4739-825e-6abecf61727f` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-004d6c80-2688-4058-af3c-071b501b1163` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-371ea350-026f-446d-ba63-564472c5bbad` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-dbd7a567-984f-43b0-96af-7bc4357722a7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-4b8e087f-7a96-4f38-b904-33085ff629c6` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-43a060f4-3312-4a7c-a676-71580e4ad14a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-52163757-44e6-46a4-9b67-4f50f4fe0f2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52163757-44e6-46a4-9b67-4f50f4fe0f2c
Content-Type: application/json

--- request body ---
{"handle":"qa-8fd734c76d1a","displayName":"QA 8fd734c76d1a","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-52163757-44e6-46a4-9b67-4f50f4fe0f2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Location: /v1/accounts/qa-8fd734c76d1a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cb34479b-0a3a-4e72-8efd-c4297d06b7db","handle":"qa-8fd734c76d1a","displayName":"QA 8fd734c76d1a","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.096911396Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-62a87a54-24a8-4d13-87ff-0395616fbab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62a87a54-24a8-4d13-87ff-0395616fbab7
Content-Type: application/json

--- request body ---
{"handle":"qa-1ff82f681428","displayName":"QA 1ff82f681428","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-62a87a54-24a8-4d13-87ff-0395616fbab7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Location: /v1/accounts/qa-1ff82f681428
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f3b0770c-b0fe-4cb3-9921-968af85788e8","handle":"qa-1ff82f681428","displayName":"QA 1ff82f681428","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.164127725Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e4b115e0-c713-4bd4-8849-17920d12cada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4b115e0-c713-4bd4-8849-17920d12cada
Content-Type: application/json

--- request body ---
{"handle":"qa-8fd734c76d1a","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4b115e0-c713-4bd4-8849-17920d12cada
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb34479b-0a3a-4e72-8efd-c4297d06b7db"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f7e1913f-800f-4704-bda1-44013def8329

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7e1913f-800f-4704-bda1-44013def8329
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1ff82f681428","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7e1913f-800f-4704-bda1-44013def8329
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
Location: /v1/conversations/cnv_27f1e066-0169-4198-9912-f13b7595f1c1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_27f1e066-0169-4198-9912-f13b7595f1c1","subject":"Error contract","status":"open","region":"eu","participants":["qa-8fd734c76d1a","qa-1ff82f681428"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.299509619Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c55316fd-10e4-4739-825e-6abecf61727f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c55316fd-10e4-4739-825e-6abecf61727f
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c55316fd-10e4-4739-825e-6abecf61727f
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-c55316fd-10e4-4739-825e-6abecf61727f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-004d6c80-2688-4058-af3c-071b501b1163

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-004d6c80-2688-4058-af3c-071b501b1163
Content-Type: application/json

--- request body ---
{"handle":"qa-1ff82f681428","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-004d6c80-2688-4058-af3c-071b501b1163
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f3b0770c-b0fe-4cb3-9921-968af85788e8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-371ea350-026f-446d-ba63-564472c5bbad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-371ea350-026f-446d-ba63-564472c5bbad
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-371ea350-026f-446d-ba63-564472c5bbad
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
correlation: qa-dbd7a567-984f-43b0-96af-7bc4357722a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbd7a567-984f-43b0-96af-7bc4357722a7
Content-Type: application/json

--- request body ---
{"handle":"qa-1ff82f681428","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbd7a567-984f-43b0-96af-7bc4357722a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dbd7a567-984f-43b0-96af-7bc4357722a7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b8e087f-7a96-4f38-b904-33085ff629c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b8e087f-7a96-4f38-b904-33085ff629c6
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b8e087f-7a96-4f38-b904-33085ff629c6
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
correlation: qa-43a060f4-3312-4a7c-a676-71580e4ad14a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43a060f4-3312-4a7c-a676-71580e4ad14a
Content-Type: application/json

--- request body ---
{"handle":"qa-8fd734c76d1a","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43a060f4-3312-4a7c-a676-71580e4ad14a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-43a060f4-3312-4a7c-a676-71580e4ad14a"}
```
