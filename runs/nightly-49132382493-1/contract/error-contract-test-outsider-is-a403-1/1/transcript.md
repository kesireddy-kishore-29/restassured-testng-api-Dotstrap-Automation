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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-9ced19d3-56c6-496d-8ae9-52374d77986d` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-1c69b52c-d2b9-4bf4-9591-0f964119f74a` |
| 3 | `POST /v1/accounts` | 201 | 34 | `qa-c096f6c8-375e-48eb-a72c-18f6a8074cdb` |
| 4 | `POST /v1/auth/token` | 200 | 26 | `qa-4f5dc55a-0e76-4813-8fa5-1c8584e802af` |
| 5 | `POST /v1/conversations` | 201 | 18 | `qa-8c6f6699-5f73-474f-8efa-15a1cc120cb7` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-0b92264c-600a-4164-b6f1-1eebb899d9b5` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 21 | `qa-f0349458-16a5-46b4-b2bf-2ffdf1619743` |
| 8 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-76332897-47ef-494e-bb59-b9b57bce3586` |
| 9 | `POST /v1/auth/token` | 401 | 28 | `qa-14c14248-ba1c-40b3-aac1-1ded4213e21c` |
| 10 | `POST /v1/auth/token` | 200 | 36 | `qa-8a3cb97f-5f03-4c5f-8309-795de24d1c2a` |
| 11 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-b456cf5b-3756-47bd-aa8c-afb9c5a93dec` |
| 12 | `POST /v1/auth/token` | 401 | 39 | `qa-e95bdebb-2368-4051-81d0-800da74af190` |
| 13 | `DELETE /v1/accounts/me` | 204 | 62 | `qa-8cbc2fed-c55b-41b2-a650-1e0c9172bdc9` |
| 14 | `POST /v1/auth/token` | 401 | 35 | `qa-8bf10bd0-9818-4bc0-a699-a8e8698c593c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9ced19d3-56c6-496d-8ae9-52374d77986d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ced19d3-56c6-496d-8ae9-52374d77986d
Content-Type: application/json

