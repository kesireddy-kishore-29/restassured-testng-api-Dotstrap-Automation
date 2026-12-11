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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-554b052d-5662-4e1e-8573-331512fe2358` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-6ecbac26-a791-4853-87cc-0ebad8e95505` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-f83a6612-e675-4093-b076-5527abbad100` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-dd350766-57b6-417e-9437-a352d8b38155` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 8 | `qa-c08a62cc-8451-4ef2-b1fa-573f7c7c29f2` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-e6cff4fc-b446-4c20-80cf-bc7974825354` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-f288fd54-70ca-4a7b-a0b8-391a7d2c122d` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-f37e2396-b3e2-4dce-ae4d-9d6577a0c7d5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-a17d5cd4-537f-4478-a597-d005d8a307bf` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-3be40ab1-35da-47ff-b9be-e5164a87191b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-554b052d-5662-4e1e-8573-331512fe2358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-554b052d-5662-4e1e-8573-331512fe2358
Content-Type: application/json

--- request body ---
{"handle":"qa-53ed9beee340","displayName":"QA 53ed9beee340","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-554b052d-5662-4e1e-8573-331512fe2358
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Location: /v1/accounts/qa-53ed9beee340
X-Served-Region: eu
Content-Length: 181

{"id":"acc_969e4ed9-ebb0-4ac0-a9c6-b9749ed1aec2","handle":"qa-53ed9beee340","displayName":"QA 53ed9beee340","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.549752638Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6ecbac26-a791-4853-87cc-0ebad8e95505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ecbac26-a791-4853-87cc-0ebad8e95505
Content-Type: application/json

--- request body ---
{"handle":"qa-02ca4251ec42","displayName":"QA 02ca4251ec42","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ecbac26-a791-4853-87cc-0ebad8e95505
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Location: /v1/accounts/qa-02ca4251ec42
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba8509b8-3882-4a44-98a8-4a7e2609bbfb","handle":"qa-02ca4251ec42","displayName":"QA 02ca4251ec42","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.585342035Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f83a6612-e675-4093-b076-5527abbad100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f83a6612-e675-4093-b076-5527abbad100
Content-Type: application/json

--- request body ---
{"handle":"qa-53ed9beee340","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f83a6612-e675-4093-b076-5527abbad100
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_969e4ed9-ebb0-4ac0-a9c6-b9749ed1aec2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dd350766-57b6-417e-9437-a352d8b38155

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd350766-57b6-417e-9437-a352d8b38155
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-02ca4251ec42","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd350766-57b6-417e-9437-a352d8b38155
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
Location: /v1/conversations/cnv_6aca96a5-e9e7-473e-afc5-fa5cca2a9985
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6aca96a5-e9e7-473e-afc5-fa5cca2a9985","subject":"Error contract","status":"open","region":"eu","participants":["qa-53ed9beee340","qa-02ca4251ec42"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.648534016Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_6aca96a5-e9e7-473e-afc5-fa5cca2a9985/messages
correlation: qa-c08a62cc-8451-4ef2-b1fa-573f7c7c29f2

--- request headers ---
Accept: application/json
X-Fault-Key: 0e51e92d-759e-489e-83b3-199f52d2926b
X-Fault: unavailable-once
X-Correlation-Id: qa-c08a62cc-8451-4ef2-b1fa-573f7c7c29f2
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c08a62cc-8451-4ef2-b1fa-573f7c7c29f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_6aca96a5-e9e7-473e-afc5-fa5cca2a9985/messages","correlationId":"qa-c08a62cc-8451-4ef2-b1fa-573f7c7c29f2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e6cff4fc-b446-4c20-80cf-bc7974825354

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6cff4fc-b446-4c20-80cf-bc7974825354
Content-Type: application/json

--- request body ---
{"handle":"qa-02ca4251ec42","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6cff4fc-b446-4c20-80cf-bc7974825354
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba8509b8-3882-4a44-98a8-4a7e2609bbfb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f288fd54-70ca-4a7b-a0b8-391a7d2c122d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f288fd54-70ca-4a7b-a0b8-391a7d2c122d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f288fd54-70ca-4a7b-a0b8-391a7d2c122d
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
correlation: qa-f37e2396-b3e2-4dce-ae4d-9d6577a0c7d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f37e2396-b3e2-4dce-ae4d-9d6577a0c7d5
Content-Type: application/json

--- request body ---
{"handle":"qa-02ca4251ec42","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f37e2396-b3e2-4dce-ae4d-9d6577a0c7d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f37e2396-b3e2-4dce-ae4d-9d6577a0c7d5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a17d5cd4-537f-4478-a597-d005d8a307bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a17d5cd4-537f-4478-a597-d005d8a307bf
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a17d5cd4-537f-4478-a597-d005d8a307bf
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
correlation: qa-3be40ab1-35da-47ff-b9be-e5164a87191b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3be40ab1-35da-47ff-b9be-e5164a87191b
Content-Type: application/json

--- request body ---
{"handle":"qa-53ed9beee340","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3be40ab1-35da-47ff-b9be-e5164a87191b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3be40ab1-35da-47ff-b9be-e5164a87191b"}
```
