# Transcript: A closed conversation refuses new messages with 409

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#closedConversationRefusesMessages` |
| Features | FEAT-CONV-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 473 | `qa-8537cfce-97b2-49b0-a591-990a2c827a84` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-82c429eb-e966-47ff-a075-3e15cd493339` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-f9396af5-211c-4813-a3d3-9bbb92effbac` |
| 4 | `POST /v1/conversations` | 201 | 50 | `qa-809ea4fe-713e-4790-8c4c-baa13f7636b4` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 24 | `qa-594919aa-8367-4f99-a5db-5135690bc1e1` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-5c8963d0-f223-4ddb-a616-3c1603a595e7` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 30 | `qa-c19cd6c1-26ab-476c-8688-572384edef37` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-34c945bb-b934-446f-9c5c-76777382a0cd` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-82541d7f-b8f4-4667-8f19-449f908ed15b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-4191b5b2-081c-40ca-aa99-0391153289f3` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-31395645-4772-4702-bf25-bca3b9c0ee03` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8537cfce-97b2-49b0-a591-990a2c827a84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8537cfce-97b2-49b0-a591-990a2c827a84
Content-Type: application/json

--- request body ---
{"handle":"qa-3c93dc310ecb","displayName":"QA 3c93dc310ecb","password":"****","region":"eu"}

--- response: 201 in 473 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-8537cfce-97b2-49b0-a591-990a2c827a84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 11
Location: /v1/accounts/qa-3c93dc310ecb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a8a2f1f-d934-47e6-9a3e-ab611873ceef","handle":"qa-3c93dc310ecb","displayName":"QA 3c93dc310ecb","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.595818387Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-82c429eb-e966-47ff-a075-3e15cd493339

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82c429eb-e966-47ff-a075-3e15cd493339
Content-Type: application/json

--- request body ---
{"handle":"qa-cf4302a033cc","displayName":"QA cf4302a033cc","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-82c429eb-e966-47ff-a075-3e15cd493339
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
Location: /v1/accounts/qa-cf4302a033cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03f36ac6-77c9-47c8-bd15-fe210ada2ed8","handle":"qa-cf4302a033cc","displayName":"QA cf4302a033cc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.995749285Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f9396af5-211c-4813-a3d3-9bbb92effbac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9396af5-211c-4813-a3d3-9bbb92effbac
Content-Type: application/json

--- request body ---
{"handle":"qa-3c93dc310ecb","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9396af5-211c-4813-a3d3-9bbb92effbac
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a8a2f1f-d934-47e6-9a3e-ab611873ceef"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-809ea4fe-713e-4790-8c4c-baa13f7636b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-809ea4fe-713e-4790-8c4c-baa13f7636b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cf4302a033cc","subject":"Quick question","message":"Hi"}

--- response: 201 in 50 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-809ea4fe-713e-4790-8c4c-baa13f7636b4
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
Location: /v1/conversations/cnv_016fb47e-41ec-452f-99f2-f1416967a989
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_016fb47e-41ec-452f-99f2-f1416967a989","subject":"Quick question","status":"open","region":"eu","participants":["qa-3c93dc310ecb","qa-cf4302a033cc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:55.122602533Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_016fb47e-41ec-452f-99f2-f1416967a989/close
correlation: qa-594919aa-8367-4f99-a5db-5135690bc1e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-594919aa-8367-4f99-a5db-5135690bc1e1
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-594919aa-8367-4f99-a5db-5135690bc1e1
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
Content-Length: 283

{"id":"cnv_016fb47e-41ec-452f-99f2-f1416967a989","subject":"Quick question","status":"closed","region":"eu","participants":["qa-3c93dc310ecb","qa-cf4302a033cc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:55.122602533Z","closedAt":"2026-12-06T10:32:55.252769923Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5c8963d0-f223-4ddb-a616-3c1603a595e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c8963d0-f223-4ddb-a616-3c1603a595e7
Content-Type: application/json

--- request body ---
{"handle":"qa-cf4302a033cc","password":"****"}

--- response: 200 in 21 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c8963d0-f223-4ddb-a616-3c1603a595e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03f36ac6-77c9-47c8-bd15-fe210ada2ed8"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_016fb47e-41ec-452f-99f2-f1416967a989/messages
correlation: qa-c19cd6c1-26ab-476c-8688-572384edef37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c19cd6c1-26ab-476c-8688-572384edef37
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 30 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c19cd6c1-26ab-476c-8688-572384edef37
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
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_016fb47e-41ec-452f-99f2-f1416967a989/messages","correlationId":"qa-c19cd6c1-26ab-476c-8688-572384edef37"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-34c945bb-b934-446f-9c5c-76777382a0cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34c945bb-b934-446f-9c5c-76777382a0cd
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-34c945bb-b934-446f-9c5c-76777382a0cd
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
correlation: qa-82541d7f-b8f4-4667-8f19-449f908ed15b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82541d7f-b8f4-4667-8f19-449f908ed15b
Content-Type: application/json

--- request body ---
{"handle":"qa-cf4302a033cc","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82541d7f-b8f4-4667-8f19-449f908ed15b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82541d7f-b8f4-4667-8f19-449f908ed15b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4191b5b2-081c-40ca-aa99-0391153289f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4191b5b2-081c-40ca-aa99-0391153289f3
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4191b5b2-081c-40ca-aa99-0391153289f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-31395645-4772-4702-bf25-bca3b9c0ee03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31395645-4772-4702-bf25-bca3b9c0ee03
Content-Type: application/json

--- request body ---
{"handle":"qa-3c93dc310ecb","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31395645-4772-4702-bf25-bca3b9c0ee03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-31395645-4772-4702-bf25-bca3b9c0ee03"}
```