--- request body ---
{"handle":"qa-5c46cc5ff6a4","displayName":"QA 5c46cc5ff6a4","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ced19d3-56c6-496d-8ae9-52374d77986d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Location: /v1/accounts/qa-5c46cc5ff6a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d0bf3681-bab1-48e7-a8a0-01611bf944b5","handle":"qa-5c46cc5ff6a4","displayName":"QA 5c46cc5ff6a4","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.562074763Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1c69b52c-d2b9-4bf4-9591-0f964119f74a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c69b52c-d2b9-4bf4-9591-0f964119f74a
Content-Type: application/json

--- request body ---
{"handle":"qa-17ddaa26eb8b","displayName":"QA 17ddaa26eb8b","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c69b52c-d2b9-4bf4-9591-0f964119f74a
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
Location: /v1/accounts/qa-17ddaa26eb8b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce697697-986c-49f7-a877-762e63e713b3","handle":"qa-17ddaa26eb8b","displayName":"QA 17ddaa26eb8b","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.616115445Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c096f6c8-375e-48eb-a72c-18f6a8074cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c096f6c8-375e-48eb-a72c-18f6a8074cdb
Content-Type: application/json

--- request body ---
{"handle":"qa-0c2b7661dc5e","displayName":"QA 0c2b7661dc5e","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c096f6c8-375e-48eb-a72c-18f6a8074cdb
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
Location: /v1/accounts/qa-0c2b7661dc5e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ebd0ba56-e8f5-434c-89a1-65b4f70bd5f9","handle":"qa-0c2b7661dc5e","displayName":"QA 0c2b7661dc5e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.665745865Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4f5dc55a-0e76-4813-8fa5-1c8584e802af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f5dc55a-0e76-4813-8fa5-1c8584e802af
Content-Type: application/json

--- request body ---
{"handle":"qa-5c46cc5ff6a4","password":"****"}

--- response: 200 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f5dc55a-0e76-4813-8fa5-1c8584e802af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d0bf3681-bab1-48e7-a8a0-01611bf944b5"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-8c6f6699-5f73-474f-8efa-15a1cc120cb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c6f6699-5f73-474f-8efa-15a1cc120cb7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-17ddaa26eb8b","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c6f6699-5f73-474f-8efa-15a1cc120cb7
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
Location: /v1/conversations/cnv_77c9ce0f-02c7-4972-ab0b-5e60d6774166
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_77c9ce0f-02c7-4972-ab0b-5e60d6774166","subject":"Error contract","status":"open","region":"eu","participants":["qa-5c46cc5ff6a4","qa-17ddaa26eb8b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.747359184Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0b92264c-600a-4164-b6f1-1eebb899d9b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b92264c-600a-4164-b6f1-1eebb899d9b5
Content-Type: application/json

--- request body ---
{"handle":"qa-0c2b7661dc5e","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b92264c-600a-4164-b6f1-1eebb899d9b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebd0ba56-e8f5-434c-89a1-65b4f70bd5f9"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_77c9ce0f-02c7-4972-ab0b-5e60d6774166/messages
correlation: qa-f0349458-16a5-46b4-b2bf-2ffdf1619743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0349458-16a5-46b4-b2bf-2ffdf1619743
Content-Type: application/json

--- response: 403 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0349458-16a5-46b4-b2bf-2ffdf1619743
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_77c9ce0f-02c7-4972-ab0b-5e60d6774166/messages","correlationId":"qa-f0349458-16a5-46b4-b2bf-2ffdf1619743"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-76332897-47ef-494e-bb59-b9b57bce3586

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76332897-47ef-494e-bb59-b9b57bce3586
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-76332897-47ef-494e-bb59-b9b57bce3586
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
correlation: qa-14c14248-ba1c-40b3-aac1-1ded4213e21c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14c14248-ba1c-40b3-aac1-1ded4213e21c
Content-Type: application/json

--- request body ---
{"handle":"qa-0c2b7661dc5e","password":"****"}

--- response: 401 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14c14248-ba1c-40b3-aac1-1ded4213e21c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14c14248-ba1c-40b3-aac1-1ded4213e21c"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8a3cb97f-5f03-4c5f-8309-795de24d1c2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a3cb97f-5f03-4c5f-8309-795de24d1c2a
Content-Type: application/json

--- request body ---
{"handle":"qa-17ddaa26eb8b","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a3cb97f-5f03-4c5f-8309-795de24d1c2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce697697-986c-49f7-a877-762e63e713b3"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b456cf5b-3756-47bd-aa8c-afb9c5a93dec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b456cf5b-3756-47bd-aa8c-afb9c5a93dec
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b456cf5b-3756-47bd-aa8c-afb9c5a93dec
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
correlation: qa-e95bdebb-2368-4051-81d0-800da74af190

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e95bdebb-2368-4051-81d0-800da74af190
Content-Type: application/json

--- request body ---
{"handle":"qa-17ddaa26eb8b","password":"****"}

--- response: 401 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e95bdebb-2368-4051-81d0-800da74af190
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e95bdebb-2368-4051-81d0-800da74af190"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8cbc2fed-c55b-41b2-a650-1e0c9172bdc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cbc2fed-c55b-41b2-a650-1e0c9172bdc9
Content-Type: application/json

--- response: 204 in 62 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8cbc2fed-c55b-41b2-a650-1e0c9172bdc9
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-8bf10bd0-9818-4bc0-a699-a8e8698c593c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bf10bd0-9818-4bc0-a699-a8e8698c593c
Content-Type: application/json

--- request body ---
{"handle":"qa-5c46cc5ff6a4","password":"****"}

--- response: 401 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bf10bd0-9818-4bc0-a699-a8e8698c593c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8bf10bd0-9818-4bc0-a699-a8e8698c593c"}
```
