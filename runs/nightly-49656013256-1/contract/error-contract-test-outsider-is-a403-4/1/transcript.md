# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-2d6fc272-f003-4795-9b6c-b70a2a70a172` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-4e954a8f-a0b5-49ff-ba4b-7dff47310b66` |
| 3 | `POST /v1/accounts` | 201 | 37 | `qa-ff58d644-e506-47d0-9d77-689223f396d7` |
| 4 | `POST /v1/auth/token` | 200 | 35 | `qa-c6bec9b8-f6bc-48d9-8aac-430d4e60ec81` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-26dde866-3971-4bec-a81e-d47db69da867` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-64a13e65-46fc-4e27-86c4-995f21bb5b5d` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 11 | `qa-f20cfb6c-fdb0-4792-890d-85736976c6f0` |
| 8 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-6976c6d5-50b5-4c65-9838-7ec6b0aae3ae` |
| 9 | `POST /v1/auth/token` | 401 | 33 | `qa-a0eb52e3-dc4e-41a3-b76b-a3bf5b09240b` |
| 10 | `POST /v1/auth/token` | 200 | 56 | `qa-bc92229f-34c9-41ca-8f06-8463db57f88f` |
| 11 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-1b3fc0d1-210c-4a62-8329-990b229ca541` |
| 12 | `POST /v1/auth/token` | 401 | 27 | `qa-85eee299-2bc7-4daf-8314-3a58e6976242` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-922a4916-b555-4567-adff-4a93262a4b7f` |
| 14 | `POST /v1/auth/token` | 401 | 33 | `qa-8b36e774-5919-456c-afb9-b9a1658438c8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2d6fc272-f003-4795-9b6c-b70a2a70a172

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d6fc272-f003-4795-9b6c-b70a2a70a172
Content-Type: application/json

--- request body ---
{"handle":"qa-54ad074a306d","displayName":"QA 54ad074a306d","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d6fc272-f003-4795-9b6c-b70a2a70a172
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-54ad074a306d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3a6c154-4f0b-49c6-8170-0f77985e6ab8","handle":"qa-54ad074a306d","displayName":"QA 54ad074a306d","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.433391822Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4e954a8f-a0b5-49ff-ba4b-7dff47310b66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e954a8f-a0b5-49ff-ba4b-7dff47310b66
Content-Type: application/json

--- request body ---
{"handle":"qa-528f18628d3f","displayName":"QA 528f18628d3f","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e954a8f-a0b5-49ff-ba4b-7dff47310b66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Location: /v1/accounts/qa-528f18628d3f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_de0cc42d-b51f-4550-b4d8-7832dabad262","handle":"qa-528f18628d3f","displayName":"QA 528f18628d3f","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.497606993Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-ff58d644-e506-47d0-9d77-689223f396d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff58d644-e506-47d0-9d77-689223f396d7
Content-Type: application/json

--- request body ---
{"handle":"qa-a3450f3831e3","displayName":"QA a3450f3831e3","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff58d644-e506-47d0-9d77-689223f396d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Location: /v1/accounts/qa-a3450f3831e3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f73a11f4-9643-462f-ab0b-9535d9fdf51a","handle":"qa-a3450f3831e3","displayName":"QA a3450f3831e3","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.550275791Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-c6bec9b8-f6bc-48d9-8aac-430d4e60ec81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6bec9b8-f6bc-48d9-8aac-430d4e60ec81
Content-Type: application/json

--- request body ---
{"handle":"qa-54ad074a306d","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6bec9b8-f6bc-48d9-8aac-430d4e60ec81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3a6c154-4f0b-49c6-8170-0f77985e6ab8"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-26dde866-3971-4bec-a81e-d47db69da867

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26dde866-3971-4bec-a81e-d47db69da867
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-528f18628d3f","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-26dde866-3971-4bec-a81e-d47db69da867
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
Location: /v1/conversations/cnv_be054377-cdbd-4296-b516-cb3d595b1252
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_be054377-cdbd-4296-b516-cb3d595b1252","subject":"Error contract","status":"open","region":"eu","participants":["qa-54ad074a306d","qa-528f18628d3f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.649930074Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-64a13e65-46fc-4e27-86c4-995f21bb5b5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64a13e65-46fc-4e27-86c4-995f21bb5b5d
Content-Type: application/json

--- request body ---
{"handle":"qa-a3450f3831e3","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-64a13e65-46fc-4e27-86c4-995f21bb5b5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f73a11f4-9643-462f-ab0b-9535d9fdf51a"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_be054377-cdbd-4296-b516-cb3d595b1252/close
correlation: qa-f20cfb6c-fdb0-4792-890d-85736976c6f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f20cfb6c-fdb0-4792-890d-85736976c6f0
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f20cfb6c-fdb0-4792-890d-85736976c6f0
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_be054377-cdbd-4296-b516-cb3d595b1252/close","correlationId":"qa-f20cfb6c-fdb0-4792-890d-85736976c6f0"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6976c6d5-50b5-4c65-9838-7ec6b0aae3ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6976c6d5-50b5-4c65-9838-7ec6b0aae3ae
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6976c6d5-50b5-4c65-9838-7ec6b0aae3ae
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
correlation: qa-a0eb52e3-dc4e-41a3-b76b-a3bf5b09240b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0eb52e3-dc4e-41a3-b76b-a3bf5b09240b
Content-Type: application/json

--- request body ---
{"handle":"qa-a3450f3831e3","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0eb52e3-dc4e-41a3-b76b-a3bf5b09240b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0eb52e3-dc4e-41a3-b76b-a3bf5b09240b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-bc92229f-34c9-41ca-8f06-8463db57f88f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc92229f-34c9-41ca-8f06-8463db57f88f
Content-Type: application/json

--- request body ---
{"handle":"qa-528f18628d3f","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc92229f-34c9-41ca-8f06-8463db57f88f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_de0cc42d-b51f-4550-b4d8-7832dabad262"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1b3fc0d1-210c-4a62-8329-990b229ca541

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b3fc0d1-210c-4a62-8329-990b229ca541
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1b3fc0d1-210c-4a62-8329-990b229ca541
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
correlation: qa-85eee299-2bc7-4daf-8314-3a58e6976242

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85eee299-2bc7-4daf-8314-3a58e6976242
Content-Type: application/json

--- request body ---
{"handle":"qa-528f18628d3f","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85eee299-2bc7-4daf-8314-3a58e6976242
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-85eee299-2bc7-4daf-8314-3a58e6976242"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-922a4916-b555-4567-adff-4a93262a4b7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-922a4916-b555-4567-adff-4a93262a4b7f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-922a4916-b555-4567-adff-4a93262a4b7f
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
correlation: qa-8b36e774-5919-456c-afb9-b9a1658438c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b36e774-5919-456c-afb9-b9a1658438c8
Content-Type: application/json

--- request body ---
{"handle":"qa-54ad074a306d","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b36e774-5919-456c-afb9-b9a1658438c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8b36e774-5919-456c-afb9-b9a1658438c8"}
```
