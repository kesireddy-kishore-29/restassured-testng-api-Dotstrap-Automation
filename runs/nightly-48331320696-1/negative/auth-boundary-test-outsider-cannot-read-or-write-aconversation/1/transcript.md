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
| 1 | `POST /v1/accounts` | 201 | 491 | `qa-6828ac17-b6ec-4938-b5f5-aeb22bea59c6` |
| 2 | `POST /v1/accounts` | 201 | 87 | `qa-b83076c8-1cd8-4544-bd93-b81588b80ff5` |
| 3 | `POST /v1/accounts` | 201 | 57 | `qa-db8df4bb-7496-4950-b74d-e8e36325c4de` |
| 4 | `POST /v1/auth/token` | 200 | 75 | `qa-bb1286ee-bf38-4597-8195-8ab105d9bb65` |
| 5 | `POST /v1/conversations` | 201 | 55 | `qa-80828558-801c-4945-ba79-eedf6002d756` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-c58e13db-c42f-4d54-a4a2-ce7210ad51d9` |
| 7 | `GET /v1/conversations/{id}` | 403 | 32 | `qa-9da4abd2-33c0-4c69-a3dd-af1ec8307997` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-604b31c6-9270-4e40-8bf5-cfa185cc700c` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 14 | `qa-9eb467a8-de67-40b2-872a-76fe77da1a44` |
| 10 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-0920cee3-ec8b-4a90-9073-fba0da71cf26` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-d382280d-6946-4b9a-b7dc-7983ea033481` |
| 12 | `POST /v1/auth/token` | 200 | 20 | `qa-f91c6edf-6dcb-4f15-ae7a-be55f0f96968` |
| 13 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-50e1d1fd-014a-4585-9206-248e8492cc44` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-f63acfee-7d04-4771-88c3-316227800527` |
| 15 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-27b59195-5cac-4b30-b15c-6b641df827c7` |
| 16 | `POST /v1/auth/token` | 401 | 12 | `qa-1fbb4d67-b3d2-4517-8b80-6c779d47b3c9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6828ac17-b6ec-4938-b5f5-aeb22bea59c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6828ac17-b6ec-4938-b5f5-aeb22bea59c6
Content-Type: application/json

--- request body ---
{"handle":"qa-454700e1f35f","displayName":"QA 454700e1f35f","password":"****","region":"eu"}

--- response: 201 in 491 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6828ac17-b6ec-4938-b5f5-aeb22bea59c6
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
Location: /v1/accounts/qa-454700e1f35f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_692dbc04-5e36-4d78-88d2-fdcb0c6ee611","handle":"qa-454700e1f35f","displayName":"QA 454700e1f35f","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.894910019Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b83076c8-1cd8-4544-bd93-b81588b80ff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b83076c8-1cd8-4544-bd93-b81588b80ff5
Content-Type: application/json

--- request body ---
{"handle":"qa-400418a7e394","displayName":"QA 400418a7e394","password":"****","region":"eu"}

--- response: 201 in 87 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b83076c8-1cd8-4544-bd93-b81588b80ff5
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
Location: /v1/accounts/qa-400418a7e394
X-Served-Region: eu
Content-Length: 181

