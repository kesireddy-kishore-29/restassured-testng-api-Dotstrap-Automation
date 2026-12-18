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
| 1 | `POST /v1/accounts` | 201 | 67 | `qa-bc33563d-e23f-48f7-9082-1a08496ff280` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-adb41d76-a771-4bed-aff1-582d3b9c4ad9` |
| 3 | `POST /v1/accounts` | 201 | 40 | `qa-67c0f31c-af15-48be-9d00-f34c1cc5cbb9` |
| 4 | `POST /v1/auth/token` | 200 | 44 | `qa-29710b38-0a8d-487c-b257-531ec7646417` |
| 5 | `POST /v1/conversations` | 201 | 17 | `qa-9e25a883-9bed-4dcf-a392-eb7c0729e657` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-454c0a03-2fbd-4364-a92c-db9fbe0d3d39` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-9648bcb5-861f-45d3-a02a-99359feb9497` |
| 8 | `DELETE /v1/accounts/me` | 204 | 59 | `qa-cdb6e579-745d-46be-b745-6f4857036df3` |
| 9 | `POST /v1/auth/token` | 401 | 39 | `qa-329349be-170b-4375-b708-90e584b816a8` |
| 10 | `POST /v1/auth/token` | 200 | 29 | `qa-87fc1c46-3d0f-456e-9f6d-fa81e1a1fc54` |
| 11 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-69239f19-3e81-4d1a-af42-bc1197e0794b` |
| 12 | `POST /v1/auth/token` | 401 | 30 | `qa-1f3b4ac8-8b9e-4576-9581-9b64326f5bf0` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-3cece00f-7724-4a78-ac1c-57c146c3e9c2` |
| 14 | `POST /v1/auth/token` | 401 | 38 | `qa-ba438d5a-2d26-4180-a914-c225199e0482` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc33563d-e23f-48f7-9082-1a08496ff280

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc33563d-e23f-48f7-9082-1a08496ff280
Content-Type: application/json

--- request body ---
{"handle":"qa-c3137f3cc25b","displayName":"QA c3137f3cc25b","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc33563d-e23f-48f7-9082-1a08496ff280
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-c3137f3cc25b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54330fc1-09f5-41b8-93c3-620bada5760e","handle":"qa-c3137f3cc25b","displayName":"QA c3137f3cc25b","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.859723979Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-adb41d76-a771-4bed-aff1-582d3b9c4ad9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adb41d76-a771-4bed-aff1-582d3b9c4ad9
Content-Type: application/json

--- request body ---
{"handle":"qa-93da1e7ab7f0","displayName":"QA 93da1e7ab7f0","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-adb41d76-a771-4bed-aff1-582d3b9c4ad9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Location: /v1/accounts/qa-93da1e7ab7f0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6fe238b5-11ca-4054-b405-650e18e738da","handle":"qa-93da1e7ab7f0","displayName":"QA 93da1e7ab7f0","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.918748784Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-67c0f31c-af15-48be-9d00-f34c1cc5cbb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67c0f31c-af15-48be-9d00-f34c1cc5cbb9
Content-Type: application/json

--- request body ---
{"handle":"qa-1a2a60e5672b","displayName":"QA 1a2a60e5672b","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-67c0f31c-af15-48be-9d00-f34c1cc5cbb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Location: /v1/accounts/qa-1a2a60e5672b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8765b7de-7c79-4322-87d0-de0582cb21d8","handle":"qa-1a2a60e5672b","displayName":"QA 1a2a60e5672b","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.974714109Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-29710b38-0a8d-487c-b257-531ec7646417

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29710b38-0a8d-487c-b257-531ec7646417
Content-Type: application/json

--- request body ---
{"handle":"qa-c3137f3cc25b","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-29710b38-0a8d-487c-b257-531ec7646417
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54330fc1-09f5-41b8-93c3-620bada5760e"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-9e25a883-9bed-4dcf-a392-eb7c0729e657

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e25a883-9bed-4dcf-a392-eb7c0729e657
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-93da1e7ab7f0","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e25a883-9bed-4dcf-a392-eb7c0729e657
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
Location: /v1/conversations/cnv_13b0819a-0a3f-4c13-9c69-5bbcab69e269
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_13b0819a-0a3f-4c13-9c69-5bbcab69e269","subject":"Error contract","status":"open","region":"eu","participants":["qa-c3137f3cc25b","qa-93da1e7ab7f0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.076538435Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-454c0a03-2fbd-4364-a92c-db9fbe0d3d39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-454c0a03-2fbd-4364-a92c-db9fbe0d3d39
Content-Type: application/json

--- request body ---
{"handle":"qa-1a2a60e5672b","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-454c0a03-2fbd-4364-a92c-db9fbe0d3d39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8765b7de-7c79-4322-87d0-de0582cb21d8"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_13b0819a-0a3f-4c13-9c69-5bbcab69e269/messages
correlation: qa-9648bcb5-861f-45d3-a02a-99359feb9497

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9648bcb5-861f-45d3-a02a-99359feb9497
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9648bcb5-861f-45d3-a02a-99359feb9497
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_13b0819a-0a3f-4c13-9c69-5bbcab69e269/messages","correlationId":"qa-9648bcb5-861f-45d3-a02a-99359feb9497"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cdb6e579-745d-46be-b745-6f4857036df3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdb6e579-745d-46be-b745-6f4857036df3
Content-Type: application/json

--- response: 204 in 59 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cdb6e579-745d-46be-b745-6f4857036df3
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
correlation: qa-329349be-170b-4375-b708-90e584b816a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-329349be-170b-4375-b708-90e584b816a8
Content-Type: application/json

--- request body ---
{"handle":"qa-1a2a60e5672b","password":"****"}

--- response: 401 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-329349be-170b-4375-b708-90e584b816a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-329349be-170b-4375-b708-90e584b816a8"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-87fc1c46-3d0f-456e-9f6d-fa81e1a1fc54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87fc1c46-3d0f-456e-9f6d-fa81e1a1fc54
Content-Type: application/json

--- request body ---
{"handle":"qa-93da1e7ab7f0","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-87fc1c46-3d0f-456e-9f6d-fa81e1a1fc54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6fe238b5-11ca-4054-b405-650e18e738da"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69239f19-3e81-4d1a-af42-bc1197e0794b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69239f19-3e81-4d1a-af42-bc1197e0794b
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69239f19-3e81-4d1a-af42-bc1197e0794b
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
correlation: qa-1f3b4ac8-8b9e-4576-9581-9b64326f5bf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f3b4ac8-8b9e-4576-9581-9b64326f5bf0
Content-Type: application/json

--- request body ---
{"handle":"qa-93da1e7ab7f0","password":"****"}

--- response: 401 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f3b4ac8-8b9e-4576-9581-9b64326f5bf0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f3b4ac8-8b9e-4576-9581-9b64326f5bf0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3cece00f-7724-4a78-ac1c-57c146c3e9c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cece00f-7724-4a78-ac1c-57c146c3e9c2
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3cece00f-7724-4a78-ac1c-57c146c3e9c2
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-ba438d5a-2d26-4180-a914-c225199e0482

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba438d5a-2d26-4180-a914-c225199e0482
Content-Type: application/json

--- request body ---
{"handle":"qa-c3137f3cc25b","password":"****"}

--- response: 401 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba438d5a-2d26-4180-a914-c225199e0482
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba438d5a-2d26-4180-a914-c225199e0482"}
```
