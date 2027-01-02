# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-a729f1c0-de8c-4a30-8697-189db61a6879` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-72bb63d5-c965-4fd3-857d-7a65e546bbe5` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-92da4080-9c93-4645-a7af-dbc146637bec` |
| 4 | `POST /v1/conversations` | 201 | 3 | `qa-02c266ab-fa0a-4e27-a973-52d735ca911c` |
| 5 | `GET /v1/conversations` | 200 | 10 | `qa-66c4128e-7689-4588-9a0a-a25ee9e7facc` |
| 6 | `GET /v1/conversations/{id}` | 200 | 18 | `qa-bf4b3d54-940e-48b4-b12d-f828f6e2bf57` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-350e4520-6047-44ce-8773-2f656e656116` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 4 | `qa-aab2e06d-722f-4a9d-b8a0-ec5a1becfdb4` |
| 9 | `POST /v1/auth/token` | 200 | 19 | `qa-0e040584-f517-4de3-8df9-dc4919f4b39f` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 5 | `qa-e54859d2-3c73-473c-9acc-6f267adf1a7f` |
| 11 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-304ae5d4-7ac4-44bf-ab0b-5e97ef075dea` |
| 12 | `POST /v1/auth/token` | 401 | 6 | `qa-a0ccb0c2-09a2-48f4-9763-a545b7ec3f56` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-5e53e229-8bdc-48c7-9e4d-5edadac70d11` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-7e00429a-cb3f-436e-8ace-06ce84008811` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a729f1c0-de8c-4a30-8697-189db61a6879

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a729f1c0-de8c-4a30-8697-189db61a6879
Content-Type: application/json

