# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-d741f6e3-a70e-4bc7-9ef0-816fd8886392` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-245d6c2f-3285-42ff-b2f6-5a3bb7b269a8` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-bec3ae8f-324c-4ebd-a122-a81a72623098` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-1ce67578-5c91-4357-8a9d-f650e621001c` |
| 5 | `PATCH /v1/accounts/me` | 422 | 33 | `qa-bc7fac13-4371-440f-bcc1-4be4c69c0181` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-81abbd87-a9cc-4968-a747-8b2597316c75` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-76c65218-fbab-4dd1-bb6d-0716734832dd` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-9af08706-5f9c-4ec5-b363-573140aa7933` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-039b7354-ddbf-4231-b37f-7756bf25c19a` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-1feb0a85-c500-475f-ad1a-1e53eedf7b44` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d741f6e3-a70e-4bc7-9ef0-816fd8886392

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d741f6e3-a70e-4bc7-9ef0-816fd8886392
Content-Type: application/json

--- request body ---
{"handle":"qa-9f59cb786757","displayName":"QA 9f59cb786757","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d741f6e3-a70e-4bc7-9ef0-816fd8886392
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Location: /v1/accounts/qa-9f59cb786757
X-Served-Region: eu
Content-Length: 181

{"id":"acc_050f9409-9f6a-41cb-814a-58ab5d040dcc","handle":"qa-9f59cb786757","displayName":"QA 9f59cb786757","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.801309759Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-245d6c2f-3285-42ff-b2f6-5a3bb7b269a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-245d6c2f-3285-42ff-b2f6-5a3bb7b269a8
Content-Type: application/json

--- request body ---
{"handle":"qa-6dfb8308c08f","displayName":"QA 6dfb8308c08f","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-245d6c2f-3285-42ff-b2f6-5a3bb7b269a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-6dfb8308c08f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18dce01c-28bf-4fb1-b518-4b8aeebd72cb","handle":"qa-6dfb8308c08f","displayName":"QA 6dfb8308c08f","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.850906983Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bec3ae8f-324c-4ebd-a122-a81a72623098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bec3ae8f-324c-4ebd-a122-a81a72623098
Content-Type: application/json

--- request body ---
{"handle":"qa-9f59cb786757","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-bec3ae8f-324c-4ebd-a122-a81a72623098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_050f9409-9f6a-41cb-814a-58ab5d040dcc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1ce67578-5c91-4357-8a9d-f650e621001c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ce67578-5c91-4357-8a9d-f650e621001c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6dfb8308c08f","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ce67578-5c91-4357-8a9d-f650e621001c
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
Location: /v1/conversations/cnv_704919f5-0525-4780-9c89-869210a56175
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_704919f5-0525-4780-9c89-869210a56175","subject":"Error contract","status":"open","region":"eu","participants":["qa-9f59cb786757","qa-6dfb8308c08f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.945096701Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-bc7fac13-4371-440f-bcc1-4be4c69c0181

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc7fac13-4371-440f-bcc1-4be4c69c0181
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc7fac13-4371-440f-bcc1-4be4c69c0181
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-bc7fac13-4371-440f-bcc1-4be4c69c0181","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-81abbd87-a9cc-4968-a747-8b2597316c75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81abbd87-a9cc-4968-a747-8b2597316c75
Content-Type: application/json

--- request body ---
{"handle":"qa-6dfb8308c08f","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-81abbd87-a9cc-4968-a747-8b2597316c75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18dce01c-28bf-4fb1-b518-4b8aeebd72cb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-76c65218-fbab-4dd1-bb6d-0716734832dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76c65218-fbab-4dd1-bb6d-0716734832dd
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-76c65218-fbab-4dd1-bb6d-0716734832dd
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
correlation: qa-9af08706-5f9c-4ec5-b363-573140aa7933

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9af08706-5f9c-4ec5-b363-573140aa7933
Content-Type: application/json

--- request body ---
{"handle":"qa-6dfb8308c08f","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9af08706-5f9c-4ec5-b363-573140aa7933
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9af08706-5f9c-4ec5-b363-573140aa7933"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-039b7354-ddbf-4231-b37f-7756bf25c19a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-039b7354-ddbf-4231-b37f-7756bf25c19a
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-039b7354-ddbf-4231-b37f-7756bf25c19a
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
correlation: qa-1feb0a85-c500-475f-ad1a-1e53eedf7b44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1feb0a85-c500-475f-ad1a-1e53eedf7b44
Content-Type: application/json

--- request body ---
{"handle":"qa-9f59cb786757","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1feb0a85-c500-475f-ad1a-1e53eedf7b44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1feb0a85-c500-475f-ad1a-1e53eedf7b44"}
```
