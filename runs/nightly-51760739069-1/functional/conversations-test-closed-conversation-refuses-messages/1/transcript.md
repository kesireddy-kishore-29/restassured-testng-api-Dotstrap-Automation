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
| 1 | `POST /v1/accounts` | 201 | 340 | `qa-e01c81b9-b08b-4344-981d-b014efc46e59` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-18bfafad-966f-43db-a1ba-c81129ff26c4` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-7ab84092-3dec-4c1f-ace5-268d60ce4986` |
| 4 | `POST /v1/conversations` | 201 | 39 | `qa-e18fa664-a38c-47c4-b620-0999ab63ffe1` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 18 | `qa-47085a8a-c5db-4d72-a87a-498adc33e605` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-72c41113-d679-4c1b-a724-b96f0e0dcacf` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 31 | `qa-684ae52d-5915-4e36-ae2b-a7d99d8f5988` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-db6526c1-b89f-4a6f-802b-3f85814d4c80` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-9e4828d3-18ee-4cac-8066-e24d09bac80a` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f4e8cb5d-b40e-4218-b991-fa16adf9aa4e` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-17c9d11c-42e9-47fe-a36c-c2ea44f00159` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e01c81b9-b08b-4344-981d-b014efc46e59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e01c81b9-b08b-4344-981d-b014efc46e59
Content-Type: application/json

--- request body ---
{"handle":"qa-1f71b4ee8ce8","displayName":"QA 1f71b4ee8ce8","password":"****","region":"eu"}

--- response: 201 in 340 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-e01c81b9-b08b-4344-981d-b014efc46e59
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
Location: /v1/accounts/qa-1f71b4ee8ce8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a79438da-e2af-48e2-ab16-d98aee3c7155","handle":"qa-1f71b4ee8ce8","displayName":"QA 1f71b4ee8ce8","region":"eu","role":"user","createdAt":"2026-12-25T09:11:03.320082410Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-18bfafad-966f-43db-a1ba-c81129ff26c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18bfafad-966f-43db-a1ba-c81129ff26c4
Content-Type: application/json

--- request body ---
{"handle":"qa-a714dc555bc5","displayName":"QA a714dc555bc5","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-18bfafad-966f-43db-a1ba-c81129ff26c4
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
Location: /v1/accounts/qa-a714dc555bc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_176c28d7-29e5-4adf-94a9-9370ba3b4b06","handle":"qa-a714dc555bc5","displayName":"QA a714dc555bc5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:03.654992514Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7ab84092-3dec-4c1f-ace5-268d60ce4986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ab84092-3dec-4c1f-ace5-268d60ce4986
Content-Type: application/json

--- request body ---
{"handle":"qa-1f71b4ee8ce8","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ab84092-3dec-4c1f-ace5-268d60ce4986
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a79438da-e2af-48e2-ab16-d98aee3c7155"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e18fa664-a38c-47c4-b620-0999ab63ffe1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e18fa664-a38c-47c4-b620-0999ab63ffe1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a714dc555bc5","subject":"Quick question","message":"Hi"}

--- response: 201 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-e18fa664-a38c-47c4-b620-0999ab63ffe1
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
Location: /v1/conversations/cnv_d6c1701d-68f0-4c28-a7eb-6ce6b2f4cb9d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d6c1701d-68f0-4c28-a7eb-6ce6b2f4cb9d","subject":"Quick question","status":"open","region":"eu","participants":["qa-1f71b4ee8ce8","qa-a714dc555bc5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:03.762216750Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d6c1701d-68f0-4c28-a7eb-6ce6b2f4cb9d/close
correlation: qa-47085a8a-c5db-4d72-a87a-498adc33e605

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47085a8a-c5db-4d72-a87a-498adc33e605
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-47085a8a-c5db-4d72-a87a-498adc33e605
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

{"id":"cnv_d6c1701d-68f0-4c28-a7eb-6ce6b2f4cb9d","subject":"Quick question","status":"closed","region":"eu","participants":["qa-1f71b4ee8ce8","qa-a714dc555bc5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:03.762216750Z","closedAt":"2026-12-25T09:11:03.837928933Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-72c41113-d679-4c1b-a724-b96f0e0dcacf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72c41113-d679-4c1b-a724-b96f0e0dcacf
Content-Type: application/json

--- request body ---
{"handle":"qa-a714dc555bc5","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-72c41113-d679-4c1b-a724-b96f0e0dcacf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_176c28d7-29e5-4adf-94a9-9370ba3b4b06"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d6c1701d-68f0-4c28-a7eb-6ce6b2f4cb9d/messages
correlation: qa-684ae52d-5915-4e36-ae2b-a7d99d8f5988

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-684ae52d-5915-4e36-ae2b-a7d99d8f5988
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-684ae52d-5915-4e36-ae2b-a7d99d8f5988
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_d6c1701d-68f0-4c28-a7eb-6ce6b2f4cb9d/messages","correlationId":"qa-684ae52d-5915-4e36-ae2b-a7d99d8f5988"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db6526c1-b89f-4a6f-802b-3f85814d4c80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db6526c1-b89f-4a6f-802b-3f85814d4c80
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db6526c1-b89f-4a6f-802b-3f85814d4c80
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
correlation: qa-9e4828d3-18ee-4cac-8066-e24d09bac80a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e4828d3-18ee-4cac-8066-e24d09bac80a
Content-Type: application/json

--- request body ---
{"handle":"qa-a714dc555bc5","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e4828d3-18ee-4cac-8066-e24d09bac80a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e4828d3-18ee-4cac-8066-e24d09bac80a"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4e8cb5d-b40e-4218-b991-fa16adf9aa4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4e8cb5d-b40e-4218-b991-fa16adf9aa4e
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4e8cb5d-b40e-4218-b991-fa16adf9aa4e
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-17c9d11c-42e9-47fe-a36c-c2ea44f00159

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17c9d11c-42e9-47fe-a36c-c2ea44f00159
Content-Type: application/json

--- request body ---
{"handle":"qa-1f71b4ee8ce8","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17c9d11c-42e9-47fe-a36c-c2ea44f00159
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17c9d11c-42e9-47fe-a36c-c2ea44f00159"}
```