--- request body ---
{"handle":"qa-7ea571cd48d6","displayName":"QA 7ea571cd48d6","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a729f1c0-de8c-4a30-8697-189db61a6879
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 6
Location: /v1/accounts/qa-7ea571cd48d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a0f8f973-9c7f-4fca-bf81-3fea69a56766","handle":"qa-7ea571cd48d6","displayName":"QA 7ea571cd48d6","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.385641693Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-72bb63d5-c965-4fd3-857d-7a65e546bbe5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72bb63d5-c965-4fd3-857d-7a65e546bbe5
Content-Type: application/json

--- request body ---
{"handle":"qa-7b9e9c287b47","displayName":"QA 7b9e9c287b47","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-72bb63d5-c965-4fd3-857d-7a65e546bbe5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 6
Location: /v1/accounts/qa-7b9e9c287b47
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6654c9c-c9ef-4fd0-b71e-7496bb429ab3","handle":"qa-7b9e9c287b47","displayName":"QA 7b9e9c287b47","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.403183829Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-92da4080-9c93-4645-a7af-dbc146637bec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92da4080-9c93-4645-a7af-dbc146637bec
Content-Type: application/json

--- request body ---
{"handle":"qa-7ea571cd48d6","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-92da4080-9c93-4645-a7af-dbc146637bec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a0f8f973-9c7f-4fca-bf81-3fea69a56766"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-02c266ab-fa0a-4e27-a973-52d735ca911c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02c266ab-fa0a-4e27-a973-52d735ca911c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7b9e9c287b47","subject":"Contract check","message":"Hello"}

--- response: 201 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-02c266ab-fa0a-4e27-a973-52d735ca911c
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
Location: /v1/conversations/cnv_eb71bbf3-3202-4316-b26d-e1baf8624063
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eb71bbf3-3202-4316-b26d-e1baf8624063","subject":"Contract check","status":"open","region":"eu","participants":["qa-7ea571cd48d6","qa-7b9e9c287b47"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.432622096Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-66c4128e-7689-4588-9a0a-a25ee9e7facc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66c4128e-7689-4588-9a0a-a25ee9e7facc
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-66c4128e-7689-4588-9a0a-a25ee9e7facc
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
Content-Length: 259

{"items":[{"id":"cnv_eb71bbf3-3202-4316-b26d-e1baf8624063","subject":"Contract check","status":"open","region":"eu","participants":["qa-7ea571cd48d6","qa-7b9e9c287b47"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.432622096Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_eb71bbf3-3202-4316-b26d-e1baf8624063
correlation: qa-bf4b3d54-940e-48b4-b12d-f828f6e2bf57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf4b3d54-940e-48b4-b12d-f828f6e2bf57
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf4b3d54-940e-48b4-b12d-f828f6e2bf57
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eb71bbf3-3202-4316-b26d-e1baf8624063","subject":"Contract check","status":"open","region":"eu","participants":["qa-7ea571cd48d6","qa-7b9e9c287b47"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.432622096Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_eb71bbf3-3202-4316-b26d-e1baf8624063/messages
correlation: qa-350e4520-6047-44ce-8773-2f656e656116

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-350e4520-6047-44ce-8773-2f656e656116
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-350e4520-6047-44ce-8773-2f656e656116
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 197

{"id":"msg_d37f4ab3-0f76-4a11-bbf0-039b5b56eacf","conversationId":"cnv_eb71bbf3-3202-4316-b26d-e1baf8624063","sender":"qa-7ea571cd48d6","body":"Second","createdAt":"2026-12-29T09:44:24.513768123Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_eb71bbf3-3202-4316-b26d-e1baf8624063/messages
correlation: qa-aab2e06d-722f-4a9d-b8a0-ec5a1becfdb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aab2e06d-722f-4a9d-b8a0-ec5a1becfdb4
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-aab2e06d-722f-4a9d-b8a0-ec5a1becfdb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_34b177ed-a8ea-4ba4-a261-f4ed4de3780c","conversationId":"cnv_eb71bbf3-3202-4316-b26d-e1baf8624063","sender":"qa-7ea571cd48d6","body":"Hello","createdAt":"2026-12-29T09:44:24.432627915Z"},{"id":"msg_d37f4ab3-0f76-4a11-bbf0-039b5b56eacf","conversationId":"cnv_eb71bbf3-3202-4316-b26d-e1baf8624063","sender":"qa-7ea571cd48d6","body":"Second","createdAt":"2026-12-29T09:44:24.513768123Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-0e040584-f517-4de3-8df9-dc4919f4b39f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e040584-f517-4de3-8df9-dc4919f4b39f
Content-Type: application/json

--- request body ---
{"handle":"qa-7b9e9c287b47","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e040584-f517-4de3-8df9-dc4919f4b39f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6654c9c-c9ef-4fd0-b71e-7496bb429ab3"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_eb71bbf3-3202-4316-b26d-e1baf8624063/read
correlation: qa-e54859d2-3c73-473c-9acc-6f267adf1a7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e54859d2-3c73-473c-9acc-6f267adf1a7f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e54859d2-3c73-473c-9acc-6f267adf1a7f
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
Content-Length: 77

{"conversationId":"cnv_eb71bbf3-3202-4316-b26d-e1baf8624063","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-304ae5d4-7ac4-44bf-ab0b-5e97ef075dea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-304ae5d4-7ac4-44bf-ab0b-5e97ef075dea
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-304ae5d4-7ac4-44bf-ab0b-5e97ef075dea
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-a0ccb0c2-09a2-48f4-9763-a545b7ec3f56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0ccb0c2-09a2-48f4-9763-a545b7ec3f56
Content-Type: application/json

--- request body ---
{"handle":"qa-7b9e9c287b47","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0ccb0c2-09a2-48f4-9763-a545b7ec3f56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0ccb0c2-09a2-48f4-9763-a545b7ec3f56"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5e53e229-8bdc-48c7-9e4d-5edadac70d11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e53e229-8bdc-48c7-9e4d-5edadac70d11
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5e53e229-8bdc-48c7-9e4d-5edadac70d11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-7e00429a-cb3f-436e-8ace-06ce84008811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e00429a-cb3f-436e-8ace-06ce84008811
Content-Type: application/json

--- request body ---
{"handle":"qa-7ea571cd48d6","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e00429a-cb3f-436e-8ace-06ce84008811
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7e00429a-cb3f-436e-8ace-06ce84008811"}
```
