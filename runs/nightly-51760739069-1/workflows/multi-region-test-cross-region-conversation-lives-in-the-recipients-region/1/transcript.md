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
| 1 | `POST /v1/accounts` | 201 | 384 | `qa-c0ebbd1e-6703-476f-ba37-01757aba52c7` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-18cdebdf-5a02-4437-a3e6-6791fd4c88b3` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-c168fffb-1ec4-46f2-8aa3-c815647bc4ce` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-67bfbbf6-e3cc-4ea4-88d8-a752025943dc` |
| 5 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-329d4248-b854-4a91-8e30-f24c882c3a20` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-8db2e513-e9a8-4230-be5c-e097550ad1eb` |
| 7 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-1e5f0518-ee52-4dfd-b5f9-031baa1b724e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-bc5dee62-8fdd-4a72-9193-fdeff3e3a39c` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-f0da12b0-8038-4645-a700-fbd1c0710b2d` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-97620113-35c7-41ba-bb7a-04febf9d35b7` |
| 11 | `POST /v1/auth/token` | 401 | 17 | `qa-f297f6a5-bdab-403b-bb3a-9152c28566ab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c0ebbd1e-6703-476f-ba37-01757aba52c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0ebbd1e-6703-476f-ba37-01757aba52c7
Content-Type: application/json

--- request body ---
{"handle":"qa-c77b70de7d7f","displayName":"QA c77b70de7d7f","password":"****","region":"in"}

--- response: 201 in 384 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0ebbd1e-6703-476f-ba37-01757aba52c7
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
Location: /v1/accounts/qa-c77b70de7d7f
X-Served-Region: in
Content-Length: 181

{"id":"acc_3d9fd114-8aab-435b-9b18-33d2007e2e20","handle":"qa-c77b70de7d7f","displayName":"QA c77b70de7d7f","region":"in","role":"user","createdAt":"2026-12-25T09:11:24.295594585Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-18cdebdf-5a02-4437-a3e6-6791fd4c88b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18cdebdf-5a02-4437-a3e6-6791fd4c88b3
Content-Type: application/json

--- request body ---
{"handle":"qa-3907e6b7db7c","displayName":"QA 3907e6b7db7c","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-18cdebdf-5a02-4437-a3e6-6791fd4c88b3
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
Location: /v1/accounts/qa-3907e6b7db7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bf0fa9e3-3c3d-47be-947d-97667c4c2fa1","handle":"qa-3907e6b7db7c","displayName":"QA 3907e6b7db7c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:24.702319269Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c168fffb-1ec4-46f2-8aa3-c815647bc4ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c168fffb-1ec4-46f2-8aa3-c815647bc4ce
Content-Type: application/json

--- request body ---
{"handle":"qa-c77b70de7d7f","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c168fffb-1ec4-46f2-8aa3-c815647bc4ce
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d9fd114-8aab-435b-9b18-33d2007e2e20"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-67bfbbf6-e3cc-4ea4-88d8-a752025943dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67bfbbf6-e3cc-4ea4-88d8-a752025943dc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3907e6b7db7c","subject":"Across regions","message":"Namaste"}

--- response: 201 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-67bfbbf6-e3cc-4ea4-88d8-a752025943dc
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
Location: /v1/conversations/cnv_efac1d1f-8b1a-45a9-9e67-2a7fdde32b01
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_efac1d1f-8b1a-45a9-9e67-2a7fdde32b01","subject":"Across regions","status":"open","region":"eu","participants":["qa-c77b70de7d7f","qa-3907e6b7db7c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:24.815174417Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_efac1d1f-8b1a-45a9-9e67-2a7fdde32b01
correlation: qa-329d4248-b854-4a91-8e30-f24c882c3a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-329d4248-b854-4a91-8e30-f24c882c3a20
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-329d4248-b854-4a91-8e30-f24c882c3a20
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

{"id":"cnv_efac1d1f-8b1a-45a9-9e67-2a7fdde32b01","subject":"Across regions","status":"open","region":"eu","participants":["qa-c77b70de7d7f","qa-3907e6b7db7c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:24.815174417Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8db2e513-e9a8-4230-be5c-e097550ad1eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8db2e513-e9a8-4230-be5c-e097550ad1eb
Content-Type: application/json

--- request body ---
{"handle":"qa-3907e6b7db7c","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8db2e513-e9a8-4230-be5c-e097550ad1eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bf0fa9e3-3c3d-47be-947d-97667c4c2fa1"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_efac1d1f-8b1a-45a9-9e67-2a7fdde32b01
correlation: qa-1e5f0518-ee52-4dfd-b5f9-031baa1b724e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e5f0518-ee52-4dfd-b5f9-031baa1b724e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e5f0518-ee52-4dfd-b5f9-031baa1b724e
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

{"id":"cnv_efac1d1f-8b1a-45a9-9e67-2a7fdde32b01","subject":"Across regions","status":"open","region":"eu","participants":["qa-c77b70de7d7f","qa-3907e6b7db7c"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-25T09:11:24.815174417Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc5dee62-8fdd-4a72-9193-fdeff3e3a39c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc5dee62-8fdd-4a72-9193-fdeff3e3a39c
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc5dee62-8fdd-4a72-9193-fdeff3e3a39c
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
correlation: qa-f0da12b0-8038-4645-a700-fbd1c0710b2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0da12b0-8038-4645-a700-fbd1c0710b2d
Content-Type: application/json

--- request body ---
{"handle":"qa-3907e6b7db7c","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0da12b0-8038-4645-a700-fbd1c0710b2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0da12b0-8038-4645-a700-fbd1c0710b2d"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97620113-35c7-41ba-bb7a-04febf9d35b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97620113-35c7-41ba-bb7a-04febf9d35b7
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97620113-35c7-41ba-bb7a-04febf9d35b7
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
correlation: qa-f297f6a5-bdab-403b-bb3a-9152c28566ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f297f6a5-bdab-403b-bb3a-9152c28566ab
Content-Type: application/json

--- request body ---
{"handle":"qa-c77b70de7d7f","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f297f6a5-bdab-403b-bb3a-9152c28566ab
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f297f6a5-bdab-403b-bb3a-9152c28566ab"}
```
