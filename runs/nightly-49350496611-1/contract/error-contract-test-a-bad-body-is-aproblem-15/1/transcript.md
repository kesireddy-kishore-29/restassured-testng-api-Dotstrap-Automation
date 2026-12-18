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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-4fd8e573-79f3-4eab-93da-f85c33088173` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-3a57b08a-f503-4b89-831a-dba267f81cc0` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-4c0fb409-49e6-4a8e-898e-737d621ca3c9` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-5b1152f6-1b4b-4b7d-8999-c923f71b89f5` |
| 5 | `POST /v1/credits/purchases` | 400 | 19 | `qa-ffb4d2c3-dd8b-4a57-bc31-e810d2165948` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-bcb2e759-00fa-4f01-8a48-baabe96b375a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-5a1d1fbe-9497-4e05-bdc3-980671278545` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-a7fbee92-6953-4528-8f27-335b03784818` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-6ab26110-8a3d-4321-b097-928f679b05ef` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-f0cfe567-75db-459c-bb00-5ffbff639dd3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4fd8e573-79f3-4eab-93da-f85c33088173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fd8e573-79f3-4eab-93da-f85c33088173
Content-Type: application/json

--- request body ---
{"handle":"qa-ca271ed9b2c1","displayName":"QA ca271ed9b2c1","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fd8e573-79f3-4eab-93da-f85c33088173
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 8
Location: /v1/accounts/qa-ca271ed9b2c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_523f0c40-eb60-4af6-a3bf-0e327d48a72a","handle":"qa-ca271ed9b2c1","displayName":"QA ca271ed9b2c1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.842180628Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3a57b08a-f503-4b89-831a-dba267f81cc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a57b08a-f503-4b89-831a-dba267f81cc0
Content-Type: application/json

--- request body ---
{"handle":"qa-332073baf010","displayName":"QA 332073baf010","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a57b08a-f503-4b89-831a-dba267f81cc0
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
Location: /v1/accounts/qa-332073baf010
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8236d686-7ee0-4ec0-a96f-0ef905ffb0b9","handle":"qa-332073baf010","displayName":"QA 332073baf010","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.868207056Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4c0fb409-49e6-4a8e-898e-737d621ca3c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c0fb409-49e6-4a8e-898e-737d621ca3c9
Content-Type: application/json

--- request body ---
{"handle":"qa-ca271ed9b2c1","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c0fb409-49e6-4a8e-898e-737d621ca3c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_523f0c40-eb60-4af6-a3bf-0e327d48a72a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5b1152f6-1b4b-4b7d-8999-c923f71b89f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b1152f6-1b4b-4b7d-8999-c923f71b89f5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-332073baf010","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b1152f6-1b4b-4b7d-8999-c923f71b89f5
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
Location: /v1/conversations/cnv_bd2997fd-42ac-4af1-9c43-7d9309202a10
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd2997fd-42ac-4af1-9c43-7d9309202a10","subject":"Error contract","status":"open","region":"eu","participants":["qa-ca271ed9b2c1","qa-332073baf010"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.917380785Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ffb4d2c3-dd8b-4a57-bc31-e810d2165948

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c485b485df0d4930b7ca679c0f46bc8e
X-Correlation-Id: qa-ffb4d2c3-dd8b-4a57-bc31-e810d2165948
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ffb4d2c3-dd8b-4a57-bc31-e810d2165948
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-ffb4d2c3-dd8b-4a57-bc31-e810d2165948"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bcb2e759-00fa-4f01-8a48-baabe96b375a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcb2e759-00fa-4f01-8a48-baabe96b375a
Content-Type: application/json

--- request body ---
{"handle":"qa-332073baf010","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcb2e759-00fa-4f01-8a48-baabe96b375a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8236d686-7ee0-4ec0-a96f-0ef905ffb0b9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a1d1fbe-9497-4e05-bdc3-980671278545

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a1d1fbe-9497-4e05-bdc3-980671278545
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a1d1fbe-9497-4e05-bdc3-980671278545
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
correlation: qa-a7fbee92-6953-4528-8f27-335b03784818

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7fbee92-6953-4528-8f27-335b03784818
Content-Type: application/json

--- request body ---
{"handle":"qa-332073baf010","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7fbee92-6953-4528-8f27-335b03784818
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7fbee92-6953-4528-8f27-335b03784818"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ab26110-8a3d-4321-b097-928f679b05ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ab26110-8a3d-4321-b097-928f679b05ef
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ab26110-8a3d-4321-b097-928f679b05ef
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
correlation: qa-f0cfe567-75db-459c-bb00-5ffbff639dd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0cfe567-75db-459c-bb00-5ffbff639dd3
Content-Type: application/json

--- request body ---
{"handle":"qa-ca271ed9b2c1","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0cfe567-75db-459c-bb00-5ffbff639dd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0cfe567-75db-459c-bb00-5ffbff639dd3"}
```