{"id":"acc_935ab291-d9fa-443e-8f28-9b2f8f5fedd1","handle":"qa-400418a7e394","displayName":"QA 400418a7e394","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.372147730Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-db8df4bb-7496-4950-b74d-e8e36325c4de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db8df4bb-7496-4950-b74d-e8e36325c4de
Content-Type: application/json

--- request body ---
{"handle":"qa-98a68e7ea297","displayName":"QA 98a68e7ea297","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-db8df4bb-7496-4950-b74d-e8e36325c4de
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
Location: /v1/accounts/qa-98a68e7ea297
X-Served-Region: eu
Content-Length: 181

{"id":"acc_609751d8-2e75-47c8-9312-965c0eb1c9ef","handle":"qa-98a68e7ea297","displayName":"QA 98a68e7ea297","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.459946919Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-bb1286ee-bf38-4597-8195-8ab105d9bb65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb1286ee-bf38-4597-8195-8ab105d9bb65
Content-Type: application/json

--- request body ---
{"handle":"qa-454700e1f35f","password":"****"}

--- response: 200 in 75 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb1286ee-bf38-4597-8195-8ab105d9bb65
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_692dbc04-5e36-4d78-88d2-fdcb0c6ee611"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-80828558-801c-4945-ba79-eedf6002d756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80828558-801c-4945-ba79-eedf6002d756
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-400418a7e394","subject":"Private","message":"Just us"}

--- response: 201 in 55 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-80828558-801c-4945-ba79-eedf6002d756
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
Location: /v1/conversations/cnv_0fbc30df-3fef-4949-9a24-1a32e73f3d50
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_0fbc30df-3fef-4949-9a24-1a32e73f3d50","subject":"Private","status":"open","region":"eu","participants":["qa-454700e1f35f","qa-400418a7e394"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.641945156Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c58e13db-c42f-4d54-a4a2-ce7210ad51d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c58e13db-c42f-4d54-a4a2-ce7210ad51d9
Content-Type: application/json

--- request body ---
{"handle":"qa-98a68e7ea297","password":"****"}

--- response: 200 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c58e13db-c42f-4d54-a4a2-ce7210ad51d9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_609751d8-2e75-47c8-9312-965c0eb1c9ef"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_0fbc30df-3fef-4949-9a24-1a32e73f3d50
correlation: qa-9da4abd2-33c0-4c69-a3dd-af1ec8307997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9da4abd2-33c0-4c69-a3dd-af1ec8307997
Content-Type: application/json

--- response: 403 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9da4abd2-33c0-4c69-a3dd-af1ec8307997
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_0fbc30df-3fef-4949-9a24-1a32e73f3d50","correlationId":"qa-9da4abd2-33c0-4c69-a3dd-af1ec8307997"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_0fbc30df-3fef-4949-9a24-1a32e73f3d50/messages
correlation: qa-604b31c6-9270-4e40-8bf5-cfa185cc700c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-604b31c6-9270-4e40-8bf5-cfa185cc700c
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-604b31c6-9270-4e40-8bf5-cfa185cc700c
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_0fbc30df-3fef-4949-9a24-1a32e73f3d50/messages","correlationId":"qa-604b31c6-9270-4e40-8bf5-cfa185cc700c"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_0fbc30df-3fef-4949-9a24-1a32e73f3d50/messages
correlation: qa-9eb467a8-de67-40b2-872a-76fe77da1a44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9eb467a8-de67-40b2-872a-76fe77da1a44
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9eb467a8-de67-40b2-872a-76fe77da1a44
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_0fbc30df-3fef-4949-9a24-1a32e73f3d50/messages","correlationId":"qa-9eb467a8-de67-40b2-872a-76fe77da1a44"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0920cee3-ec8b-4a90-9073-fba0da71cf26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0920cee3-ec8b-4a90-9073-fba0da71cf26
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0920cee3-ec8b-4a90-9073-fba0da71cf26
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
correlation: qa-d382280d-6946-4b9a-b7dc-7983ea033481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d382280d-6946-4b9a-b7dc-7983ea033481
Content-Type: application/json

--- request body ---
{"handle":"qa-98a68e7ea297","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d382280d-6946-4b9a-b7dc-7983ea033481
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d382280d-6946-4b9a-b7dc-7983ea033481"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-f91c6edf-6dcb-4f15-ae7a-be55f0f96968

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f91c6edf-6dcb-4f15-ae7a-be55f0f96968
Content-Type: application/json

--- request body ---
{"handle":"qa-400418a7e394","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f91c6edf-6dcb-4f15-ae7a-be55f0f96968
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_935ab291-d9fa-443e-8f28-9b2f8f5fedd1"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50e1d1fd-014a-4585-9206-248e8492cc44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50e1d1fd-014a-4585-9206-248e8492cc44
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50e1d1fd-014a-4585-9206-248e8492cc44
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
correlation: qa-f63acfee-7d04-4771-88c3-316227800527

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f63acfee-7d04-4771-88c3-316227800527
Content-Type: application/json

--- request body ---
{"handle":"qa-400418a7e394","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f63acfee-7d04-4771-88c3-316227800527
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f63acfee-7d04-4771-88c3-316227800527"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27b59195-5cac-4b30-b15c-6b641df827c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27b59195-5cac-4b30-b15c-6b641df827c7
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27b59195-5cac-4b30-b15c-6b641df827c7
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
correlation: qa-1fbb4d67-b3d2-4517-8b80-6c779d47b3c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fbb4d67-b3d2-4517-8b80-6c779d47b3c9
Content-Type: application/json

--- request body ---
{"handle":"qa-454700e1f35f","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1fbb4d67-b3d2-4517-8b80-6c779d47b3c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1fbb4d67-b3d2-4517-8b80-6c779d47b3c9"}
```
