# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-bedb6a73-d371-40f2-9f15-a0c91118a73a` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-a999561c-6701-4e3c-95b4-3bf2130d297c` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-97affb0d-f262-4afe-8830-65de9692f10c` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-64bb1225-4436-4a0f-ac89-a9082bf30c97` |
| 5 | `POST /v1/credits/purchases` | 415 | 8 | `qa-3a1ded1c-d6e2-4d3e-a9b0-d85976d52284` |
| 6 | `POST /v1/auth/token` | 200 | 6 | `qa-7c51bc27-cbac-4b6c-8b2c-bbac6a0ca261` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-d02a4a8b-c203-43a1-a778-cc357b4e0fcf` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-81334b7e-232f-427c-893e-bbf1ca2fb2f8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f39fe3ba-8c4a-4c3c-b0f4-19675679cd06` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-d3844f58-9168-4e92-b62f-4477ab89160d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bedb6a73-d371-40f2-9f15-a0c91118a73a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bedb6a73-d371-40f2-9f15-a0c91118a73a
Content-Type: application/json

--- request body ---
{"handle":"qa-dda52648785a","displayName":"QA dda52648785a","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-bedb6a73-d371-40f2-9f15-a0c91118a73a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Location: /v1/accounts/qa-dda52648785a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3512195d-4d3f-4b43-95ca-a0e91dc47582","handle":"qa-dda52648785a","displayName":"QA dda52648785a","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.469995590Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a999561c-6701-4e3c-95b4-3bf2130d297c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a999561c-6701-4e3c-95b4-3bf2130d297c
Content-Type: application/json

--- request body ---
{"handle":"qa-e8e3f2f00831","displayName":"QA e8e3f2f00831","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-a999561c-6701-4e3c-95b4-3bf2130d297c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Location: /v1/accounts/qa-e8e3f2f00831
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8440009c-910e-4e81-8f14-fdd432335cb4","handle":"qa-e8e3f2f00831","displayName":"QA e8e3f2f00831","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.506201711Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-97affb0d-f262-4afe-8830-65de9692f10c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97affb0d-f262-4afe-8830-65de9692f10c
Content-Type: application/json

--- request body ---
{"handle":"qa-dda52648785a","password":"****"}

--- response: 200 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-97affb0d-f262-4afe-8830-65de9692f10c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3512195d-4d3f-4b43-95ca-a0e91dc47582"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-64bb1225-4436-4a0f-ac89-a9082bf30c97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64bb1225-4436-4a0f-ac89-a9082bf30c97
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e8e3f2f00831","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-64bb1225-4436-4a0f-ac89-a9082bf30c97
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
Location: /v1/conversations/cnv_ac263791-475e-49bf-bf92-e6f09db63895
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ac263791-475e-49bf-bf92-e6f09db63895","subject":"Error contract","status":"open","region":"eu","participants":["qa-dda52648785a","qa-e8e3f2f00831"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.577877218Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3a1ded1c-d6e2-4d3e-a9b0-d85976d52284

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2bc697c79ded4c97b87148291fd1078d
X-Correlation-Id: qa-3a1ded1c-d6e2-4d3e-a9b0-d85976d52284
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a1ded1c-d6e2-4d3e-a9b0-d85976d52284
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-3a1ded1c-d6e2-4d3e-a9b0-d85976d52284"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7c51bc27-cbac-4b6c-8b2c-bbac6a0ca261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c51bc27-cbac-4b6c-8b2c-bbac6a0ca261
Content-Type: application/json

--- request body ---
{"handle":"qa-e8e3f2f00831","password":"****"}

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c51bc27-cbac-4b6c-8b2c-bbac6a0ca261
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8440009c-910e-4e81-8f14-fdd432335cb4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d02a4a8b-c203-43a1-a778-cc357b4e0fcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d02a4a8b-c203-43a1-a778-cc357b4e0fcf
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d02a4a8b-c203-43a1-a778-cc357b4e0fcf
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
correlation: qa-81334b7e-232f-427c-893e-bbf1ca2fb2f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81334b7e-232f-427c-893e-bbf1ca2fb2f8
Content-Type: application/json

--- request body ---
{"handle":"qa-e8e3f2f00831","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81334b7e-232f-427c-893e-bbf1ca2fb2f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81334b7e-232f-427c-893e-bbf1ca2fb2f8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f39fe3ba-8c4a-4c3c-b0f4-19675679cd06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f39fe3ba-8c4a-4c3c-b0f4-19675679cd06
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f39fe3ba-8c4a-4c3c-b0f4-19675679cd06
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
correlation: qa-d3844f58-9168-4e92-b62f-4477ab89160d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3844f58-9168-4e92-b62f-4477ab89160d
Content-Type: application/json

--- request body ---
{"handle":"qa-dda52648785a","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3844f58-9168-4e92-b62f-4477ab89160d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3844f58-9168-4e92-b62f-4477ab89160d"}
```
