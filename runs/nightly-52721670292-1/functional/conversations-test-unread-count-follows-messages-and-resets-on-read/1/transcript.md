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
| 1 | `POST /v1/accounts` | 201 | 343 | `qa-631b1ff4-af95-495c-9b3b-3a6b75ce4a31` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-f079c1aa-e055-4725-87cc-13da4702a369` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-1ace9aca-fcbc-4ccf-9436-071927f5e9d3` |
| 4 | `POST /v1/conversations` | 201 | 53 | `qa-c2941594-bc1c-46c6-beb5-196cbaa00a53` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-3507ef25-d474-4621-a178-485898ce2b19` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-fcbe4216-171e-4a5a-9b4f-47a54fce47e8` |
| 7 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-6604bed6-9420-4385-b1e2-8e03afb4b9e1` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 26 | `qa-51083b36-9703-43e5-9e4c-92f332d86c6c` |
| 9 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-6db354e5-5ec3-40cb-a7e3-f423285094dd` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-6edc43c9-8e37-42fd-90af-3d3066803356` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-d20f34a0-03f9-488a-8b28-7f359c53bd86` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e1e34b2f-1651-41c2-9284-a592dfa69ab4` |
| 13 | `POST /v1/auth/token` | 401 | 7 | `qa-36db1cc5-fb3f-4252-98aa-46bf30817349` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-631b1ff4-af95-495c-9b3b-3a6b75ce4a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-631b1ff4-af95-495c-9b3b-3a6b75ce4a31
Content-Type: application/json

--- request body ---
{"handle":"qa-8e46a3c8452f","displayName":"QA 8e46a3c8452f","password":"****","region":"eu"}

--- response: 201 in 343 ms ---
Date: Wed, 30 Dec 2026 09:31:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-631b1ff4-af95-495c-9b3b-3a6b75ce4a31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-8e46a3c8452f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c63a44f9-d1c0-41e3-821f-fef650df2059","handle":"qa-8e46a3c8452f","displayName":"QA 8e46a3c8452f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:13.852307058Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f079c1aa-e055-4725-87cc-13da4702a369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f079c1aa-e055-4725-87cc-13da4702a369
Content-Type: application/json

--- request body ---
{"handle":"qa-b46980d5e1ab","displayName":"QA b46980d5e1ab","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f079c1aa-e055-4725-87cc-13da4702a369
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-b46980d5e1ab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63c8a34d-b559-4764-850a-ca0b42f60d34","handle":"qa-b46980d5e1ab","displayName":"QA b46980d5e1ab","region":"eu","role":"user","createdAt":"2026-12-30T09:31:14.172333188Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1ace9aca-fcbc-4ccf-9436-071927f5e9d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ace9aca-fcbc-4ccf-9436-071927f5e9d3
Content-Type: application/json

--- request body ---
{"handle":"qa-8e46a3c8452f","password":"****"}

--- response: 200 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ace9aca-fcbc-4ccf-9436-071927f5e9d3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c63a44f9-d1c0-41e3-821f-fef650df2059"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c2941594-bc1c-46c6-beb5-196cbaa00a53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2941594-bc1c-46c6-beb5-196cbaa00a53
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b46980d5e1ab","subject":"Updates","message":"First"}

--- response: 201 in 53 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2941594-bc1c-46c6-beb5-196cbaa00a53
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
Location: /v1/conversations/cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb","subject":"Updates","status":"open","region":"eu","participants":["qa-8e46a3c8452f","qa-b46980d5e1ab"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:14.303399549Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb/messages
correlation: qa-3507ef25-d474-4621-a178-485898ce2b19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3507ef25-d474-4621-a178-485898ce2b19
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-3507ef25-d474-4621-a178-485898ce2b19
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

{"id":"msg_21689bae-3f5c-4195-b0fe-1524ac2b602c","conversationId":"cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb","sender":"qa-8e46a3c8452f","body":"Second","createdAt":"2026-12-30T09:31:14.432914280Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fcbe4216-171e-4a5a-9b4f-47a54fce47e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcbe4216-171e-4a5a-9b4f-47a54fce47e8
Content-Type: application/json

--- request body ---
{"handle":"qa-b46980d5e1ab","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcbe4216-171e-4a5a-9b4f-47a54fce47e8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63c8a34d-b559-4764-850a-ca0b42f60d34"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb
correlation: qa-6604bed6-9420-4385-b1e2-8e03afb4b9e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6604bed6-9420-4385-b1e2-8e03afb4b9e1
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-6604bed6-9420-4385-b1e2-8e03afb4b9e1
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

{"id":"cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb","subject":"Updates","status":"open","region":"eu","participants":["qa-8e46a3c8452f","qa-b46980d5e1ab"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-30T09:31:14.303399549Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb/read
correlation: qa-51083b36-9703-43e5-9e4c-92f332d86c6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51083b36-9703-43e5-9e4c-92f332d86c6c
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-51083b36-9703-43e5-9e4c-92f332d86c6c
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

{"conversationId":"cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb
correlation: qa-6db354e5-5ec3-40cb-a7e3-f423285094dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6db354e5-5ec3-40cb-a7e3-f423285094dd
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-6db354e5-5ec3-40cb-a7e3-f423285094dd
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

{"id":"cnv_ee3d3830-b192-46d6-9e63-1e09bfa284eb","subject":"Updates","status":"open","region":"eu","participants":["qa-8e46a3c8452f","qa-b46980d5e1ab"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-30T09:31:14.303399549Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6edc43c9-8e37-42fd-90af-3d3066803356

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6edc43c9-8e37-42fd-90af-3d3066803356
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6edc43c9-8e37-42fd-90af-3d3066803356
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
correlation: qa-d20f34a0-03f9-488a-8b28-7f359c53bd86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d20f34a0-03f9-488a-8b28-7f359c53bd86
Content-Type: application/json

--- request body ---
{"handle":"qa-b46980d5e1ab","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d20f34a0-03f9-488a-8b28-7f359c53bd86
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d20f34a0-03f9-488a-8b28-7f359c53bd86"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1e34b2f-1651-41c2-9284-a592dfa69ab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1e34b2f-1651-41c2-9284-a592dfa69ab4
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1e34b2f-1651-41c2-9284-a592dfa69ab4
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
correlation: qa-36db1cc5-fb3f-4252-98aa-46bf30817349

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36db1cc5-fb3f-4252-98aa-46bf30817349
Content-Type: application/json

--- request body ---
{"handle":"qa-8e46a3c8452f","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36db1cc5-fb3f-4252-98aa-46bf30817349
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36db1cc5-fb3f-4252-98aa-46bf30817349"}
```
