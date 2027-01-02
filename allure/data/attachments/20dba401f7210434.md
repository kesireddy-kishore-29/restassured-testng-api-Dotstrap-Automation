# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-99ae16c9-65e5-43eb-97ee-982406d3d447` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-0887b6a8-526b-4c23-82c4-f4ae5f2365ce` |
| 3 | `POST /v1/accounts` | 201 | 23 | `qa-56f8f40a-4247-4951-b5ca-7e665d0e6800` |
| 4 | `POST /v1/auth/token` | 200 | 18 | `qa-60661351-9925-41db-aed8-1d1f30fa55fc` |
| 5 | `POST /v1/conversations` | 201 | 45 | `qa-86f74051-7861-46c3-8faf-6452734ce18f` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-33c6757c-d81c-4c2d-8d0b-7e4c3c302190` |
| 7 | `GET /v1/conversations/{id}` | 403 | 10 | `qa-76587c6c-5420-422c-bd49-9d52628f9e5e` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-1b648274-cff6-4ba5-880e-2b1c1f7f2cac` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-1d403d7e-1a93-4141-a739-35eff860f488` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-59294c77-7864-4fd7-8594-582c5a33080e` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-3cc11eca-81a2-4a09-9b56-a41863f2a831` |
| 12 | `POST /v1/auth/token` | 200 | 9 | `qa-b4da54a2-852c-4216-9eb6-4d6d3a3610e6` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-33d06bfb-b0cc-4481-b754-9f740e16dfcf` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-4aea365c-3c26-4971-a58d-541b53187b61` |
| 15 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-d0a8c64c-b304-4e9d-94d5-32a2b8c3cd0e` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-4c6d03e5-a8eb-4462-bd04-d8124d60bd66` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-99ae16c9-65e5-43eb-97ee-982406d3d447

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99ae16c9-65e5-43eb-97ee-982406d3d447
Content-Type: application/json

--- request body ---
{"handle":"qa-333fecbec197","displayName":"QA 333fecbec197","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-99ae16c9-65e5-43eb-97ee-982406d3d447
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Location: /v1/accounts/qa-333fecbec197
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7ff5fd2b-e67f-4ea1-af52-49e0779345a6","handle":"qa-333fecbec197","displayName":"QA 333fecbec197","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.696766300Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0887b6a8-526b-4c23-82c4-f4ae5f2365ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0887b6a8-526b-4c23-82c4-f4ae5f2365ce
Content-Type: application/json

--- request body ---
{"handle":"qa-9ff224ed2f63","displayName":"QA 9ff224ed2f63","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0887b6a8-526b-4c23-82c4-f4ae5f2365ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Location: /v1/accounts/qa-9ff224ed2f63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_477375da-8fff-4665-baf2-efcb94ee08ec","handle":"qa-9ff224ed2f63","displayName":"QA 9ff224ed2f63","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.738370564Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-56f8f40a-4247-4951-b5ca-7e665d0e6800

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56f8f40a-4247-4951-b5ca-7e665d0e6800
Content-Type: application/json

--- request body ---
{"handle":"qa-98f2950b3ba7","displayName":"QA 98f2950b3ba7","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-56f8f40a-4247-4951-b5ca-7e665d0e6800
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Location: /v1/accounts/qa-98f2950b3ba7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_724a1382-99f8-4bb7-a885-93d87310c573","handle":"qa-98f2950b3ba7","displayName":"QA 98f2950b3ba7","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.781211788Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-60661351-9925-41db-aed8-1d1f30fa55fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60661351-9925-41db-aed8-1d1f30fa55fc
Content-Type: application/json

--- request body ---
{"handle":"qa-333fecbec197","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-60661351-9925-41db-aed8-1d1f30fa55fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ff5fd2b-e67f-4ea1-af52-49e0779345a6"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-86f74051-7861-46c3-8faf-6452734ce18f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86f74051-7861-46c3-8faf-6452734ce18f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9ff224ed2f63","subject":"Private","message":"Just us"}

--- response: 201 in 45 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-86f74051-7861-46c3-8faf-6452734ce18f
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
Location: /v1/conversations/cnv_94111791-32ca-4cbd-9f03-dc7da674e410
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_94111791-32ca-4cbd-9f03-dc7da674e410","subject":"Private","status":"open","region":"eu","participants":["qa-333fecbec197","qa-9ff224ed2f63"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:41.857425956Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-33c6757c-d81c-4c2d-8d0b-7e4c3c302190

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33c6757c-d81c-4c2d-8d0b-7e4c3c302190
Content-Type: application/json

--- request body ---
{"handle":"qa-98f2950b3ba7","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-33c6757c-d81c-4c2d-8d0b-7e4c3c302190
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_724a1382-99f8-4bb7-a885-93d87310c573"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_94111791-32ca-4cbd-9f03-dc7da674e410
correlation: qa-76587c6c-5420-422c-bd49-9d52628f9e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76587c6c-5420-422c-bd49-9d52628f9e5e
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76587c6c-5420-422c-bd49-9d52628f9e5e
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_94111791-32ca-4cbd-9f03-dc7da674e410","correlationId":"qa-76587c6c-5420-422c-bd49-9d52628f9e5e"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_94111791-32ca-4cbd-9f03-dc7da674e410/messages
correlation: qa-1b648274-cff6-4ba5-880e-2b1c1f7f2cac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b648274-cff6-4ba5-880e-2b1c1f7f2cac
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b648274-cff6-4ba5-880e-2b1c1f7f2cac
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_94111791-32ca-4cbd-9f03-dc7da674e410/messages","correlationId":"qa-1b648274-cff6-4ba5-880e-2b1c1f7f2cac"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_94111791-32ca-4cbd-9f03-dc7da674e410/messages
correlation: qa-1d403d7e-1a93-4141-a739-35eff860f488

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d403d7e-1a93-4141-a739-35eff860f488
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d403d7e-1a93-4141-a739-35eff860f488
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_94111791-32ca-4cbd-9f03-dc7da674e410/messages","correlationId":"qa-1d403d7e-1a93-4141-a739-35eff860f488"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59294c77-7864-4fd7-8594-582c5a33080e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59294c77-7864-4fd7-8594-582c5a33080e
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59294c77-7864-4fd7-8594-582c5a33080e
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-3cc11eca-81a2-4a09-9b56-a41863f2a831

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cc11eca-81a2-4a09-9b56-a41863f2a831
Content-Type: application/json

--- request body ---
{"handle":"qa-98f2950b3ba7","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3cc11eca-81a2-4a09-9b56-a41863f2a831
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3cc11eca-81a2-4a09-9b56-a41863f2a831"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-b4da54a2-852c-4216-9eb6-4d6d3a3610e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4da54a2-852c-4216-9eb6-4d6d3a3610e6
Content-Type: application/json

--- request body ---
{"handle":"qa-9ff224ed2f63","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4da54a2-852c-4216-9eb6-4d6d3a3610e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_477375da-8fff-4665-baf2-efcb94ee08ec"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33d06bfb-b0cc-4481-b754-9f740e16dfcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33d06bfb-b0cc-4481-b754-9f740e16dfcf
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33d06bfb-b0cc-4481-b754-9f740e16dfcf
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-4aea365c-3c26-4971-a58d-541b53187b61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aea365c-3c26-4971-a58d-541b53187b61
Content-Type: application/json

--- request body ---
{"handle":"qa-9ff224ed2f63","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4aea365c-3c26-4971-a58d-541b53187b61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4aea365c-3c26-4971-a58d-541b53187b61"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d0a8c64c-b304-4e9d-94d5-32a2b8c3cd0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0a8c64c-b304-4e9d-94d5-32a2b8c3cd0e
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d0a8c64c-b304-4e9d-94d5-32a2b8c3cd0e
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-4c6d03e5-a8eb-4462-bd04-d8124d60bd66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c6d03e5-a8eb-4462-bd04-d8124d60bd66
Content-Type: application/json

--- request body ---
{"handle":"qa-333fecbec197","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c6d03e5-a8eb-4462-bd04-d8124d60bd66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c6d03e5-a8eb-4462-bd04-d8124d60bd66"}
```
