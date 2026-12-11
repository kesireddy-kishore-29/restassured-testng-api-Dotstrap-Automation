# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-99020eb6-28dc-4598-aab4-c31ee0c3fed6` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-78b9e41e-4c08-4cb2-a77a-e5db9c70394b` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-d62b653e-2fcc-4f3e-a75c-e3005f650483` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-2d76bad1-8a39-48d9-9f8a-8c8f40312b0d` |
| 5 | `POST /v1/credits/purchases` | 400 | 20 | `qa-f522739a-18cc-4a64-b4c4-f4cf57fe092e` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-bf0ba93a-9b1f-4342-8376-313d0af4631f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-cbd2b7da-5092-4cb4-9670-043bb5c76909` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-68d85cc0-c5f1-4a86-b3e5-735a3429ac97` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-a8ab3bf0-4499-4798-a360-29ee6e776310` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-7ac92306-0621-4b65-b53e-ff1790385351` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-99020eb6-28dc-4598-aab4-c31ee0c3fed6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99020eb6-28dc-4598-aab4-c31ee0c3fed6
Content-Type: application/json

--- request body ---
{"handle":"qa-acbfdd24a0d8","displayName":"QA acbfdd24a0d8","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-99020eb6-28dc-4598-aab4-c31ee0c3fed6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 8
Location: /v1/accounts/qa-acbfdd24a0d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dce616db-2520-4e95-9282-5a7864739593","handle":"qa-acbfdd24a0d8","displayName":"QA acbfdd24a0d8","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.987194980Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-78b9e41e-4c08-4cb2-a77a-e5db9c70394b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78b9e41e-4c08-4cb2-a77a-e5db9c70394b
Content-Type: application/json

--- request body ---
{"handle":"qa-3e8ecce0c210","displayName":"QA 3e8ecce0c210","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-78b9e41e-4c08-4cb2-a77a-e5db9c70394b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 8
Location: /v1/accounts/qa-3e8ecce0c210
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c266f5f-f211-406c-94be-f020438dae75","handle":"qa-3e8ecce0c210","displayName":"QA 3e8ecce0c210","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.036290348Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d62b653e-2fcc-4f3e-a75c-e3005f650483

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d62b653e-2fcc-4f3e-a75c-e3005f650483
Content-Type: application/json

--- request body ---
{"handle":"qa-acbfdd24a0d8","password":"****"}

--- response: 200 in 51 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d62b653e-2fcc-4f3e-a75c-e3005f650483
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dce616db-2520-4e95-9282-5a7864739593"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2d76bad1-8a39-48d9-9f8a-8c8f40312b0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d76bad1-8a39-48d9-9f8a-8c8f40312b0d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3e8ecce0c210","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d76bad1-8a39-48d9-9f8a-8c8f40312b0d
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
Location: /v1/conversations/cnv_d1fb8d1f-66d6-4506-bb21-e71fceeefb17
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d1fb8d1f-66d6-4506-bb21-e71fceeefb17","subject":"Error contract","status":"open","region":"eu","participants":["qa-acbfdd24a0d8","qa-3e8ecce0c210"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:42.143168941Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f522739a-18cc-4a64-b4c4-f4cf57fe092e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0378fc3751c442a4b377c9f32bd59a09
X-Correlation-Id: qa-f522739a-18cc-4a64-b4c4-f4cf57fe092e
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f522739a-18cc-4a64-b4c4-f4cf57fe092e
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-f522739a-18cc-4a64-b4c4-f4cf57fe092e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf0ba93a-9b1f-4342-8376-313d0af4631f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf0ba93a-9b1f-4342-8376-313d0af4631f
Content-Type: application/json

--- request body ---
{"handle":"qa-3e8ecce0c210","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf0ba93a-9b1f-4342-8376-313d0af4631f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c266f5f-f211-406c-94be-f020438dae75"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cbd2b7da-5092-4cb4-9670-043bb5c76909

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbd2b7da-5092-4cb4-9670-043bb5c76909
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cbd2b7da-5092-4cb4-9670-043bb5c76909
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
correlation: qa-68d85cc0-c5f1-4a86-b3e5-735a3429ac97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68d85cc0-c5f1-4a86-b3e5-735a3429ac97
Content-Type: application/json

--- request body ---
{"handle":"qa-3e8ecce0c210","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68d85cc0-c5f1-4a86-b3e5-735a3429ac97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-68d85cc0-c5f1-4a86-b3e5-735a3429ac97"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a8ab3bf0-4499-4798-a360-29ee6e776310

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8ab3bf0-4499-4798-a360-29ee6e776310
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a8ab3bf0-4499-4798-a360-29ee6e776310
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
correlation: qa-7ac92306-0621-4b65-b53e-ff1790385351

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ac92306-0621-4b65-b53e-ff1790385351
Content-Type: application/json

--- request body ---
{"handle":"qa-acbfdd24a0d8","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ac92306-0621-4b65-b53e-ff1790385351
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ac92306-0621-4b65-b53e-ff1790385351"}
```
