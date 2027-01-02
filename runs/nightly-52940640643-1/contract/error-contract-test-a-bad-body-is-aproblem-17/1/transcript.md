# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-d458a59f-04e6-469f-b795-15322143ff55` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-7844eea1-438c-4794-901e-0a467a612516` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-e529499a-9164-4098-af11-1fdf150d0faa` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-e56a496e-28b4-4967-a8d6-28ffce3714c7` |
| 5 | `POST /v1/credits/purchases` | 422 | 25 | `qa-9d862643-d15e-4cd9-b3e9-102c2e38b91b` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-7bdca604-d178-4661-ac8c-036a1b41afdb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-c36afd86-ca43-44cb-9861-7e7dbe505db4` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-0be30d7d-cbc8-4ac1-834e-0716754ab8e7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f6821247-f453-41d8-b245-542d1334cf75` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-fbdfa583-7778-4465-ba95-b071984d803c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d458a59f-04e6-469f-b795-15322143ff55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d458a59f-04e6-469f-b795-15322143ff55
Content-Type: application/json

--- request body ---
{"handle":"qa-23129db98261","displayName":"QA 23129db98261","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-d458a59f-04e6-469f-b795-15322143ff55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Location: /v1/accounts/qa-23129db98261
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ee56b51-a4e0-40ce-a6bc-7b3b9fa75d89","handle":"qa-23129db98261","displayName":"QA 23129db98261","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.664279477Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7844eea1-438c-4794-901e-0a467a612516

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7844eea1-438c-4794-901e-0a467a612516
Content-Type: application/json

--- request body ---
{"handle":"qa-e4ed6c6f6931","displayName":"QA e4ed6c6f6931","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-7844eea1-438c-4794-901e-0a467a612516
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Location: /v1/accounts/qa-e4ed6c6f6931
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b505124-2a00-4e5c-8875-bb99b7a29629","handle":"qa-e4ed6c6f6931","displayName":"QA e4ed6c6f6931","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.744025145Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e529499a-9164-4098-af11-1fdf150d0faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e529499a-9164-4098-af11-1fdf150d0faa
Content-Type: application/json

--- request body ---
{"handle":"qa-23129db98261","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e529499a-9164-4098-af11-1fdf150d0faa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ee56b51-a4e0-40ce-a6bc-7b3b9fa75d89"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e56a496e-28b4-4967-a8d6-28ffce3714c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e56a496e-28b4-4967-a8d6-28ffce3714c7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e4ed6c6f6931","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e56a496e-28b4-4967-a8d6-28ffce3714c7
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
Location: /v1/conversations/cnv_73e8f206-05c1-425a-b841-a8339e877d43
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_73e8f206-05c1-425a-b841-a8339e877d43","subject":"Error contract","status":"open","region":"eu","participants":["qa-23129db98261","qa-e4ed6c6f6931"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.850961124Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9d862643-d15e-4cd9-b3e9-102c2e38b91b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6fa06e13e3ae4e36829bd817591f096b
X-Correlation-Id: qa-9d862643-d15e-4cd9-b3e9-102c2e38b91b
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d862643-d15e-4cd9-b3e9-102c2e38b91b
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-9d862643-d15e-4cd9-b3e9-102c2e38b91b","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7bdca604-d178-4661-ac8c-036a1b41afdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bdca604-d178-4661-ac8c-036a1b41afdb
Content-Type: application/json

--- request body ---
{"handle":"qa-e4ed6c6f6931","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bdca604-d178-4661-ac8c-036a1b41afdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b505124-2a00-4e5c-8875-bb99b7a29629"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c36afd86-ca43-44cb-9861-7e7dbe505db4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c36afd86-ca43-44cb-9861-7e7dbe505db4
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c36afd86-ca43-44cb-9861-7e7dbe505db4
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
correlation: qa-0be30d7d-cbc8-4ac1-834e-0716754ab8e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0be30d7d-cbc8-4ac1-834e-0716754ab8e7
Content-Type: application/json

--- request body ---
{"handle":"qa-e4ed6c6f6931","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0be30d7d-cbc8-4ac1-834e-0716754ab8e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0be30d7d-cbc8-4ac1-834e-0716754ab8e7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6821247-f453-41d8-b245-542d1334cf75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6821247-f453-41d8-b245-542d1334cf75
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6821247-f453-41d8-b245-542d1334cf75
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
correlation: qa-fbdfa583-7778-4465-ba95-b071984d803c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbdfa583-7778-4465-ba95-b071984d803c
Content-Type: application/json

--- request body ---
{"handle":"qa-23129db98261","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbdfa583-7778-4465-ba95-b071984d803c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbdfa583-7778-4465-ba95-b071984d803c"}
```
