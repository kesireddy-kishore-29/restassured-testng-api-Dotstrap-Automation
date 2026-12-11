# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-bc32f6d8-d7b6-4a40-89a7-031000491910` |
| 2 | `POST /v1/accounts` | 201 | 7 | `qa-e02c7643-bc1d-4462-90a7-a60cb2adf1f6` |
| 3 | `POST /v1/accounts` | 201 | 19 | `qa-8c3dba68-c202-4bc9-ba1b-fe99316fd055` |
| 4 | `POST /v1/auth/token` | 200 | 27 | `qa-80d2f9d2-c101-462c-a53f-f59b88b5bc3d` |
| 5 | `POST /v1/conversations` | 201 | 6 | `qa-db46d993-ee0e-49da-b6c6-5cc39ad4554c` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-430aff38-fc37-4e5b-8587-b3e487874e93` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 5 | `qa-5222b79e-4d49-4b7b-b211-566d487d2618` |
| 8 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-4b3ab6d7-b1a9-40a3-80f4-7a6ff40cb482` |
| 9 | `POST /v1/auth/token` | 401 | 26 | `qa-4ac8649b-17f4-4408-a449-8765504cc80d` |
| 10 | `POST /v1/auth/token` | 200 | 43 | `qa-7338b208-d7f1-444a-a06d-4f463b203b92` |
| 11 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f2153613-0ec9-489c-adfb-c5823401903b` |
| 12 | `POST /v1/auth/token` | 401 | 34 | `qa-402eb3e7-1bbc-4a78-9490-a91e27e109c2` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-0f0d12e5-5f8e-4a2b-a75d-98d7aa8ec62a` |
| 14 | `POST /v1/auth/token` | 401 | 16 | `qa-694875c7-1e03-4b82-aa60-9b282bc8f66c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc32f6d8-d7b6-4a40-89a7-031000491910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc32f6d8-d7b6-4a40-89a7-031000491910
Content-Type: application/json

--- request body ---
{"handle":"qa-499ecd79da9f","displayName":"QA 499ecd79da9f","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc32f6d8-d7b6-4a40-89a7-031000491910
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Location: /v1/accounts/qa-499ecd79da9f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b7b336d-63a5-484b-806c-64ab5587fa32","handle":"qa-499ecd79da9f","displayName":"QA 499ecd79da9f","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.162652074Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e02c7643-bc1d-4462-90a7-a60cb2adf1f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e02c7643-bc1d-4462-90a7-a60cb2adf1f6
Content-Type: application/json

--- request body ---
{"handle":"qa-38a2d251b33e","displayName":"QA 38a2d251b33e","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e02c7643-bc1d-4462-90a7-a60cb2adf1f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Location: /v1/accounts/qa-38a2d251b33e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_350cce34-d85b-4ad9-a0a0-519de7bf0de8","handle":"qa-38a2d251b33e","displayName":"QA 38a2d251b33e","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.175878935Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-8c3dba68-c202-4bc9-ba1b-fe99316fd055

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c3dba68-c202-4bc9-ba1b-fe99316fd055
Content-Type: application/json

--- request body ---
{"handle":"qa-30d5d12470d7","displayName":"QA 30d5d12470d7","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c3dba68-c202-4bc9-ba1b-fe99316fd055
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Location: /v1/accounts/qa-30d5d12470d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2fc55ad6-6343-42f7-bb2e-44e662346ec7","handle":"qa-30d5d12470d7","displayName":"QA 30d5d12470d7","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.186961922Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-80d2f9d2-c101-462c-a53f-f59b88b5bc3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80d2f9d2-c101-462c-a53f-f59b88b5bc3d
Content-Type: application/json

--- request body ---
{"handle":"qa-499ecd79da9f","password":"****"}

--- response: 200 in 27 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-80d2f9d2-c101-462c-a53f-f59b88b5bc3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b7b336d-63a5-484b-806c-64ab5587fa32"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-db46d993-ee0e-49da-b6c6-5cc39ad4554c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db46d993-ee0e-49da-b6c6-5cc39ad4554c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-38a2d251b33e","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-db46d993-ee0e-49da-b6c6-5cc39ad4554c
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
Location: /v1/conversations/cnv_9026c4fa-8b64-4e6f-a8b9-04c370becaf2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9026c4fa-8b64-4e6f-a8b9-04c370becaf2","subject":"Error contract","status":"open","region":"eu","participants":["qa-499ecd79da9f","qa-38a2d251b33e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.253810492Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-430aff38-fc37-4e5b-8587-b3e487874e93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-430aff38-fc37-4e5b-8587-b3e487874e93
Content-Type: application/json

--- request body ---
{"handle":"qa-30d5d12470d7","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-430aff38-fc37-4e5b-8587-b3e487874e93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2fc55ad6-6343-42f7-bb2e-44e662346ec7"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_9026c4fa-8b64-4e6f-a8b9-04c370becaf2/messages
correlation: qa-5222b79e-4d49-4b7b-b211-566d487d2618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5222b79e-4d49-4b7b-b211-566d487d2618
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5222b79e-4d49-4b7b-b211-566d487d2618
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_9026c4fa-8b64-4e6f-a8b9-04c370becaf2/messages","correlationId":"qa-5222b79e-4d49-4b7b-b211-566d487d2618"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b3ab6d7-b1a9-40a3-80f4-7a6ff40cb482

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b3ab6d7-b1a9-40a3-80f4-7a6ff40cb482
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b3ab6d7-b1a9-40a3-80f4-7a6ff40cb482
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-4ac8649b-17f4-4408-a449-8765504cc80d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ac8649b-17f4-4408-a449-8765504cc80d
Content-Type: application/json

--- request body ---
{"handle":"qa-30d5d12470d7","password":"****"}

--- response: 401 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ac8649b-17f4-4408-a449-8765504cc80d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4ac8649b-17f4-4408-a449-8765504cc80d"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7338b208-d7f1-444a-a06d-4f463b203b92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7338b208-d7f1-444a-a06d-4f463b203b92
Content-Type: application/json

--- request body ---
{"handle":"qa-38a2d251b33e","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-7338b208-d7f1-444a-a06d-4f463b203b92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_350cce34-d85b-4ad9-a0a0-519de7bf0de8"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2153613-0ec9-489c-adfb-c5823401903b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2153613-0ec9-489c-adfb-c5823401903b
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2153613-0ec9-489c-adfb-c5823401903b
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-402eb3e7-1bbc-4a78-9490-a91e27e109c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-402eb3e7-1bbc-4a78-9490-a91e27e109c2
Content-Type: application/json

--- request body ---
{"handle":"qa-38a2d251b33e","password":"****"}

--- response: 401 in 34 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-402eb3e7-1bbc-4a78-9490-a91e27e109c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-402eb3e7-1bbc-4a78-9490-a91e27e109c2"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0f0d12e5-5f8e-4a2b-a75d-98d7aa8ec62a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f0d12e5-5f8e-4a2b-a75d-98d7aa8ec62a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0f0d12e5-5f8e-4a2b-a75d-98d7aa8ec62a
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-694875c7-1e03-4b82-aa60-9b282bc8f66c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-694875c7-1e03-4b82-aa60-9b282bc8f66c
Content-Type: application/json

--- request body ---
{"handle":"qa-499ecd79da9f","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-694875c7-1e03-4b82-aa60-9b282bc8f66c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-694875c7-1e03-4b82-aa60-9b282bc8f66c"}
```
