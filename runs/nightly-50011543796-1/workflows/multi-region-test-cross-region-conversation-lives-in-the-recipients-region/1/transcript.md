# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 459 | `qa-1d521885-4d6d-46bc-a425-07c26a2e2e6d` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-661e923d-d491-43f0-836c-66d1b8f8f7f0` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-4552933e-a986-4915-9d7e-d3e0e276e70f` |
| 4 | `POST /v1/conversations` | 201 | 84 | `qa-a037b4ec-e71f-4118-b85c-dcea6196d730` |
| 5 | `GET /v1/conversations/{id}` | 200 | 36 | `qa-a12d97ba-aced-4161-9452-9a42d2ae4f19` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-319da39a-4616-49c1-b82e-04a0a969d9a8` |
| 7 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-8f6c97a4-8acb-4976-a4cd-68d5e62e96de` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-dc703961-a695-4af0-82a0-9b094b716db2` |
| 9 | `POST /v1/auth/token` | 401 | 26 | `qa-8e423f5a-9934-4b60-9e91-b38b52017076` |
| 10 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-edabb9c8-bc63-46fe-afb0-96eb1aaadd7a` |
| 11 | `POST /v1/auth/token` | 401 | 35 | `qa-320c4633-d88f-4dcc-8ad9-7378c79de9ea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d521885-4d6d-46bc-a425-07c26a2e2e6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d521885-4d6d-46bc-a425-07c26a2e2e6d
Content-Type: application/json

--- request body ---
{"handle":"qa-b34d156e35fa","displayName":"QA b34d156e35fa","password":"****","region":"in"}

--- response: 201 in 459 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d521885-4d6d-46bc-a425-07c26a2e2e6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-b34d156e35fa
X-Served-Region: in
Content-Length: 181

{"id":"acc_429d941d-cce3-4472-acd3-b1693e69076c","handle":"qa-b34d156e35fa","displayName":"QA b34d156e35fa","region":"in","role":"user","createdAt":"2026-12-17T08:35:49.194818656Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-661e923d-d491-43f0-836c-66d1b8f8f7f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-661e923d-d491-43f0-836c-66d1b8f8f7f0
Content-Type: application/json

--- request body ---
{"handle":"qa-d124f8ad9aab","displayName":"QA d124f8ad9aab","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-661e923d-d491-43f0-836c-66d1b8f8f7f0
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
Location: /v1/accounts/qa-d124f8ad9aab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3defa4e-20a2-486d-90c8-55b44b454006","handle":"qa-d124f8ad9aab","displayName":"QA d124f8ad9aab","region":"eu","role":"user","createdAt":"2026-12-17T08:35:49.617942383Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4552933e-a986-4915-9d7e-d3e0e276e70f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4552933e-a986-4915-9d7e-d3e0e276e70f
Content-Type: application/json

--- request body ---
{"handle":"qa-b34d156e35fa","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-4552933e-a986-4915-9d7e-d3e0e276e70f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_429d941d-cce3-4472-acd3-b1693e69076c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a037b4ec-e71f-4118-b85c-dcea6196d730

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a037b4ec-e71f-4118-b85c-dcea6196d730
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d124f8ad9aab","subject":"Across regions","message":"Namaste"}

--- response: 201 in 84 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a037b4ec-e71f-4118-b85c-dcea6196d730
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
X-Served-Region: in
Location: /v1/conversations/cnv_18f3f964-f45a-4b2d-8471-3e03a4774c10
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_18f3f964-f45a-4b2d-8471-3e03a4774c10","subject":"Across regions","status":"open","region":"eu","participants":["qa-b34d156e35fa","qa-d124f8ad9aab"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:49.788877790Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_18f3f964-f45a-4b2d-8471-3e03a4774c10
correlation: qa-a12d97ba-aced-4161-9452-9a42d2ae4f19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a12d97ba-aced-4161-9452-9a42d2ae4f19
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a12d97ba-aced-4161-9452-9a42d2ae4f19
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
X-Served-Region: in
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_18f3f964-f45a-4b2d-8471-3e03a4774c10","subject":"Across regions","status":"open","region":"eu","participants":["qa-b34d156e35fa","qa-d124f8ad9aab"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:49.788877790Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-319da39a-4616-49c1-b82e-04a0a969d9a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-319da39a-4616-49c1-b82e-04a0a969d9a8
Content-Type: application/json

--- request body ---
{"handle":"qa-d124f8ad9aab","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-319da39a-4616-49c1-b82e-04a0a969d9a8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3defa4e-20a2-486d-90c8-55b44b454006"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_18f3f964-f45a-4b2d-8471-3e03a4774c10
correlation: qa-8f6c97a4-8acb-4976-a4cd-68d5e62e96de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f6c97a4-8acb-4976-a4cd-68d5e62e96de
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f6c97a4-8acb-4976-a4cd-68d5e62e96de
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
Content-Length: 237

{"id":"cnv_18f3f964-f45a-4b2d-8471-3e03a4774c10","subject":"Across regions","status":"open","region":"eu","participants":["qa-b34d156e35fa","qa-d124f8ad9aab"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-17T08:35:49.788877790Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dc703961-a695-4af0-82a0-9b094b716db2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc703961-a695-4af0-82a0-9b094b716db2
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dc703961-a695-4af0-82a0-9b094b716db2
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
correlation: qa-8e423f5a-9934-4b60-9e91-b38b52017076

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e423f5a-9934-4b60-9e91-b38b52017076
Content-Type: application/json

--- request body ---
{"handle":"qa-d124f8ad9aab","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e423f5a-9934-4b60-9e91-b38b52017076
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e423f5a-9934-4b60-9e91-b38b52017076"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-edabb9c8-bc63-46fe-afb0-96eb1aaadd7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edabb9c8-bc63-46fe-afb0-96eb1aaadd7a
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-edabb9c8-bc63-46fe-afb0-96eb1aaadd7a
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
X-Served-Region: in
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-320c4633-d88f-4dcc-8ad9-7378c79de9ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-320c4633-d88f-4dcc-8ad9-7378c79de9ea
Content-Type: application/json

--- request body ---
{"handle":"qa-b34d156e35fa","password":"****"}

--- response: 401 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-320c4633-d88f-4dcc-8ad9-7378c79de9ea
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-320c4633-d88f-4dcc-8ad9-7378c79de9ea"}
```
