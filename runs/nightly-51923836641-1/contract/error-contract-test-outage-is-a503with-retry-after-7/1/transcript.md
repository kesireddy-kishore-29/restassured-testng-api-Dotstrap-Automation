# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-d3c3507b-f45b-40e8-9627-86cf59c15af9` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-92bfccce-5a76-4b02-a86f-5a355b7b734e` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-25b246cf-28cd-4459-9e3a-7bdc1fbf6354` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-e0fff12c-a716-4590-aaee-ed8418d79321` |
| 5 | `GET /v1/conversations` | 503 | 32 | `qa-036b1673-69ff-49bc-840f-926151c373c3` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-05ed77bb-bd69-443a-b208-51ff6f12704f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-0c3e749e-aa30-43fa-98ce-81ff0447f605` |
| 8 | `POST /v1/auth/token` | 401 | 42 | `qa-c65303e6-b418-47d6-be03-1c8fa8361518` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-fa186156-3a0b-4b9e-b7df-a6b75259833e` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-75156123-50ee-4f84-b583-1c36be07773c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d3c3507b-f45b-40e8-9627-86cf59c15af9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3c3507b-f45b-40e8-9627-86cf59c15af9
Content-Type: application/json

--- request body ---
{"handle":"qa-727359a32d81","displayName":"QA 727359a32d81","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3c3507b-f45b-40e8-9627-86cf59c15af9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Location: /v1/accounts/qa-727359a32d81
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ce87c69-1fdb-49f0-853d-f204900d155d","handle":"qa-727359a32d81","displayName":"QA 727359a32d81","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.781968482Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-92bfccce-5a76-4b02-a86f-5a355b7b734e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92bfccce-5a76-4b02-a86f-5a355b7b734e
Content-Type: application/json

--- request body ---
{"handle":"qa-deb5a038ac6e","displayName":"QA deb5a038ac6e","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-92bfccce-5a76-4b02-a86f-5a355b7b734e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Location: /v1/accounts/qa-deb5a038ac6e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0c324de-cb51-4af6-b281-98c6f4eb1464","handle":"qa-deb5a038ac6e","displayName":"QA deb5a038ac6e","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.862176404Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-25b246cf-28cd-4459-9e3a-7bdc1fbf6354

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25b246cf-28cd-4459-9e3a-7bdc1fbf6354
Content-Type: application/json

--- request body ---
{"handle":"qa-727359a32d81","password":"****"}

--- response: 200 in 43 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-25b246cf-28cd-4459-9e3a-7bdc1fbf6354
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ce87c69-1fdb-49f0-853d-f204900d155d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e0fff12c-a716-4590-aaee-ed8418d79321

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0fff12c-a716-4590-aaee-ed8418d79321
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-deb5a038ac6e","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0fff12c-a716-4590-aaee-ed8418d79321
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
Location: /v1/conversations/cnv_a3117aac-6c66-4f70-8e27-7138e446468b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a3117aac-6c66-4f70-8e27-7138e446468b","subject":"Error contract","status":"open","region":"eu","participants":["qa-727359a32d81","qa-deb5a038ac6e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:54.953102589Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-036b1673-69ff-49bc-840f-926151c373c3

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: fb04234e-4029-4acb-a163-19cee7aa7821
X-Correlation-Id: qa-036b1673-69ff-49bc-840f-926151c373c3
Content-Type: application/json

--- response: 503 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-036b1673-69ff-49bc-840f-926151c373c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-036b1673-69ff-49bc-840f-926151c373c3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-05ed77bb-bd69-443a-b208-51ff6f12704f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05ed77bb-bd69-443a-b208-51ff6f12704f
Content-Type: application/json

--- request body ---
{"handle":"qa-deb5a038ac6e","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-05ed77bb-bd69-443a-b208-51ff6f12704f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0c324de-cb51-4af6-b281-98c6f4eb1464"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c3e749e-aa30-43fa-98ce-81ff0447f605

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c3e749e-aa30-43fa-98ce-81ff0447f605
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c3e749e-aa30-43fa-98ce-81ff0447f605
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
correlation: qa-c65303e6-b418-47d6-be03-1c8fa8361518

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c65303e6-b418-47d6-be03-1c8fa8361518
Content-Type: application/json

--- request body ---
{"handle":"qa-deb5a038ac6e","password":"****"}

--- response: 401 in 42 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c65303e6-b418-47d6-be03-1c8fa8361518
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c65303e6-b418-47d6-be03-1c8fa8361518"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa186156-3a0b-4b9e-b7df-a6b75259833e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa186156-3a0b-4b9e-b7df-a6b75259833e
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa186156-3a0b-4b9e-b7df-a6b75259833e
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
correlation: qa-75156123-50ee-4f84-b583-1c36be07773c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75156123-50ee-4f84-b583-1c36be07773c
Content-Type: application/json

--- request body ---
{"handle":"qa-727359a32d81","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75156123-50ee-4f84-b583-1c36be07773c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75156123-50ee-4f84-b583-1c36be07773c"}
```
