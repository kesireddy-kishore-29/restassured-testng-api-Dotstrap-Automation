# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 338 | `qa-3e2d766c-a3d8-4b26-9bf3-0fdba0a3d2e7` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-e2497429-52cd-4b74-8e8d-1bfc390fd0eb` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-a61ecf70-3abc-45a4-8a83-e95ad7354ddc` |
| 4 | `POST /v1/conversations` | 201 | 47 | `qa-ca1634e9-e650-44c6-b0d9-375a2c9492bb` |
| 5 | `POST /v1/auth/token` | 200 | 13 | `qa-a6397570-66b5-4e32-88df-9e4c7f7e3fa7` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-60226781-5693-44bd-854d-247cbbd1adb2` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 11 | `qa-9301236e-bfb3-423e-b787-f770502a9505` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ddc6296c-9049-4bc7-8e19-344da24b0cc3` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-3949730b-c4b1-4a8d-a12d-1240a94857f1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-ebd3fd10-7729-450d-a039-73da194296c2` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-15667d50-e1ab-4e45-a7d0-7d8b404b53e1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3e2d766c-a3d8-4b26-9bf3-0fdba0a3d2e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e2d766c-a3d8-4b26-9bf3-0fdba0a3d2e7
Content-Type: application/json

--- request body ---
{"handle":"qa-e6d47ad1ec66","displayName":"QA e6d47ad1ec66","password":"****","region":"eu"}

--- response: 201 in 338 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e2d766c-a3d8-4b26-9bf3-0fdba0a3d2e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-e6d47ad1ec66
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47e54d4e-a834-4161-b808-e79e0e5bfedc","handle":"qa-e6d47ad1ec66","displayName":"QA e6d47ad1ec66","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.411583751Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e2497429-52cd-4b74-8e8d-1bfc390fd0eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2497429-52cd-4b74-8e8d-1bfc390fd0eb
Content-Type: application/json

--- request body ---
{"handle":"qa-547d426aa6e0","displayName":"QA 547d426aa6e0","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2497429-52cd-4b74-8e8d-1bfc390fd0eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-547d426aa6e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ff98e572-605d-41a0-9a3a-86e4be6517a8","handle":"qa-547d426aa6e0","displayName":"QA 547d426aa6e0","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.686025755Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a61ecf70-3abc-45a4-8a83-e95ad7354ddc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a61ecf70-3abc-45a4-8a83-e95ad7354ddc
Content-Type: application/json

--- request body ---
{"handle":"qa-e6d47ad1ec66","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a61ecf70-3abc-45a4-8a83-e95ad7354ddc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47e54d4e-a834-4161-b808-e79e0e5bfedc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ca1634e9-e650-44c6-b0d9-375a2c9492bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca1634e9-e650-44c6-b0d9-375a2c9492bb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-547d426aa6e0","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 47 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca1634e9-e650-44c6-b0d9-375a2c9492bb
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
Location: /v1/conversations/cnv_f041349d-337a-4675-9b65-f6553aec66ea
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_f041349d-337a-4675-9b65-f6553aec66ea","subject":"Lunch?","status":"open","region":"eu","participants":["qa-e6d47ad1ec66","qa-547d426aa6e0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:24.843680258Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a6397570-66b5-4e32-88df-9e4c7f7e3fa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6397570-66b5-4e32-88df-9e4c7f7e3fa7
Content-Type: application/json

--- request body ---
{"handle":"qa-547d426aa6e0","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6397570-66b5-4e32-88df-9e4c7f7e3fa7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ff98e572-605d-41a0-9a3a-86e4be6517a8"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_f041349d-337a-4675-9b65-f6553aec66ea/messages
correlation: qa-60226781-5693-44bd-854d-247cbbd1adb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60226781-5693-44bd-854d-247cbbd1adb2
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-60226781-5693-44bd-854d-247cbbd1adb2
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
Content-Length: 203

{"id":"msg_3deb2870-56c3-41a1-9f06-404153c1b709","conversationId":"cnv_f041349d-337a-4675-9b65-f6553aec66ea","sender":"qa-547d426aa6e0","body":"Friday works","createdAt":"2026-12-15T21:50:24.937388452Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_f041349d-337a-4675-9b65-f6553aec66ea/messages
correlation: qa-9301236e-bfb3-423e-b787-f770502a9505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9301236e-bfb3-423e-b787-f770502a9505
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9301236e-bfb3-423e-b787-f770502a9505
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
Content-Length: 432

{"items":[{"id":"msg_4a6133f4-8cd3-4102-ae20-be4074552a06","conversationId":"cnv_f041349d-337a-4675-9b65-f6553aec66ea","sender":"qa-e6d47ad1ec66","body":"Free on Friday?","createdAt":"2026-12-15T21:50:24.843922740Z"},{"id":"msg_3deb2870-56c3-41a1-9f06-404153c1b709","conversationId":"cnv_f041349d-337a-4675-9b65-f6553aec66ea","sender":"qa-547d426aa6e0","body":"Friday works","createdAt":"2026-12-15T21:50:24.937388452Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ddc6296c-9049-4bc7-8e19-344da24b0cc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddc6296c-9049-4bc7-8e19-344da24b0cc3
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ddc6296c-9049-4bc7-8e19-344da24b0cc3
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
correlation: qa-3949730b-c4b1-4a8d-a12d-1240a94857f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3949730b-c4b1-4a8d-a12d-1240a94857f1
Content-Type: application/json

--- request body ---
{"handle":"qa-547d426aa6e0","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3949730b-c4b1-4a8d-a12d-1240a94857f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3949730b-c4b1-4a8d-a12d-1240a94857f1"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ebd3fd10-7729-450d-a039-73da194296c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebd3fd10-7729-450d-a039-73da194296c2
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ebd3fd10-7729-450d-a039-73da194296c2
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-15667d50-e1ab-4e45-a7d0-7d8b404b53e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15667d50-e1ab-4e45-a7d0-7d8b404b53e1
Content-Type: application/json

--- request body ---
{"handle":"qa-e6d47ad1ec66","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15667d50-e1ab-4e45-a7d0-7d8b404b53e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15667d50-e1ab-4e45-a7d0-7d8b404b53e1"}
```
