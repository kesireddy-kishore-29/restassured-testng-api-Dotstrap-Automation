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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-96c86e42-c9cd-460c-8ff3-7af11ec9dbb1` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-710c07e4-aa87-46ab-86f6-49c238e88721` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-61870905-584d-443d-a3c0-07ad24da6c94` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-c0591c5e-547c-4ec0-886d-ae830c49677a` |
| 5 | `POST /v1/accounts` | 400 | 29 | `qa-13c609b0-600a-42f0-bf09-3a580347efcd` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-8df7946d-f7c8-4cbe-9035-654462a40c9a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f4366dc5-4a0c-4acc-87a9-4578d585e953` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-4b40ccff-5e50-4369-b8b3-6ed2d276d08b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a12d99ae-f10e-43d0-9f52-bde7b8169e26` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-c9c97732-7ead-4f4f-a2ae-d729fadd1213` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-96c86e42-c9cd-460c-8ff3-7af11ec9dbb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c86e42-c9cd-460c-8ff3-7af11ec9dbb1
Content-Type: application/json

--- request body ---
{"handle":"qa-22d8c957e707","displayName":"QA 22d8c957e707","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-96c86e42-c9cd-460c-8ff3-7af11ec9dbb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-22d8c957e707
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d510526-5084-4eb9-a2ca-9b8646b5edeb","handle":"qa-22d8c957e707","displayName":"QA 22d8c957e707","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.878960676Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-710c07e4-aa87-46ab-86f6-49c238e88721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-710c07e4-aa87-46ab-86f6-49c238e88721
Content-Type: application/json

--- request body ---
{"handle":"qa-147c52a3a623","displayName":"QA 147c52a3a623","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-710c07e4-aa87-46ab-86f6-49c238e88721
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Location: /v1/accounts/qa-147c52a3a623
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e3f8bb4-b9da-486d-8dc8-b7680db8e755","handle":"qa-147c52a3a623","displayName":"QA 147c52a3a623","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.944440016Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-61870905-584d-443d-a3c0-07ad24da6c94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61870905-584d-443d-a3c0-07ad24da6c94
Content-Type: application/json

--- request body ---
{"handle":"qa-22d8c957e707","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-61870905-584d-443d-a3c0-07ad24da6c94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d510526-5084-4eb9-a2ca-9b8646b5edeb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c0591c5e-547c-4ec0-886d-ae830c49677a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0591c5e-547c-4ec0-886d-ae830c49677a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-147c52a3a623","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0591c5e-547c-4ec0-886d-ae830c49677a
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
Location: /v1/conversations/cnv_5e77582f-af41-4089-8af3-6e685bc9506a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5e77582f-af41-4089-8af3-6e685bc9506a","subject":"Error contract","status":"open","region":"eu","participants":["qa-22d8c957e707","qa-147c52a3a623"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.024728596Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-13c609b0-600a-42f0-bf09-3a580347efcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13c609b0-600a-42f0-bf09-3a580347efcd
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13c609b0-600a-42f0-bf09-3a580347efcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-13c609b0-600a-42f0-bf09-3a580347efcd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8df7946d-f7c8-4cbe-9035-654462a40c9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8df7946d-f7c8-4cbe-9035-654462a40c9a
Content-Type: application/json

--- request body ---
{"handle":"qa-147c52a3a623","password":"****"}

--- response: 200 in 63 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8df7946d-f7c8-4cbe-9035-654462a40c9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e3f8bb4-b9da-486d-8dc8-b7680db8e755"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4366dc5-4a0c-4acc-87a9-4578d585e953

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4366dc5-4a0c-4acc-87a9-4578d585e953
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4366dc5-4a0c-4acc-87a9-4578d585e953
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
correlation: qa-4b40ccff-5e50-4369-b8b3-6ed2d276d08b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b40ccff-5e50-4369-b8b3-6ed2d276d08b
Content-Type: application/json

--- request body ---
{"handle":"qa-147c52a3a623","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b40ccff-5e50-4369-b8b3-6ed2d276d08b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4b40ccff-5e50-4369-b8b3-6ed2d276d08b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a12d99ae-f10e-43d0-9f52-bde7b8169e26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a12d99ae-f10e-43d0-9f52-bde7b8169e26
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a12d99ae-f10e-43d0-9f52-bde7b8169e26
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
correlation: qa-c9c97732-7ead-4f4f-a2ae-d729fadd1213

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9c97732-7ead-4f4f-a2ae-d729fadd1213
Content-Type: application/json

--- request body ---
{"handle":"qa-22d8c957e707","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9c97732-7ead-4f4f-a2ae-d729fadd1213
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c9c97732-7ead-4f4f-a2ae-d729fadd1213"}
```
