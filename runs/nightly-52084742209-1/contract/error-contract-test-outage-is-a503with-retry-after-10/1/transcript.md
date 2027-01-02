# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-abd64893-b4db-4711-b092-997c2935a448` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-f4c2fd8a-97ae-44ed-93b0-6cec7384b8cc` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-688e71e4-e8fe-4d95-96b9-cb85ab44f839` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-e9785676-e504-4d35-ba9c-9301a980b4af` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 19 | `qa-8b014989-5416-4a55-a80a-f4184568a3f1` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-93901de5-77e2-4bd7-886e-9fb37341feba` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-3d21e92b-6419-4271-ab18-b6c1f229c132` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-735dbaea-4f87-4d20-903c-f5799fc42823` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-64847bae-d696-444e-aa0c-9a67508ea0a9` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-1738199f-11b8-4993-9495-715e98bbeb76` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-abd64893-b4db-4711-b092-997c2935a448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abd64893-b4db-4711-b092-997c2935a448
Content-Type: application/json

--- request body ---
{"handle":"qa-b0e8de379e19","displayName":"QA b0e8de379e19","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-abd64893-b4db-4711-b092-997c2935a448
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 9
Location: /v1/accounts/qa-b0e8de379e19
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cdedf05e-db6d-430f-8ba4-0f5651f9742e","handle":"qa-b0e8de379e19","displayName":"QA b0e8de379e19","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.959627967Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f4c2fd8a-97ae-44ed-93b0-6cec7384b8cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4c2fd8a-97ae-44ed-93b0-6cec7384b8cc
Content-Type: application/json

--- request body ---
{"handle":"qa-5c8f9cc3c882","displayName":"QA 5c8f9cc3c882","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4c2fd8a-97ae-44ed-93b0-6cec7384b8cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Location: /v1/accounts/qa-5c8f9cc3c882
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a445c6c8-7830-47c2-b21b-68ff94c7a446","handle":"qa-5c8f9cc3c882","displayName":"QA 5c8f9cc3c882","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.983492563Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-688e71e4-e8fe-4d95-96b9-cb85ab44f839

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-688e71e4-e8fe-4d95-96b9-cb85ab44f839
Content-Type: application/json

--- request body ---
{"handle":"qa-b0e8de379e19","password":"****"}

--- response: 200 in 49 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-688e71e4-e8fe-4d95-96b9-cb85ab44f839
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cdedf05e-db6d-430f-8ba4-0f5651f9742e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e9785676-e504-4d35-ba9c-9301a980b4af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9785676-e504-4d35-ba9c-9301a980b4af
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5c8f9cc3c882","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9785676-e504-4d35-ba9c-9301a980b4af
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
Location: /v1/conversations/cnv_7d5d1fec-9dff-435d-831f-eb41503e63de
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7d5d1fec-9dff-435d-831f-eb41503e63de","subject":"Error contract","status":"open","region":"eu","participants":["qa-b0e8de379e19","qa-5c8f9cc3c882"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.066936802Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7d5d1fec-9dff-435d-831f-eb41503e63de/messages
correlation: qa-8b014989-5416-4a55-a80a-f4184568a3f1

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b757690a-f58d-452b-a414-5ccd859f754c
X-Correlation-Id: qa-8b014989-5416-4a55-a80a-f4184568a3f1
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b014989-5416-4a55-a80a-f4184568a3f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_7d5d1fec-9dff-435d-831f-eb41503e63de/messages","correlationId":"qa-8b014989-5416-4a55-a80a-f4184568a3f1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-93901de5-77e2-4bd7-886e-9fb37341feba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93901de5-77e2-4bd7-886e-9fb37341feba
Content-Type: application/json

--- request body ---
{"handle":"qa-5c8f9cc3c882","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-93901de5-77e2-4bd7-886e-9fb37341feba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a445c6c8-7830-47c2-b21b-68ff94c7a446"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d21e92b-6419-4271-ab18-b6c1f229c132

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d21e92b-6419-4271-ab18-b6c1f229c132
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d21e92b-6419-4271-ab18-b6c1f229c132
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-735dbaea-4f87-4d20-903c-f5799fc42823

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-735dbaea-4f87-4d20-903c-f5799fc42823
Content-Type: application/json

--- request body ---
{"handle":"qa-5c8f9cc3c882","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-735dbaea-4f87-4d20-903c-f5799fc42823
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-735dbaea-4f87-4d20-903c-f5799fc42823"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-64847bae-d696-444e-aa0c-9a67508ea0a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64847bae-d696-444e-aa0c-9a67508ea0a9
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-64847bae-d696-444e-aa0c-9a67508ea0a9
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1738199f-11b8-4993-9495-715e98bbeb76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1738199f-11b8-4993-9495-715e98bbeb76
Content-Type: application/json

--- request body ---
{"handle":"qa-b0e8de379e19","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1738199f-11b8-4993-9495-715e98bbeb76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1738199f-11b8-4993-9495-715e98bbeb76"}
```
