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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-dd4d0fe4-884d-43dd-bc06-6d4551a20d19` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-cd45b5f1-8dc7-4789-b808-2d1e07488c29` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-e890c734-0d56-4509-b805-649577b57efa` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-c59fd43b-e6c4-4296-a6ee-ad00e9e70dd0` |
| 5 | `GET /v1/conversations` | 200 | 42 | `qa-1eeaf358-7ae7-4c47-a700-902c5f4838f5` |
| 6 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-63443950-e866-4311-8094-b143ab60226d` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 3 | `qa-70268070-ea40-44e1-937e-c2cda7a0f737` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-f35cf54b-064f-4b2e-94be-141fa9112078` |
| 9 | `POST /v1/auth/token` | 200 | 11 | `qa-4e96b10b-cffc-487e-bee4-cd83f51ea594` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 6 | `qa-77d27ff3-f0a3-4cba-a87a-8ccdaa0ce023` |
| 11 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-c9e46844-787e-42a0-a9c1-1c98a156ce12` |
| 12 | `POST /v1/auth/token` | 401 | 7 | `qa-d7456a71-9998-48b7-b18d-b7719e5d87ff` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7a0453c9-a689-47e2-9786-c3faf37f6c11` |
| 14 | `POST /v1/auth/token` | 401 | 4 | `qa-593547a6-d95f-4f39-a5f1-0f91ef0263bc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dd4d0fe4-884d-43dd-bc06-6d4551a20d19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd4d0fe4-884d-43dd-bc06-6d4551a20d19
Content-Type: application/json

--- request body ---
{"handle":"qa-7d38b54df5f9","displayName":"QA 7d38b54df5f9","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd4d0fe4-884d-43dd-bc06-6d4551a20d19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 7
Location: /v1/accounts/qa-7d38b54df5f9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f70f67a-f9da-47c5-8e0f-58c85d9fc6cd","handle":"qa-7d38b54df5f9","displayName":"QA 7d38b54df5f9","region":"eu","role":"user","createdAt":"2026-12-27T08:59:01.094456876Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cd45b5f1-8dc7-4789-b808-2d1e07488c29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd45b5f1-8dc7-4789-b808-2d1e07488c29
Content-Type: application/json

--- request body ---
{"handle":"qa-9c253024834e","displayName":"QA 9c253024834e","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd45b5f1-8dc7-4789-b808-2d1e07488c29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Location: /v1/accounts/qa-9c253024834e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8aad4365-c880-4d8c-a552-12007b1d9856","handle":"qa-9c253024834e","displayName":"QA 9c253024834e","region":"eu","role":"user","createdAt":"2026-12-27T08:59:01.123159198Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e890c734-0d56-4509-b805-649577b57efa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e890c734-0d56-4509-b805-649577b57efa
Content-Type: application/json

--- request body ---
{"handle":"qa-7d38b54df5f9","password":"****"}

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e890c734-0d56-4509-b805-649577b57efa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f70f67a-f9da-47c5-8e0f-58c85d9fc6cd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c59fd43b-e6c4-4296-a6ee-ad00e9e70dd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c59fd43b-e6c4-4296-a6ee-ad00e9e70dd0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9c253024834e","subject":"Contract check","message":"Hello"}

--- response: 201 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c59fd43b-e6c4-4296-a6ee-ad00e9e70dd0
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
Location: /v1/conversations/cnv_117e845a-cebf-4ae3-b3de-93afe8040355
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_117e845a-cebf-4ae3-b3de-93afe8040355","subject":"Contract check","status":"open","region":"eu","participants":["qa-7d38b54df5f9","qa-9c253024834e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:01.157394787Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-1eeaf358-7ae7-4c47-a700-902c5f4838f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1eeaf358-7ae7-4c47-a700-902c5f4838f5
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-1eeaf358-7ae7-4c47-a700-902c5f4838f5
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

{"items":[{"id":"cnv_117e845a-cebf-4ae3-b3de-93afe8040355","subject":"Contract check","status":"open","region":"eu","participants":["qa-7d38b54df5f9","qa-9c253024834e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:01.157394787Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_117e845a-cebf-4ae3-b3de-93afe8040355
correlation: qa-63443950-e866-4311-8094-b143ab60226d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63443950-e866-4311-8094-b143ab60226d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-63443950-e866-4311-8094-b143ab60226d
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

{"id":"cnv_117e845a-cebf-4ae3-b3de-93afe8040355","subject":"Contract check","status":"open","region":"eu","participants":["qa-7d38b54df5f9","qa-9c253024834e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:01.157394787Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_117e845a-cebf-4ae3-b3de-93afe8040355/messages
correlation: qa-70268070-ea40-44e1-937e-c2cda7a0f737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70268070-ea40-44e1-937e-c2cda7a0f737
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-70268070-ea40-44e1-937e-c2cda7a0f737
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

{"id":"msg_d8ae1c52-e30b-4442-b665-38ad824a0e9f","conversationId":"cnv_117e845a-cebf-4ae3-b3de-93afe8040355","sender":"qa-7d38b54df5f9","body":"Second","createdAt":"2026-12-27T08:59:01.260912347Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_117e845a-cebf-4ae3-b3de-93afe8040355/messages
correlation: qa-f35cf54b-064f-4b2e-94be-141fa9112078

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f35cf54b-064f-4b2e-94be-141fa9112078
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f35cf54b-064f-4b2e-94be-141fa9112078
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

{"items":[{"id":"msg_d5bd7703-c592-420c-b0d5-a3c5d3df59d4","conversationId":"cnv_117e845a-cebf-4ae3-b3de-93afe8040355","sender":"qa-7d38b54df5f9","body":"Hello","createdAt":"2026-12-27T08:59:01.157409369Z"},{"id":"msg_d8ae1c52-e30b-4442-b665-38ad824a0e9f","conversationId":"cnv_117e845a-cebf-4ae3-b3de-93afe8040355","sender":"qa-7d38b54df5f9","body":"Second","createdAt":"2026-12-27T08:59:01.260912347Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-4e96b10b-cffc-487e-bee4-cd83f51ea594

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e96b10b-cffc-487e-bee4-cd83f51ea594
Content-Type: application/json

--- request body ---
{"handle":"qa-9c253024834e","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e96b10b-cffc-487e-bee4-cd83f51ea594
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8aad4365-c880-4d8c-a552-12007b1d9856"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_117e845a-cebf-4ae3-b3de-93afe8040355/read
correlation: qa-77d27ff3-f0a3-4cba-a87a-8ccdaa0ce023

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77d27ff3-f0a3-4cba-a87a-8ccdaa0ce023
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-77d27ff3-f0a3-4cba-a87a-8ccdaa0ce023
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

{"conversationId":"cnv_117e845a-cebf-4ae3-b3de-93afe8040355","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c9e46844-787e-42a0-a9c1-1c98a156ce12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9e46844-787e-42a0-a9c1-1c98a156ce12
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c9e46844-787e-42a0-a9c1-1c98a156ce12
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
correlation: qa-d7456a71-9998-48b7-b18d-b7719e5d87ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7456a71-9998-48b7-b18d-b7719e5d87ff
Content-Type: application/json

--- request body ---
{"handle":"qa-9c253024834e","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7456a71-9998-48b7-b18d-b7719e5d87ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7456a71-9998-48b7-b18d-b7719e5d87ff"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7a0453c9-a689-47e2-9786-c3faf37f6c11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a0453c9-a689-47e2-9786-c3faf37f6c11
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7a0453c9-a689-47e2-9786-c3faf37f6c11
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
correlation: qa-593547a6-d95f-4f39-a5f1-0f91ef0263bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-593547a6-d95f-4f39-a5f1-0f91ef0263bc
Content-Type: application/json

--- request body ---
{"handle":"qa-7d38b54df5f9","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-593547a6-d95f-4f39-a5f1-0f91ef0263bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-593547a6-d95f-4f39-a5f1-0f91ef0263bc"}
```
