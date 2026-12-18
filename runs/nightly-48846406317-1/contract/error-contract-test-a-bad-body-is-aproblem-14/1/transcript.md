# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-d5b45ba4-7a06-4210-95b2-8736febc4f09` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-a942b958-d59d-40c5-848a-12aae5e45a1f` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-7b898172-d735-46ca-a72e-876b88c9cef1` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-fabb21ce-c2b0-40af-bf7d-92ac5e94c5ae` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 17 | `qa-58e3baed-cb4d-4ea1-a6d2-fc60855a5813` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-f694c434-0cc9-4263-825e-807848c249e3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-97743dd6-23f2-4e76-97bc-24749b9f7b12` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-1e75fd1a-9c53-4291-88cb-3c2b8e3e0fe3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-d76dc34f-7d9b-4346-903b-89578b678c85` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-853e8378-0382-40c9-9cf7-679dc9c1c39b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5b45ba4-7a06-4210-95b2-8736febc4f09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5b45ba4-7a06-4210-95b2-8736febc4f09
Content-Type: application/json

--- request body ---
{"handle":"qa-0207d3c39fa8","displayName":"QA 0207d3c39fa8","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5b45ba4-7a06-4210-95b2-8736febc4f09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 6
Location: /v1/accounts/qa-0207d3c39fa8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b01c01d7-cece-4437-8d97-9b5d350e0308","handle":"qa-0207d3c39fa8","displayName":"QA 0207d3c39fa8","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.630649765Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a942b958-d59d-40c5-848a-12aae5e45a1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a942b958-d59d-40c5-848a-12aae5e45a1f
Content-Type: application/json

--- request body ---
{"handle":"qa-af21e4708000","displayName":"QA af21e4708000","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a942b958-d59d-40c5-848a-12aae5e45a1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Location: /v1/accounts/qa-af21e4708000
X-Served-Region: eu
Content-Length: 181

{"id":"acc_671083c5-d41c-47be-8379-f22796676eae","handle":"qa-af21e4708000","displayName":"QA af21e4708000","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.693194440Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7b898172-d735-46ca-a72e-876b88c9cef1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b898172-d735-46ca-a72e-876b88c9cef1
Content-Type: application/json

--- request body ---
{"handle":"qa-0207d3c39fa8","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b898172-d735-46ca-a72e-876b88c9cef1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b01c01d7-cece-4437-8d97-9b5d350e0308"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fabb21ce-c2b0-40af-bf7d-92ac5e94c5ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fabb21ce-c2b0-40af-bf7d-92ac5e94c5ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-af21e4708000","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fabb21ce-c2b0-40af-bf7d-92ac5e94c5ae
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
Location: /v1/conversations/cnv_24e961c1-deda-4c8b-baa4-ac22bf85e861
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_24e961c1-deda-4c8b-baa4-ac22bf85e861","subject":"Error contract","status":"open","region":"eu","participants":["qa-0207d3c39fa8","qa-af21e4708000"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.829111971Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_24e961c1-deda-4c8b-baa4-ac22bf85e861/messages
correlation: qa-58e3baed-cb4d-4ea1-a6d2-fc60855a5813

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e3baed-cb4d-4ea1-a6d2-fc60855a5813
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58e3baed-cb4d-4ea1-a6d2-fc60855a5813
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_24e961c1-deda-4c8b-baa4-ac22bf85e861/messages","correlationId":"qa-58e3baed-cb4d-4ea1-a6d2-fc60855a5813","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f694c434-0cc9-4263-825e-807848c249e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f694c434-0cc9-4263-825e-807848c249e3
Content-Type: application/json

--- request body ---
{"handle":"qa-af21e4708000","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f694c434-0cc9-4263-825e-807848c249e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_671083c5-d41c-47be-8379-f22796676eae"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97743dd6-23f2-4e76-97bc-24749b9f7b12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97743dd6-23f2-4e76-97bc-24749b9f7b12
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97743dd6-23f2-4e76-97bc-24749b9f7b12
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
correlation: qa-1e75fd1a-9c53-4291-88cb-3c2b8e3e0fe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e75fd1a-9c53-4291-88cb-3c2b8e3e0fe3
Content-Type: application/json

--- request body ---
{"handle":"qa-af21e4708000","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e75fd1a-9c53-4291-88cb-3c2b8e3e0fe3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e75fd1a-9c53-4291-88cb-3c2b8e3e0fe3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d76dc34f-7d9b-4346-903b-89578b678c85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d76dc34f-7d9b-4346-903b-89578b678c85
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d76dc34f-7d9b-4346-903b-89578b678c85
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-853e8378-0382-40c9-9cf7-679dc9c1c39b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-853e8378-0382-40c9-9cf7-679dc9c1c39b
Content-Type: application/json

--- request body ---
{"handle":"qa-0207d3c39fa8","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-853e8378-0382-40c9-9cf7-679dc9c1c39b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-853e8378-0382-40c9-9cf7-679dc9c1c39b"}
```
