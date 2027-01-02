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
| 1 | `POST /v1/accounts` | 201 | 389 | `qa-68de4213-fdc8-4b54-a1f7-ed9f21a6bc7b` |
| 2 | `POST /v1/accounts` | 201 | 69 | `qa-bf214ebc-116d-4123-801f-6492d293013d` |
| 3 | `POST /v1/accounts` | 201 | 66 | `qa-9d91c141-8041-4665-9a39-42e4c82d30d6` |
| 4 | `POST /v1/auth/token` | 200 | 21 | `qa-4b39bbdd-d765-41b8-a2f0-2d2d46d7afb2` |
| 5 | `POST /v1/conversations` | 201 | 60 | `qa-53e37084-8c5a-4b2b-bcd7-0743c6814d75` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-a373f249-266a-4869-b128-a76d5a11595a` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 16 | `qa-5fbb77fa-b87d-4e71-b62c-25c8346ec2dc` |
| 8 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-286fe762-2c22-4f9a-93c8-9397af4048ad` |
| 9 | `POST /v1/auth/token` | 401 | 15 | `qa-ef9cd609-e5b2-4432-9817-f3ea2c7e54ec` |
| 10 | `POST /v1/auth/token` | 200 | 51 | `qa-d3e2989f-4770-41af-94db-3c98f2607e83` |
| 11 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-e630a93e-e76b-43fa-8e15-2512cb33efa5` |
| 12 | `POST /v1/auth/token` | 401 | 26 | `qa-64e03e09-c4fe-402e-a2ee-693ec8ed42a6` |
| 13 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-f794bae8-0e22-44df-8442-10326faebd76` |
| 14 | `POST /v1/auth/token` | 401 | 13 | `qa-308002ed-bf73-41ca-a08c-5655f6ba7275` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-68de4213-fdc8-4b54-a1f7-ed9f21a6bc7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68de4213-fdc8-4b54-a1f7-ed9f21a6bc7b
Content-Type: application/json

--- request body ---
{"handle":"qa-cb6d9a384a85","displayName":"QA cb6d9a384a85","password":"****","region":"eu"}

--- response: 201 in 389 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-68de4213-fdc8-4b54-a1f7-ed9f21a6bc7b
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
Location: /v1/accounts/qa-cb6d9a384a85
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e40e6bd-b863-42b7-b6f5-10495022cbbc","handle":"qa-cb6d9a384a85","displayName":"QA cb6d9a384a85","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.387723427Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bf214ebc-116d-4123-801f-6492d293013d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf214ebc-116d-4123-801f-6492d293013d
Content-Type: application/json

--- request body ---
{"handle":"qa-02fc6197fbda","displayName":"QA 02fc6197fbda","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf214ebc-116d-4123-801f-6492d293013d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-02fc6197fbda
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e5d8468-a9a6-4311-a2eb-a02b298e88c5","handle":"qa-02fc6197fbda","displayName":"QA 02fc6197fbda","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.823761047Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-9d91c141-8041-4665-9a39-42e4c82d30d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d91c141-8041-4665-9a39-42e4c82d30d6
Content-Type: application/json

--- request body ---
{"handle":"qa-12dbb5c5b839","displayName":"QA 12dbb5c5b839","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d91c141-8041-4665-9a39-42e4c82d30d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Location: /v1/accounts/qa-12dbb5c5b839
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b2a4e634-01a4-4ef4-a316-e0212807b900","handle":"qa-12dbb5c5b839","displayName":"QA 12dbb5c5b839","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.922344986Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4b39bbdd-d765-41b8-a2f0-2d2d46d7afb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b39bbdd-d765-41b8-a2f0-2d2d46d7afb2
Content-Type: application/json

--- request body ---
{"handle":"qa-cb6d9a384a85","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b39bbdd-d765-41b8-a2f0-2d2d46d7afb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e40e6bd-b863-42b7-b6f5-10495022cbbc"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-53e37084-8c5a-4b2b-bcd7-0743c6814d75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53e37084-8c5a-4b2b-bcd7-0743c6814d75
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-02fc6197fbda","subject":"Error contract","message":"Hi"}

--- response: 201 in 60 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-53e37084-8c5a-4b2b-bcd7-0743c6814d75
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
Location: /v1/conversations/cnv_e16bad7a-5cfa-41bc-a0a9-4d95c7cb251d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e16bad7a-5cfa-41bc-a0a9-4d95c7cb251d","subject":"Error contract","status":"open","region":"eu","participants":["qa-cb6d9a384a85","qa-02fc6197fbda"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.028620627Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a373f249-266a-4869-b128-a76d5a11595a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a373f249-266a-4869-b128-a76d5a11595a
Content-Type: application/json

--- request body ---
{"handle":"qa-12dbb5c5b839","password":"****"}

--- response: 200 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a373f249-266a-4869-b128-a76d5a11595a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b2a4e634-01a4-4ef4-a316-e0212807b900"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_e16bad7a-5cfa-41bc-a0a9-4d95c7cb251d/messages
correlation: qa-5fbb77fa-b87d-4e71-b62c-25c8346ec2dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fbb77fa-b87d-4e71-b62c-25c8346ec2dc
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5fbb77fa-b87d-4e71-b62c-25c8346ec2dc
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e16bad7a-5cfa-41bc-a0a9-4d95c7cb251d/messages","correlationId":"qa-5fbb77fa-b87d-4e71-b62c-25c8346ec2dc"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-286fe762-2c22-4f9a-93c8-9397af4048ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-286fe762-2c22-4f9a-93c8-9397af4048ad
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-286fe762-2c22-4f9a-93c8-9397af4048ad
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
correlation: qa-ef9cd609-e5b2-4432-9817-f3ea2c7e54ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef9cd609-e5b2-4432-9817-f3ea2c7e54ec
Content-Type: application/json

--- request body ---
{"handle":"qa-12dbb5c5b839","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef9cd609-e5b2-4432-9817-f3ea2c7e54ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef9cd609-e5b2-4432-9817-f3ea2c7e54ec"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d3e2989f-4770-41af-94db-3c98f2607e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3e2989f-4770-41af-94db-3c98f2607e83
Content-Type: application/json

--- request body ---
{"handle":"qa-02fc6197fbda","password":"****"}

--- response: 200 in 51 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3e2989f-4770-41af-94db-3c98f2607e83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e5d8468-a9a6-4311-a2eb-a02b298e88c5"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e630a93e-e76b-43fa-8e15-2512cb33efa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e630a93e-e76b-43fa-8e15-2512cb33efa5
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e630a93e-e76b-43fa-8e15-2512cb33efa5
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
correlation: qa-64e03e09-c4fe-402e-a2ee-693ec8ed42a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64e03e09-c4fe-402e-a2ee-693ec8ed42a6
Content-Type: application/json

--- request body ---
{"handle":"qa-02fc6197fbda","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64e03e09-c4fe-402e-a2ee-693ec8ed42a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64e03e09-c4fe-402e-a2ee-693ec8ed42a6"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f794bae8-0e22-44df-8442-10326faebd76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f794bae8-0e22-44df-8442-10326faebd76
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f794bae8-0e22-44df-8442-10326faebd76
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
correlation: qa-308002ed-bf73-41ca-a08c-5655f6ba7275

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-308002ed-bf73-41ca-a08c-5655f6ba7275
Content-Type: application/json

--- request body ---
{"handle":"qa-cb6d9a384a85","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-308002ed-bf73-41ca-a08c-5655f6ba7275
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-308002ed-bf73-41ca-a08c-5655f6ba7275"}
```
