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
| 1 | `POST /v1/accounts` | 201 | 588 | `qa-10a3dc6b-bc2f-4b3c-a6ae-63555db418e7` |
| 2 | `POST /v1/accounts` | 201 | 95 | `qa-caeca8e9-3326-4656-b6c0-6f90ce9000a6` |
| 3 | `POST /v1/auth/token` | 200 | 82 | `qa-1a8a38f3-0cb6-4c2e-b18e-9cb74d9ca771` |
| 4 | `POST /v1/conversations` | 201 | 104 | `qa-e7a868f3-5a3d-4666-a5f0-2b01cf8c235f` |
| 5 | `POST /v1/accounts` | 400 | 46 | `qa-68cc0548-18a4-48d1-bb70-c6d948bd04e1` |
| 6 | `POST /v1/auth/token` | 200 | 58 | `qa-cbb70713-aa32-4c4d-89dd-a27aa15f38ac` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-e61ae332-1e24-4e60-b6ff-3619a37c7f7e` |
| 8 | `POST /v1/auth/token` | 401 | 37 | `qa-1ea0c508-4f90-4f74-9c87-702ee87733d4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-0b49a0db-3c7a-4853-b693-1c3c367e574f` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-d08aa59b-74b3-485b-8113-3d3ce77fc563` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-10a3dc6b-bc2f-4b3c-a6ae-63555db418e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10a3dc6b-bc2f-4b3c-a6ae-63555db418e7
Content-Type: application/json

--- request body ---
{"handle":"qa-769ddc86ec47","displayName":"QA 769ddc86ec47","password":"****","region":"eu"}

--- response: 201 in 588 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-10a3dc6b-bc2f-4b3c-a6ae-63555db418e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-769ddc86ec47
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a0a2cb7-ae3a-44b4-a9d7-a439d2d47b43","handle":"qa-769ddc86ec47","displayName":"QA 769ddc86ec47","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.575123439Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-caeca8e9-3326-4656-b6c0-6f90ce9000a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caeca8e9-3326-4656-b6c0-6f90ce9000a6
Content-Type: application/json

--- request body ---
{"handle":"qa-f46aaa761c82","displayName":"QA f46aaa761c82","password":"****","region":"eu"}

--- response: 201 in 95 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-caeca8e9-3326-4656-b6c0-6f90ce9000a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-f46aaa761c82
X-Served-Region: eu
Content-Length: 181

{"id":"acc_02687611-18d9-46d9-8bc8-de017ecb75b4","handle":"qa-f46aaa761c82","displayName":"QA f46aaa761c82","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.023835188Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1a8a38f3-0cb6-4c2e-b18e-9cb74d9ca771

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a8a38f3-0cb6-4c2e-b18e-9cb74d9ca771
Content-Type: application/json

--- request body ---
{"handle":"qa-769ddc86ec47","password":"****"}

--- response: 200 in 82 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a8a38f3-0cb6-4c2e-b18e-9cb74d9ca771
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a0a2cb7-ae3a-44b4-a9d7-a439d2d47b43"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e7a868f3-5a3d-4666-a5f0-2b01cf8c235f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7a868f3-5a3d-4666-a5f0-2b01cf8c235f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f46aaa761c82","subject":"Error contract","message":"Hi"}

--- response: 201 in 104 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7a868f3-5a3d-4666-a5f0-2b01cf8c235f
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
Location: /v1/conversations/cnv_e992d56e-d405-4bdc-9348-4063019fe22f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e992d56e-d405-4bdc-9348-4063019fe22f","subject":"Error contract","status":"open","region":"eu","participants":["qa-769ddc86ec47","qa-f46aaa761c82"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.302429892Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-68cc0548-18a4-48d1-bb70-c6d948bd04e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68cc0548-18a4-48d1-bb70-c6d948bd04e1
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68cc0548-18a4-48d1-bb70-c6d948bd04e1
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-68cc0548-18a4-48d1-bb70-c6d948bd04e1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cbb70713-aa32-4c4d-89dd-a27aa15f38ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbb70713-aa32-4c4d-89dd-a27aa15f38ac
Content-Type: application/json

--- request body ---
{"handle":"qa-f46aaa761c82","password":"****"}

--- response: 200 in 58 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbb70713-aa32-4c4d-89dd-a27aa15f38ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_02687611-18d9-46d9-8bc8-de017ecb75b4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e61ae332-1e24-4e60-b6ff-3619a37c7f7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e61ae332-1e24-4e60-b6ff-3619a37c7f7e
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e61ae332-1e24-4e60-b6ff-3619a37c7f7e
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
correlation: qa-1ea0c508-4f90-4f74-9c87-702ee87733d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ea0c508-4f90-4f74-9c87-702ee87733d4
Content-Type: application/json

--- request body ---
{"handle":"qa-f46aaa761c82","password":"****"}

--- response: 401 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ea0c508-4f90-4f74-9c87-702ee87733d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1ea0c508-4f90-4f74-9c87-702ee87733d4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b49a0db-3c7a-4853-b693-1c3c367e574f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b49a0db-3c7a-4853-b693-1c3c367e574f
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b49a0db-3c7a-4853-b693-1c3c367e574f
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
correlation: qa-d08aa59b-74b3-485b-8113-3d3ce77fc563

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d08aa59b-74b3-485b-8113-3d3ce77fc563
Content-Type: application/json

--- request body ---
{"handle":"qa-769ddc86ec47","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d08aa59b-74b3-485b-8113-3d3ce77fc563
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d08aa59b-74b3-485b-8113-3d3ce77fc563"}
```
