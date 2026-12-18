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
| 1 | `POST /v1/accounts` | 201 | 405 | `qa-145fc7da-fa4b-413c-993d-94b0678dedbe` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-047dd970-2cd3-427f-bc6e-c210396641c7` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-b1e88896-090f-4263-9299-12e23a4df7e3` |
| 4 | `POST /v1/conversations` | 201 | 77 | `qa-46155f43-47e0-4fa3-ac6d-b1ba00ff785c` |
| 5 | `GET /v1/conversations/{id}` | 200 | 24 | `qa-7bad5afd-9829-46de-88e4-20d3ece907cc` |
| 6 | `POST /v1/auth/token` | 200 | 7 | `qa-dcb5f6f4-a848-47fc-bd98-8471389ab55c` |
| 7 | `GET /v1/conversations/{id}` | 200 | 5 | `qa-5c663b0c-8865-4cc1-96c5-e892d535a649` |
| 8 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-ee5b774a-2b09-475c-8b09-01c1d1084d95` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-deb11b1e-4751-4ca0-8765-35d0b5235200` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-af4a5b32-e195-481d-a69c-d783ed895d9c` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-b4ff35b3-93fa-4cda-b78a-1d3a1b29e23f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-145fc7da-fa4b-413c-993d-94b0678dedbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-145fc7da-fa4b-413c-993d-94b0678dedbe
Content-Type: application/json

--- request body ---
{"handle":"qa-0e89ad8de1d6","displayName":"QA 0e89ad8de1d6","password":"****","region":"in"}

--- response: 201 in 405 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-145fc7da-fa4b-413c-993d-94b0678dedbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 11
Location: /v1/accounts/qa-0e89ad8de1d6
X-Served-Region: in
Content-Length: 181

{"id":"acc_7131f912-c2d4-403c-aa77-6592bcbaeeb5","handle":"qa-0e89ad8de1d6","displayName":"QA 0e89ad8de1d6","region":"in","role":"user","createdAt":"2026-12-09T15:03:24.300725337Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-047dd970-2cd3-427f-bc6e-c210396641c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-047dd970-2cd3-427f-bc6e-c210396641c7
Content-Type: application/json

--- request body ---
{"handle":"qa-86fc224c3285","displayName":"QA 86fc224c3285","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-047dd970-2cd3-427f-bc6e-c210396641c7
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
Location: /v1/accounts/qa-86fc224c3285
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f12b90b-a659-4561-a1f9-f44e68e8ceb5","handle":"qa-86fc224c3285","displayName":"QA 86fc224c3285","region":"eu","role":"user","createdAt":"2026-12-09T15:03:24.701192304Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b1e88896-090f-4263-9299-12e23a4df7e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1e88896-090f-4263-9299-12e23a4df7e3
Content-Type: application/json

--- request body ---
{"handle":"qa-0e89ad8de1d6","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1e88896-090f-4263-9299-12e23a4df7e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7131f912-c2d4-403c-aa77-6592bcbaeeb5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-46155f43-47e0-4fa3-ac6d-b1ba00ff785c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46155f43-47e0-4fa3-ac6d-b1ba00ff785c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-86fc224c3285","subject":"Across regions","message":"Namaste"}

--- response: 201 in 77 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-46155f43-47e0-4fa3-ac6d-b1ba00ff785c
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
Location: /v1/conversations/cnv_164a75eb-79b5-4dba-b60d-cd280043d54d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_164a75eb-79b5-4dba-b60d-cd280043d54d","subject":"Across regions","status":"open","region":"eu","participants":["qa-0e89ad8de1d6","qa-86fc224c3285"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:24.849955261Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_164a75eb-79b5-4dba-b60d-cd280043d54d
correlation: qa-7bad5afd-9829-46de-88e4-20d3ece907cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bad5afd-9829-46de-88e4-20d3ece907cc
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bad5afd-9829-46de-88e4-20d3ece907cc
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

{"id":"cnv_164a75eb-79b5-4dba-b60d-cd280043d54d","subject":"Across regions","status":"open","region":"eu","participants":["qa-0e89ad8de1d6","qa-86fc224c3285"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:24.849955261Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dcb5f6f4-a848-47fc-bd98-8471389ab55c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcb5f6f4-a848-47fc-bd98-8471389ab55c
Content-Type: application/json

--- request body ---
{"handle":"qa-86fc224c3285","password":"****"}

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcb5f6f4-a848-47fc-bd98-8471389ab55c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f12b90b-a659-4561-a1f9-f44e68e8ceb5"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_164a75eb-79b5-4dba-b60d-cd280043d54d
correlation: qa-5c663b0c-8865-4cc1-96c5-e892d535a649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c663b0c-8865-4cc1-96c5-e892d535a649
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c663b0c-8865-4cc1-96c5-e892d535a649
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

{"id":"cnv_164a75eb-79b5-4dba-b60d-cd280043d54d","subject":"Across regions","status":"open","region":"eu","participants":["qa-0e89ad8de1d6","qa-86fc224c3285"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-09T15:03:24.849955261Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ee5b774a-2b09-475c-8b09-01c1d1084d95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee5b774a-2b09-475c-8b09-01c1d1084d95
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ee5b774a-2b09-475c-8b09-01c1d1084d95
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
correlation: qa-deb11b1e-4751-4ca0-8765-35d0b5235200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-deb11b1e-4751-4ca0-8765-35d0b5235200
Content-Type: application/json

--- request body ---
{"handle":"qa-86fc224c3285","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-deb11b1e-4751-4ca0-8765-35d0b5235200
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-deb11b1e-4751-4ca0-8765-35d0b5235200"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af4a5b32-e195-481d-a69c-d783ed895d9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af4a5b32-e195-481d-a69c-d783ed895d9c
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af4a5b32-e195-481d-a69c-d783ed895d9c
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
correlation: qa-b4ff35b3-93fa-4cda-b78a-1d3a1b29e23f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ff35b3-93fa-4cda-b78a-1d3a1b29e23f
Content-Type: application/json

--- request body ---
{"handle":"qa-0e89ad8de1d6","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4ff35b3-93fa-4cda-b78a-1d3a1b29e23f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4ff35b3-93fa-4cda-b78a-1d3a1b29e23f"}
```
