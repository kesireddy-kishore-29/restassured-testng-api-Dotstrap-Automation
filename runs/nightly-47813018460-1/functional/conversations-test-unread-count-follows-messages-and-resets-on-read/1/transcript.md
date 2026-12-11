# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 341 | `qa-7fe35282-c1f4-4dd8-b20b-59d52e1169da` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-f5608388-3d6f-4430-9830-f054aee4275d` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-2c2cc3b4-beb6-4cc4-a678-cea8fdf69bdd` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-0cfb5c6c-0e32-483d-b199-e3d083ce7a99` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 48 | `qa-c76642a0-3653-4b47-83eb-2ea2ce13fa01` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-55bb2baa-7666-4196-a057-1bd229499a00` |
| 7 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-ea10f0e8-933b-4897-9e4d-6fa8e2e8db5e` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-d5a48614-c2c4-47fa-950a-87424eafc1ab` |
| 9 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-d21c8992-8f56-4320-945a-d70833a3fff5` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-2c992155-225a-47d7-9536-a634203a8710` |
| 11 | `POST /v1/auth/token` | 401 | 16 | `qa-a1ecad78-6e67-47a8-90ed-c53b3d323864` |
| 12 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-20e96498-e1ca-4f4b-9f6c-4adabe5f74f7` |
| 13 | `POST /v1/auth/token` | 401 | 4 | `qa-25763748-4013-41f3-825c-3300e2269280` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7fe35282-c1f4-4dd8-b20b-59d52e1169da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fe35282-c1f4-4dd8-b20b-59d52e1169da
Content-Type: application/json

--- request body ---
{"handle":"qa-5c036bef84da","displayName":"QA 5c036bef84da","password":"****","region":"eu"}

--- response: 201 in 341 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fe35282-c1f4-4dd8-b20b-59d52e1169da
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
Location: /v1/accounts/qa-5c036bef84da
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf9205d7-71ac-430a-a139-923eee135e99","handle":"qa-5c036bef84da","displayName":"QA 5c036bef84da","region":"eu","role":"user","createdAt":"2026-12-07T11:44:47.378570703Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f5608388-3d6f-4430-9830-f054aee4275d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5608388-3d6f-4430-9830-f054aee4275d
Content-Type: application/json

--- request body ---
{"handle":"qa-59e9fe1d556a","displayName":"QA 59e9fe1d556a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5608388-3d6f-4430-9830-f054aee4275d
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
Location: /v1/accounts/qa-59e9fe1d556a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1d5489a-60b3-467a-81d5-7b9330eba924","handle":"qa-59e9fe1d556a","displayName":"QA 59e9fe1d556a","region":"eu","role":"user","createdAt":"2026-12-07T11:44:47.669849976Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2c2cc3b4-beb6-4cc4-a678-cea8fdf69bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c2cc3b4-beb6-4cc4-a678-cea8fdf69bdd
Content-Type: application/json

--- request body ---
{"handle":"qa-5c036bef84da","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c2cc3b4-beb6-4cc4-a678-cea8fdf69bdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf9205d7-71ac-430a-a139-923eee135e99"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0cfb5c6c-0e32-483d-b199-e3d083ce7a99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cfb5c6c-0e32-483d-b199-e3d083ce7a99
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-59e9fe1d556a","subject":"Updates","message":"First"}

--- response: 201 in 41 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cfb5c6c-0e32-483d-b199-e3d083ce7a99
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
Location: /v1/conversations/cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c","subject":"Updates","status":"open","region":"eu","participants":["qa-5c036bef84da","qa-59e9fe1d556a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:47.779848611Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c/messages
correlation: qa-c76642a0-3653-4b47-83eb-2ea2ce13fa01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c76642a0-3653-4b47-83eb-2ea2ce13fa01
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 48 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-c76642a0-3653-4b47-83eb-2ea2ce13fa01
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
Content-Length: 197

{"id":"msg_4cd0cf0a-61b1-4819-9f05-cf20f7c2a4f3","conversationId":"cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c","sender":"qa-5c036bef84da","body":"Second","createdAt":"2026-12-07T11:44:47.871531353Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-55bb2baa-7666-4196-a057-1bd229499a00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55bb2baa-7666-4196-a057-1bd229499a00
Content-Type: application/json

--- request body ---
{"handle":"qa-59e9fe1d556a","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-55bb2baa-7666-4196-a057-1bd229499a00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1d5489a-60b3-467a-81d5-7b9330eba924"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c
correlation: qa-ea10f0e8-933b-4897-9e4d-6fa8e2e8db5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea10f0e8-933b-4897-9e4d-6fa8e2e8db5e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea10f0e8-933b-4897-9e4d-6fa8e2e8db5e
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c","subject":"Updates","status":"open","region":"eu","participants":["qa-5c036bef84da","qa-59e9fe1d556a"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-07T11:44:47.779848611Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c/read
correlation: qa-d5a48614-c2c4-47fa-950a-87424eafc1ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5a48614-c2c4-47fa-950a-87424eafc1ab
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5a48614-c2c4-47fa-950a-87424eafc1ab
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
Content-Length: 77

{"conversationId":"cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c
correlation: qa-d21c8992-8f56-4320-945a-d70833a3fff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d21c8992-8f56-4320-945a-d70833a3fff5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-d21c8992-8f56-4320-945a-d70833a3fff5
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
Content-Length: 230

{"id":"cnv_4d2155d1-7a7e-4d16-a64c-508d3aab8a1c","subject":"Updates","status":"open","region":"eu","participants":["qa-5c036bef84da","qa-59e9fe1d556a"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-07T11:44:47.779848611Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2c992155-225a-47d7-9536-a634203a8710

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c992155-225a-47d7-9536-a634203a8710
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2c992155-225a-47d7-9536-a634203a8710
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
correlation: qa-a1ecad78-6e67-47a8-90ed-c53b3d323864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1ecad78-6e67-47a8-90ed-c53b3d323864
Content-Type: application/json

--- request body ---
{"handle":"qa-59e9fe1d556a","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1ecad78-6e67-47a8-90ed-c53b3d323864
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1ecad78-6e67-47a8-90ed-c53b3d323864"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20e96498-e1ca-4f4b-9f6c-4adabe5f74f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20e96498-e1ca-4f4b-9f6c-4adabe5f74f7
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20e96498-e1ca-4f4b-9f6c-4adabe5f74f7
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-25763748-4013-41f3-825c-3300e2269280

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25763748-4013-41f3-825c-3300e2269280
Content-Type: application/json

--- request body ---
{"handle":"qa-5c036bef84da","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25763748-4013-41f3-825c-3300e2269280
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25763748-4013-41f3-825c-3300e2269280"}
```
