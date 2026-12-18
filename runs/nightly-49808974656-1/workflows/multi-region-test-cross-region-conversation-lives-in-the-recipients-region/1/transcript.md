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
| 1 | `POST /v1/accounts` | 201 | 498 | `qa-18798ee7-e6ac-45c9-8973-340a868fc107` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-5806825e-67b0-47d6-b532-4162d80f4dbe` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-801001b0-28e6-46e8-8b77-1481551be204` |
| 4 | `POST /v1/conversations` | 201 | 86 | `qa-3b844c6e-d92a-4c63-9938-9a8d934fe554` |
| 5 | `GET /v1/conversations/{id}` | 200 | 30 | `qa-522eebe1-1970-4695-a8dc-5eb85aecc530` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-b16c776e-f3a9-456f-9605-bd3d848fa4c8` |
| 7 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-14f23ca2-dab4-4129-8b99-74d50dc97ee5` |
| 8 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-44545a9e-8472-406e-af46-1560c29eee6b` |
| 9 | `POST /v1/auth/token` | 401 | 18 | `qa-328e194d-95c5-408f-9ea5-31ee8810e39e` |
| 10 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-be3826b9-f56f-4fad-97ed-73a580c4586e` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-673357bd-dda0-4944-8c4e-d19446180693` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-18798ee7-e6ac-45c9-8973-340a868fc107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18798ee7-e6ac-45c9-8973-340a868fc107
Content-Type: application/json

--- request body ---
{"handle":"qa-ec8a86c6aa86","displayName":"QA ec8a86c6aa86","password":"****","region":"in"}

--- response: 201 in 498 ms ---
Date: Wed, 16 Dec 2026 13:34:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-18798ee7-e6ac-45c9-8973-340a868fc107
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
Location: /v1/accounts/qa-ec8a86c6aa86
X-Served-Region: in
Content-Length: 181

{"id":"acc_44fe7c16-f96b-4656-bc3e-2d7b643850b9","handle":"qa-ec8a86c6aa86","displayName":"QA ec8a86c6aa86","region":"in","role":"user","createdAt":"2026-12-16T13:34:39.638867897Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5806825e-67b0-47d6-b532-4162d80f4dbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5806825e-67b0-47d6-b532-4162d80f4dbe
Content-Type: application/json

--- request body ---
{"handle":"qa-1387a25e8089","displayName":"QA 1387a25e8089","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-5806825e-67b0-47d6-b532-4162d80f4dbe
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
Location: /v1/accounts/qa-1387a25e8089
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c447d5d-4eda-4873-be08-3c78a7b3a9a3","handle":"qa-1387a25e8089","displayName":"QA 1387a25e8089","region":"eu","role":"user","createdAt":"2026-12-16T13:34:40.133135322Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-801001b0-28e6-46e8-8b77-1481551be204

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-801001b0-28e6-46e8-8b77-1481551be204
Content-Type: application/json

--- request body ---
{"handle":"qa-ec8a86c6aa86","password":"****"}

--- response: 200 in 43 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-801001b0-28e6-46e8-8b77-1481551be204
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_44fe7c16-f96b-4656-bc3e-2d7b643850b9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3b844c6e-d92a-4c63-9938-9a8d934fe554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b844c6e-d92a-4c63-9938-9a8d934fe554
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1387a25e8089","subject":"Across regions","message":"Namaste"}

--- response: 201 in 86 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b844c6e-d92a-4c63-9938-9a8d934fe554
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
Location: /v1/conversations/cnv_ecc5a14c-7897-4835-b037-322bd1f94e54
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ecc5a14c-7897-4835-b037-322bd1f94e54","subject":"Across regions","status":"open","region":"eu","participants":["qa-ec8a86c6aa86","qa-1387a25e8089"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:40.298293386Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_ecc5a14c-7897-4835-b037-322bd1f94e54
correlation: qa-522eebe1-1970-4695-a8dc-5eb85aecc530

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-522eebe1-1970-4695-a8dc-5eb85aecc530
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-522eebe1-1970-4695-a8dc-5eb85aecc530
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

{"id":"cnv_ecc5a14c-7897-4835-b037-322bd1f94e54","subject":"Across regions","status":"open","region":"eu","participants":["qa-ec8a86c6aa86","qa-1387a25e8089"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:40.298293386Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b16c776e-f3a9-456f-9605-bd3d848fa4c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b16c776e-f3a9-456f-9605-bd3d848fa4c8
Content-Type: application/json

--- request body ---
{"handle":"qa-1387a25e8089","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b16c776e-f3a9-456f-9605-bd3d848fa4c8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c447d5d-4eda-4873-be08-3c78a7b3a9a3"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_ecc5a14c-7897-4835-b037-322bd1f94e54
correlation: qa-14f23ca2-dab4-4129-8b99-74d50dc97ee5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14f23ca2-dab4-4129-8b99-74d50dc97ee5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-14f23ca2-dab4-4129-8b99-74d50dc97ee5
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

{"id":"cnv_ecc5a14c-7897-4835-b037-322bd1f94e54","subject":"Across regions","status":"open","region":"eu","participants":["qa-ec8a86c6aa86","qa-1387a25e8089"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-16T13:34:40.298293386Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-44545a9e-8472-406e-af46-1560c29eee6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44545a9e-8472-406e-af46-1560c29eee6b
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-44545a9e-8472-406e-af46-1560c29eee6b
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
correlation: qa-328e194d-95c5-408f-9ea5-31ee8810e39e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-328e194d-95c5-408f-9ea5-31ee8810e39e
Content-Type: application/json

--- request body ---
{"handle":"qa-1387a25e8089","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-328e194d-95c5-408f-9ea5-31ee8810e39e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-328e194d-95c5-408f-9ea5-31ee8810e39e"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be3826b9-f56f-4fad-97ed-73a580c4586e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be3826b9-f56f-4fad-97ed-73a580c4586e
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be3826b9-f56f-4fad-97ed-73a580c4586e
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
correlation: qa-673357bd-dda0-4944-8c4e-d19446180693

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-673357bd-dda0-4944-8c4e-d19446180693
Content-Type: application/json

--- request body ---
{"handle":"qa-ec8a86c6aa86","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-673357bd-dda0-4944-8c4e-d19446180693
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-673357bd-dda0-4944-8c4e-d19446180693"}
```
