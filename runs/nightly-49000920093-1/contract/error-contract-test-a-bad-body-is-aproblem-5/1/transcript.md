# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-445d725d-483a-4f62-b6b6-2f280ba573c2` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-c72ac3ed-f869-4cbc-8273-5719ce2e1c3b` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-d118b7de-4bbe-4849-b3c9-e06d12f25b8a` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-8afce06b-637d-4df6-8955-69879d0f113a` |
| 5 | `POST /v1/accounts` | 422 | 14 | `qa-2b13f8f4-1de5-41c0-85b7-5b3fb366dbb1` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-d1ef50c7-416a-43a7-b64b-7a63aa4a3f63` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-c20a5492-7237-4659-8188-d4aa54b055b0` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-e17b790f-88f0-4f35-ac23-20030ce3dedd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-e8679683-6edf-45cd-b3fd-724214f0cd7d` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-b3de245a-5359-44c8-a8e9-a2e172cfac97` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-445d725d-483a-4f62-b6b6-2f280ba573c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-445d725d-483a-4f62-b6b6-2f280ba573c2
Content-Type: application/json

--- request body ---
{"handle":"qa-1db03078212d","displayName":"QA 1db03078212d","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-445d725d-483a-4f62-b6b6-2f280ba573c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Location: /v1/accounts/qa-1db03078212d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6d0e08ea-7425-4525-9f27-814bec305535","handle":"qa-1db03078212d","displayName":"QA 1db03078212d","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.860259135Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c72ac3ed-f869-4cbc-8273-5719ce2e1c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c72ac3ed-f869-4cbc-8273-5719ce2e1c3b
Content-Type: application/json

--- request body ---
{"handle":"qa-826c70e1f511","displayName":"QA 826c70e1f511","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c72ac3ed-f869-4cbc-8273-5719ce2e1c3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Location: /v1/accounts/qa-826c70e1f511
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6d7ef247-a28b-42e1-b8de-37ba50c0131d","handle":"qa-826c70e1f511","displayName":"QA 826c70e1f511","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.905243261Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d118b7de-4bbe-4849-b3c9-e06d12f25b8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d118b7de-4bbe-4849-b3c9-e06d12f25b8a
Content-Type: application/json

--- request body ---
{"handle":"qa-1db03078212d","password":"****"}

--- response: 200 in 51 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d118b7de-4bbe-4849-b3c9-e06d12f25b8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6d0e08ea-7425-4525-9f27-814bec305535"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8afce06b-637d-4df6-8955-69879d0f113a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8afce06b-637d-4df6-8955-69879d0f113a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-826c70e1f511","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8afce06b-637d-4df6-8955-69879d0f113a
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
Location: /v1/conversations/cnv_52291975-da54-47a4-8833-770caff149eb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_52291975-da54-47a4-8833-770caff149eb","subject":"Error contract","status":"open","region":"eu","participants":["qa-1db03078212d","qa-826c70e1f511"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.008246993Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-2b13f8f4-1de5-41c0-85b7-5b3fb366dbb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b13f8f4-1de5-41c0-85b7-5b3fb366dbb1
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b13f8f4-1de5-41c0-85b7-5b3fb366dbb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-2b13f8f4-1de5-41c0-85b7-5b3fb366dbb1","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d1ef50c7-416a-43a7-b64b-7a63aa4a3f63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1ef50c7-416a-43a7-b64b-7a63aa4a3f63
Content-Type: application/json

--- request body ---
{"handle":"qa-826c70e1f511","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1ef50c7-416a-43a7-b64b-7a63aa4a3f63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6d7ef247-a28b-42e1-b8de-37ba50c0131d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c20a5492-7237-4659-8188-d4aa54b055b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c20a5492-7237-4659-8188-d4aa54b055b0
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c20a5492-7237-4659-8188-d4aa54b055b0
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
correlation: qa-e17b790f-88f0-4f35-ac23-20030ce3dedd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e17b790f-88f0-4f35-ac23-20030ce3dedd
Content-Type: application/json

--- request body ---
{"handle":"qa-826c70e1f511","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e17b790f-88f0-4f35-ac23-20030ce3dedd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e17b790f-88f0-4f35-ac23-20030ce3dedd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e8679683-6edf-45cd-b3fd-724214f0cd7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8679683-6edf-45cd-b3fd-724214f0cd7d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e8679683-6edf-45cd-b3fd-724214f0cd7d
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b3de245a-5359-44c8-a8e9-a2e172cfac97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3de245a-5359-44c8-a8e9-a2e172cfac97
Content-Type: application/json

--- request body ---
{"handle":"qa-1db03078212d","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3de245a-5359-44c8-a8e9-a2e172cfac97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3de245a-5359-44c8-a8e9-a2e172cfac97"}
```
