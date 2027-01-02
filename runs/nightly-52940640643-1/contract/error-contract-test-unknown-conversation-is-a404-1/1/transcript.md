# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-59571706-a32c-4cdd-99ae-efe3e8b6d159` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-384f39b2-ff8f-460a-a731-9157dbcd7704` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 15 | `qa-0124d615-504c-4e3f-b3a6-bd0d22dacefc` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-b3e9fb68-e5cc-4869-bc16-17dbc100c67c` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-46a30357-bce3-40ee-bd22-cac4a11888ab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-59571706-a32c-4cdd-99ae-efe3e8b6d159

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59571706-a32c-4cdd-99ae-efe3e8b6d159
Content-Type: application/json

--- request body ---
{"handle":"qa-533e0a3c6f57","displayName":"QA 533e0a3c6f57","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-59571706-a32c-4cdd-99ae-efe3e8b6d159
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Location: /v1/accounts/qa-533e0a3c6f57
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6843f36a-87a6-4652-aece-ff08f7c03af6","handle":"qa-533e0a3c6f57","displayName":"QA 533e0a3c6f57","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.186477965Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-384f39b2-ff8f-460a-a731-9157dbcd7704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-384f39b2-ff8f-460a-a731-9157dbcd7704
Content-Type: application/json

--- request body ---
{"handle":"qa-533e0a3c6f57","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-384f39b2-ff8f-460a-a731-9157dbcd7704
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6843f36a-87a6-4652-aece-ff08f7c03af6"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-0124d615-504c-4e3f-b3a6-bd0d22dacefc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0124d615-504c-4e3f-b3a6-bd0d22dacefc
Content-Type: application/json

--- response: 404 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0124d615-504c-4e3f-b3a6-bd0d22dacefc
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-0124d615-504c-4e3f-b3a6-bd0d22dacefc"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3e9fb68-e5cc-4869-bc16-17dbc100c67c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3e9fb68-e5cc-4869-bc16-17dbc100c67c
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3e9fb68-e5cc-4869-bc16-17dbc100c67c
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-46a30357-bce3-40ee-bd22-cac4a11888ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46a30357-bce3-40ee-bd22-cac4a11888ab
Content-Type: application/json

--- request body ---
{"handle":"qa-533e0a3c6f57","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-46a30357-bce3-40ee-bd22-cac4a11888ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-46a30357-bce3-40ee-bd22-cac4a11888ab"}
```
