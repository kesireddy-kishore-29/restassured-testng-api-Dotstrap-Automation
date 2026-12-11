# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-4afa99c2-e9a3-4853-a444-c933f11bfbb1` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-acc3a5a2-b7cf-46ca-bc45-2824df8e72dd` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-2b81c8e0-dda6-4665-a38b-eba092c8c163` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-cb6b2044-3286-48f4-b388-31d3c9ee78ef` |
| 5 | `POST /v1/auth/token` | 400 | 7 | `qa-c0744202-3aef-41a2-9be3-e81255991582` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-b3c934b6-b119-49ca-ab75-d80c5ca1e3f2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 65 | `qa-db404ca7-c103-484f-a547-8957a4513163` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-1acf88a3-bd2d-48db-8d9e-ccc0987f5467` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-c8e929f3-631c-4c83-a90e-7f5b9a4a40d8` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-18d9085a-f940-432f-93ef-277539d213e5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4afa99c2-e9a3-4853-a444-c933f11bfbb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4afa99c2-e9a3-4853-a444-c933f11bfbb1
Content-Type: application/json

--- request body ---
{"handle":"qa-51a5cb79e01c","displayName":"QA 51a5cb79e01c","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-4afa99c2-e9a3-4853-a444-c933f11bfbb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-51a5cb79e01c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_37d98e44-6e81-4dce-a51a-68d5ffa1abd1","handle":"qa-51a5cb79e01c","displayName":"QA 51a5cb79e01c","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.247927249Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-acc3a5a2-b7cf-46ca-bc45-2824df8e72dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acc3a5a2-b7cf-46ca-bc45-2824df8e72dd
Content-Type: application/json

--- request body ---
{"handle":"qa-3a46a63b1794","displayName":"QA 3a46a63b1794","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-acc3a5a2-b7cf-46ca-bc45-2824df8e72dd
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
Location: /v1/accounts/qa-3a46a63b1794
X-Served-Region: eu
Content-Length: 181

{"id":"acc_28dc4ae8-2e87-43e9-bdec-33754bae054f","handle":"qa-3a46a63b1794","displayName":"QA 3a46a63b1794","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.271428835Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2b81c8e0-dda6-4665-a38b-eba092c8c163

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b81c8e0-dda6-4665-a38b-eba092c8c163
Content-Type: application/json

--- request body ---
{"handle":"qa-51a5cb79e01c","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b81c8e0-dda6-4665-a38b-eba092c8c163
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_37d98e44-6e81-4dce-a51a-68d5ffa1abd1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cb6b2044-3286-48f4-b388-31d3c9ee78ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb6b2044-3286-48f4-b388-31d3c9ee78ef
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3a46a63b1794","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb6b2044-3286-48f4-b388-31d3c9ee78ef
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
Location: /v1/conversations/cnv_17585569-4561-4406-94ec-6150b48f9d5e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_17585569-4561-4406-94ec-6150b48f9d5e","subject":"Error contract","status":"open","region":"eu","participants":["qa-51a5cb79e01c","qa-3a46a63b1794"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.351298766Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c0744202-3aef-41a2-9be3-e81255991582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0744202-3aef-41a2-9be3-e81255991582
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0744202-3aef-41a2-9be3-e81255991582
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-c0744202-3aef-41a2-9be3-e81255991582"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b3c934b6-b119-49ca-ab75-d80c5ca1e3f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3c934b6-b119-49ca-ab75-d80c5ca1e3f2
Content-Type: application/json

--- request body ---
{"handle":"qa-3a46a63b1794","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3c934b6-b119-49ca-ab75-d80c5ca1e3f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_28dc4ae8-2e87-43e9-bdec-33754bae054f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db404ca7-c103-484f-a547-8957a4513163

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db404ca7-c103-484f-a547-8957a4513163
Content-Type: application/json

--- response: 204 in 65 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db404ca7-c103-484f-a547-8957a4513163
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
correlation: qa-1acf88a3-bd2d-48db-8d9e-ccc0987f5467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1acf88a3-bd2d-48db-8d9e-ccc0987f5467
Content-Type: application/json

--- request body ---
{"handle":"qa-3a46a63b1794","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1acf88a3-bd2d-48db-8d9e-ccc0987f5467
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1acf88a3-bd2d-48db-8d9e-ccc0987f5467"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8e929f3-631c-4c83-a90e-7f5b9a4a40d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8e929f3-631c-4c83-a90e-7f5b9a4a40d8
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8e929f3-631c-4c83-a90e-7f5b9a4a40d8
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
correlation: qa-18d9085a-f940-432f-93ef-277539d213e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18d9085a-f940-432f-93ef-277539d213e5
Content-Type: application/json

--- request body ---
{"handle":"qa-51a5cb79e01c","password":"****"}

--- response: 401 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18d9085a-f940-432f-93ef-277539d213e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18d9085a-f940-432f-93ef-277539d213e5"}
```
