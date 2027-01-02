# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-a7caefd5-4d77-475e-81f9-870dff4e5e05` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-3197e582-b12b-4bde-9a01-a785b3192dd9` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-5414ec1e-4a72-49e1-9e40-0853b0662c8a` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-ed773c43-bc9b-493c-9f62-b85efcc830dc` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 16 | `qa-8ba3133e-2ba5-4e06-b6ec-4aeefe1be3f4` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-877721b8-9e5a-4ccf-8353-eea9338b1c41` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-31ac5c0c-11d7-4254-9327-05107d5be8a4` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-7ef99477-bb9c-4903-a1b2-e08d4ef58b24` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-a2031fc1-2433-447d-a6f1-e606d722d110` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-23096035-b014-4ebc-9d4e-db172634f154` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a7caefd5-4d77-475e-81f9-870dff4e5e05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7caefd5-4d77-475e-81f9-870dff4e5e05
Content-Type: application/json

--- request body ---
{"handle":"qa-58d09bbe394c","displayName":"QA 58d09bbe394c","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7caefd5-4d77-475e-81f9-870dff4e5e05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Location: /v1/accounts/qa-58d09bbe394c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae338c08-be9c-448a-a255-4528a343a4cc","handle":"qa-58d09bbe394c","displayName":"QA 58d09bbe394c","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.500923673Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3197e582-b12b-4bde-9a01-a785b3192dd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3197e582-b12b-4bde-9a01-a785b3192dd9
Content-Type: application/json

--- request body ---
{"handle":"qa-4c8b64a36b04","displayName":"QA 4c8b64a36b04","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-3197e582-b12b-4bde-9a01-a785b3192dd9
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
Location: /v1/accounts/qa-4c8b64a36b04
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d15ac754-8336-48fa-b969-7cb2d93a0884","handle":"qa-4c8b64a36b04","displayName":"QA 4c8b64a36b04","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.533255941Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5414ec1e-4a72-49e1-9e40-0853b0662c8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5414ec1e-4a72-49e1-9e40-0853b0662c8a
Content-Type: application/json

--- request body ---
{"handle":"qa-58d09bbe394c","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-5414ec1e-4a72-49e1-9e40-0853b0662c8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae338c08-be9c-448a-a255-4528a343a4cc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ed773c43-bc9b-493c-9f62-b85efcc830dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed773c43-bc9b-493c-9f62-b85efcc830dc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4c8b64a36b04","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed773c43-bc9b-493c-9f62-b85efcc830dc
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
Location: /v1/conversations/cnv_ac4411df-8a58-4244-8bd5-2a7fbb5ded6e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ac4411df-8a58-4244-8bd5-2a7fbb5ded6e","subject":"Error contract","status":"open","region":"eu","participants":["qa-58d09bbe394c","qa-4c8b64a36b04"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.628062319Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_ac4411df-8a58-4244-8bd5-2a7fbb5ded6e/messages
correlation: qa-8ba3133e-2ba5-4e06-b6ec-4aeefe1be3f4

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 94e917bf-5e36-4e55-9b2c-26f785ff63e8
X-Correlation-Id: qa-8ba3133e-2ba5-4e06-b6ec-4aeefe1be3f4
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ba3133e-2ba5-4e06-b6ec-4aeefe1be3f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_ac4411df-8a58-4244-8bd5-2a7fbb5ded6e/messages","correlationId":"qa-8ba3133e-2ba5-4e06-b6ec-4aeefe1be3f4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-877721b8-9e5a-4ccf-8353-eea9338b1c41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-877721b8-9e5a-4ccf-8353-eea9338b1c41
Content-Type: application/json

--- request body ---
{"handle":"qa-4c8b64a36b04","password":"****"}

--- response: 200 in 49 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-877721b8-9e5a-4ccf-8353-eea9338b1c41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d15ac754-8336-48fa-b969-7cb2d93a0884"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-31ac5c0c-11d7-4254-9327-05107d5be8a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31ac5c0c-11d7-4254-9327-05107d5be8a4
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-31ac5c0c-11d7-4254-9327-05107d5be8a4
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
correlation: qa-7ef99477-bb9c-4903-a1b2-e08d4ef58b24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ef99477-bb9c-4903-a1b2-e08d4ef58b24
Content-Type: application/json

--- request body ---
{"handle":"qa-4c8b64a36b04","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ef99477-bb9c-4903-a1b2-e08d4ef58b24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ef99477-bb9c-4903-a1b2-e08d4ef58b24"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2031fc1-2433-447d-a6f1-e606d722d110

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2031fc1-2433-447d-a6f1-e606d722d110
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2031fc1-2433-447d-a6f1-e606d722d110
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
correlation: qa-23096035-b014-4ebc-9d4e-db172634f154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23096035-b014-4ebc-9d4e-db172634f154
Content-Type: application/json

--- request body ---
{"handle":"qa-58d09bbe394c","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23096035-b014-4ebc-9d4e-db172634f154
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23096035-b014-4ebc-9d4e-db172634f154"}
```
