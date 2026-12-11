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
| 1 | `POST /v1/accounts` | 201 | 504 | `qa-8c049faa-0818-4a07-ad62-f2651cb0f3e9` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-84a3a42d-5d81-4b7c-b3d9-5420a407adc8` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-8fbe1ae3-b3c6-4dc7-93d6-afcd212edc28` |
| 4 | `POST /v1/auth/token` | 200 | 45 | `qa-febd86d8-9b95-4192-a02b-3531a2771296` |
| 5 | `POST /v1/conversations` | 201 | 28 | `qa-2e0b8bf4-4341-4c71-ba07-c1adba52c2b8` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-4c9f0e9e-8c0d-4b68-b061-5e70c7b08191` |
| 7 | `GET /v1/conversations/{id}` | 403 | 29 | `qa-6f050e70-b9df-498d-ae5f-81f3c0a37dcc` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 20 | `qa-14a5d91f-b222-4fa2-b7c1-751645211395` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 18 | `qa-1f194c1f-0002-40fa-ba70-eec80738ac91` |
| 10 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-bcea5fa5-7b19-4559-9aff-6e488443851b` |
| 11 | `POST /v1/auth/token` | 401 | 23 | `qa-955b3060-6614-4753-9c3a-f4e46863c623` |
| 12 | `POST /v1/auth/token` | 200 | 33 | `qa-a750f02c-b273-4da7-bee5-a370e0102854` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-9a400434-87a9-4f81-b3b4-599517ba5286` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-ad1de189-1c11-417f-86be-5af7c5e68d83` |
| 15 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-0cce5a81-8c77-420e-8b3b-95f6dce7d75b` |
| 16 | `POST /v1/auth/token` | 401 | 9 | `qa-b29ff3ac-8f2a-46eb-af18-8af68eaaad30` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8c049faa-0818-4a07-ad62-f2651cb0f3e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c049faa-0818-4a07-ad62-f2651cb0f3e9
Content-Type: application/json

--- request body ---
{"handle":"qa-a1c1c010db84","displayName":"QA a1c1c010db84","password":"****","region":"eu"}

--- response: 201 in 504 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c049faa-0818-4a07-ad62-f2651cb0f3e9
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
Location: /v1/accounts/qa-a1c1c010db84
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bd948952-fc1d-4b88-b699-0a54c828959c","handle":"qa-a1c1c010db84","displayName":"QA a1c1c010db84","region":"eu","role":"user","createdAt":"2026-12-05T10:53:51.858616358Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-84a3a42d-5d81-4b7c-b3d9-5420a407adc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84a3a42d-5d81-4b7c-b3d9-5420a407adc8
Content-Type: application/json

--- request body ---
{"handle":"qa-7510508c6cfe","displayName":"QA 7510508c6cfe","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-84a3a42d-5d81-4b7c-b3d9-5420a407adc8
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
Location: /v1/accounts/qa-7510508c6cfe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_79985cce-d6b7-40d0-a129-1210edd2eeaa","handle":"qa-7510508c6cfe","displayName":"QA 7510508c6cfe","region":"eu","role":"user","createdAt":"2026-12-05T10:53:52.291074768Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-8fbe1ae3-b3c6-4dc7-93d6-afcd212edc28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fbe1ae3-b3c6-4dc7-93d6-afcd212edc28
Content-Type: application/json

--- request body ---
{"handle":"qa-8d8acd5ef1be","displayName":"QA 8d8acd5ef1be","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fbe1ae3-b3c6-4dc7-93d6-afcd212edc28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-8d8acd5ef1be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ddb47c0-0509-4b68-9880-8bef02e66f4e","handle":"qa-8d8acd5ef1be","displayName":"QA 8d8acd5ef1be","region":"eu","role":"user","createdAt":"2026-12-05T10:53:52.337414933Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-febd86d8-9b95-4192-a02b-3531a2771296

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-febd86d8-9b95-4192-a02b-3531a2771296
Content-Type: application/json

--- request body ---
{"handle":"qa-a1c1c010db84","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-febd86d8-9b95-4192-a02b-3531a2771296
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bd948952-fc1d-4b88-b699-0a54c828959c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-2e0b8bf4-4341-4c71-ba07-c1adba52c2b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e0b8bf4-4341-4c71-ba07-c1adba52c2b8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7510508c6cfe","subject":"Private","message":"Just us"}

--- response: 201 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e0b8bf4-4341-4c71-ba07-c1adba52c2b8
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
Location: /v1/conversations/cnv_83e1e211-bb1e-4999-81c0-8c067cc6dd0d
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_83e1e211-bb1e-4999-81c0-8c067cc6dd0d","subject":"Private","status":"open","region":"eu","participants":["qa-a1c1c010db84","qa-7510508c6cfe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:52.471508916Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4c9f0e9e-8c0d-4b68-b061-5e70c7b08191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c9f0e9e-8c0d-4b68-b061-5e70c7b08191
Content-Type: application/json

--- request body ---
{"handle":"qa-8d8acd5ef1be","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c9f0e9e-8c0d-4b68-b061-5e70c7b08191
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ddb47c0-0509-4b68-9880-8bef02e66f4e"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_83e1e211-bb1e-4999-81c0-8c067cc6dd0d
correlation: qa-6f050e70-b9df-498d-ae5f-81f3c0a37dcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f050e70-b9df-498d-ae5f-81f3c0a37dcc
Content-Type: application/json

--- response: 403 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f050e70-b9df-498d-ae5f-81f3c0a37dcc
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_83e1e211-bb1e-4999-81c0-8c067cc6dd0d","correlationId":"qa-6f050e70-b9df-498d-ae5f-81f3c0a37dcc"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_83e1e211-bb1e-4999-81c0-8c067cc6dd0d/messages
correlation: qa-14a5d91f-b222-4fa2-b7c1-751645211395

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14a5d91f-b222-4fa2-b7c1-751645211395
Content-Type: application/json

--- response: 403 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14a5d91f-b222-4fa2-b7c1-751645211395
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_83e1e211-bb1e-4999-81c0-8c067cc6dd0d/messages","correlationId":"qa-14a5d91f-b222-4fa2-b7c1-751645211395"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_83e1e211-bb1e-4999-81c0-8c067cc6dd0d/messages
correlation: qa-1f194c1f-0002-40fa-ba70-eec80738ac91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f194c1f-0002-40fa-ba70-eec80738ac91
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f194c1f-0002-40fa-ba70-eec80738ac91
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_83e1e211-bb1e-4999-81c0-8c067cc6dd0d/messages","correlationId":"qa-1f194c1f-0002-40fa-ba70-eec80738ac91"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bcea5fa5-7b19-4559-9aff-6e488443851b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcea5fa5-7b19-4559-9aff-6e488443851b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bcea5fa5-7b19-4559-9aff-6e488443851b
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
correlation: qa-955b3060-6614-4753-9c3a-f4e46863c623

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-955b3060-6614-4753-9c3a-f4e46863c623
Content-Type: application/json

--- request body ---
{"handle":"qa-8d8acd5ef1be","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-955b3060-6614-4753-9c3a-f4e46863c623
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-955b3060-6614-4753-9c3a-f4e46863c623"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-a750f02c-b273-4da7-bee5-a370e0102854

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a750f02c-b273-4da7-bee5-a370e0102854
Content-Type: application/json

--- request body ---
{"handle":"qa-7510508c6cfe","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a750f02c-b273-4da7-bee5-a370e0102854
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_79985cce-d6b7-40d0-a129-1210edd2eeaa"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9a400434-87a9-4f81-b3b4-599517ba5286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a400434-87a9-4f81-b3b4-599517ba5286
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9a400434-87a9-4f81-b3b4-599517ba5286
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
correlation: qa-ad1de189-1c11-417f-86be-5af7c5e68d83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad1de189-1c11-417f-86be-5af7c5e68d83
Content-Type: application/json

--- request body ---
{"handle":"qa-7510508c6cfe","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad1de189-1c11-417f-86be-5af7c5e68d83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad1de189-1c11-417f-86be-5af7c5e68d83"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0cce5a81-8c77-420e-8b3b-95f6dce7d75b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cce5a81-8c77-420e-8b3b-95f6dce7d75b
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0cce5a81-8c77-420e-8b3b-95f6dce7d75b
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-b29ff3ac-8f2a-46eb-af18-8af68eaaad30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b29ff3ac-8f2a-46eb-af18-8af68eaaad30
Content-Type: application/json

--- request body ---
{"handle":"qa-a1c1c010db84","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b29ff3ac-8f2a-46eb-af18-8af68eaaad30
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b29ff3ac-8f2a-46eb-af18-8af68eaaad30"}
```
