# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 517 | `qa-c4639928-7529-490f-88f1-a94297384065` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-36f04276-ced5-414c-ae01-f4643957b08d` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-f56969b8-8b94-4d7d-ae37-c71fb830292a` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-5f71949a-ce07-4c08-8317-95bf86347199` |
| 5 | `GET /v1/conversations` | 200 | 13 | `qa-59f5da94-ace4-4a1c-afc5-383a061ed341` |
| 6 | `GET /v1/conversations/{id}` | 200 | 24 | `qa-e9ae0684-5c1c-4f46-8cb7-bf5f8180810b` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-c7854549-9556-421c-b342-c0b4f7979575` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-bf60f7f8-5b3b-48de-88f8-189ec0716020` |
| 9 | `POST /v1/auth/token` | 200 | 12 | `qa-a39ddc0d-83f5-456b-bbdb-f21cae5a781c` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 11 | `qa-3e56e8b4-0f5c-4391-b639-851ba03d6c5a` |
| 11 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-229cc83c-4b23-49e3-988c-575ec9a91980` |
| 12 | `POST /v1/auth/token` | 401 | 17 | `qa-f33d5367-e31d-4f58-8435-0c159ea70e35` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-0774a1e2-f858-4149-92a9-16f825c01284` |
| 14 | `POST /v1/auth/token` | 401 | 10 | `qa-54818ee6-d9cc-480c-a38d-f33ec8d2984f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c4639928-7529-490f-88f1-a94297384065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4639928-7529-490f-88f1-a94297384065
Content-Type: application/json

--- request body ---
{"handle":"qa-ce14eb96e9c6","displayName":"QA ce14eb96e9c6","password":"****","region":"eu"}

--- response: 201 in 517 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4639928-7529-490f-88f1-a94297384065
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
Location: /v1/accounts/qa-ce14eb96e9c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9edf1d50-ff3c-4386-b7f3-0d0222bd8ad9","handle":"qa-ce14eb96e9c6","displayName":"QA ce14eb96e9c6","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.771599008Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-36f04276-ced5-414c-ae01-f4643957b08d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36f04276-ced5-414c-ae01-f4643957b08d
Content-Type: application/json

--- request body ---
{"handle":"qa-a8d97b728800","displayName":"QA a8d97b728800","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-36f04276-ced5-414c-ae01-f4643957b08d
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
Location: /v1/accounts/qa-a8d97b728800
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa0bf012-b81b-4dbd-a5a9-4f807ef9cac0","handle":"qa-a8d97b728800","displayName":"QA a8d97b728800","region":"eu","role":"user","createdAt":"2026-12-01T19:31:39.255042752Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f56969b8-8b94-4d7d-ae37-c71fb830292a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f56969b8-8b94-4d7d-ae37-c71fb830292a
Content-Type: application/json

--- request body ---
{"handle":"qa-ce14eb96e9c6","password":"****"}

--- response: 200 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f56969b8-8b94-4d7d-ae37-c71fb830292a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9edf1d50-ff3c-4386-b7f3-0d0222bd8ad9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5f71949a-ce07-4c08-8317-95bf86347199

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f71949a-ce07-4c08-8317-95bf86347199
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a8d97b728800","subject":"Contract check","message":"Hello"}

--- response: 201 in 59 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f71949a-ce07-4c08-8317-95bf86347199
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
Location: /v1/conversations/cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8","subject":"Contract check","status":"open","region":"eu","participants":["qa-ce14eb96e9c6","qa-a8d97b728800"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:39.427689153Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-59f5da94-ace4-4a1c-afc5-383a061ed341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59f5da94-ace4-4a1c-afc5-383a061ed341
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-59f5da94-ace4-4a1c-afc5-383a061ed341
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
Content-Length: 259

{"items":[{"id":"cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8","subject":"Contract check","status":"open","region":"eu","participants":["qa-ce14eb96e9c6","qa-a8d97b728800"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:39.427689153Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8
correlation: qa-e9ae0684-5c1c-4f46-8cb7-bf5f8180810b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9ae0684-5c1c-4f46-8cb7-bf5f8180810b
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9ae0684-5c1c-4f46-8cb7-bf5f8180810b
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
Content-Length: 237

{"id":"cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8","subject":"Contract check","status":"open","region":"eu","participants":["qa-ce14eb96e9c6","qa-a8d97b728800"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:39.427689153Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8/messages
correlation: qa-c7854549-9556-421c-b342-c0b4f7979575

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7854549-9556-421c-b342-c0b4f7979575
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7854549-9556-421c-b342-c0b4f7979575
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
Content-Length: 197

{"id":"msg_8dfe0899-1d33-467e-8035-e3e13826f2d5","conversationId":"cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8","sender":"qa-ce14eb96e9c6","body":"Second","createdAt":"2026-12-01T19:31:39.565517346Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8/messages
correlation: qa-bf60f7f8-5b3b-48de-88f8-189ec0716020

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf60f7f8-5b3b-48de-88f8-189ec0716020
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf60f7f8-5b3b-48de-88f8-189ec0716020
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_db357f97-83a7-41ce-82b6-885095c8bf56","conversationId":"cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8","sender":"qa-ce14eb96e9c6","body":"Hello","createdAt":"2026-12-01T19:31:39.427945314Z"},{"id":"msg_8dfe0899-1d33-467e-8035-e3e13826f2d5","conversationId":"cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8","sender":"qa-ce14eb96e9c6","body":"Second","createdAt":"2026-12-01T19:31:39.565517346Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a39ddc0d-83f5-456b-bbdb-f21cae5a781c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a39ddc0d-83f5-456b-bbdb-f21cae5a781c
Content-Type: application/json

--- request body ---
{"handle":"qa-a8d97b728800","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-a39ddc0d-83f5-456b-bbdb-f21cae5a781c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa0bf012-b81b-4dbd-a5a9-4f807ef9cac0"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8/read
correlation: qa-3e56e8b4-0f5c-4391-b639-851ba03d6c5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e56e8b4-0f5c-4391-b639-851ba03d6c5a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e56e8b4-0f5c-4391-b639-851ba03d6c5a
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
Content-Length: 77

{"conversationId":"cnv_8c4e64cb-6fb9-4179-a785-35266578c8a8","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-229cc83c-4b23-49e3-988c-575ec9a91980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-229cc83c-4b23-49e3-988c-575ec9a91980
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-229cc83c-4b23-49e3-988c-575ec9a91980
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-f33d5367-e31d-4f58-8435-0c159ea70e35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f33d5367-e31d-4f58-8435-0c159ea70e35
Content-Type: application/json

--- request body ---
{"handle":"qa-a8d97b728800","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f33d5367-e31d-4f58-8435-0c159ea70e35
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f33d5367-e31d-4f58-8435-0c159ea70e35"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0774a1e2-f858-4149-92a9-16f825c01284

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0774a1e2-f858-4149-92a9-16f825c01284
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0774a1e2-f858-4149-92a9-16f825c01284
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-54818ee6-d9cc-480c-a38d-f33ec8d2984f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54818ee6-d9cc-480c-a38d-f33ec8d2984f
Content-Type: application/json

--- request body ---
{"handle":"qa-ce14eb96e9c6","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54818ee6-d9cc-480c-a38d-f33ec8d2984f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-54818ee6-d9cc-480c-a38d-f33ec8d2984f"}
```
