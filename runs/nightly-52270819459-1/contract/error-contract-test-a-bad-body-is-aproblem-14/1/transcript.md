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
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-aa22e48e-6aeb-4988-a31c-99f9bacce106` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-87e9efa0-bff7-4ab6-89d4-dba625a987f7` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-171e0636-088e-41ad-aa9b-356ffcccf671` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-ae6c49de-1ec9-424d-83d0-5d21ee06b1f4` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 32 | `qa-99412ce2-cd39-4d50-962d-00afddfd3b24` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-9c33ccee-18fd-4ecf-99da-d410798367ae` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-5db2bfbf-3f87-4371-a5bf-f8f87361dc38` |
| 8 | `POST /v1/auth/token` | 401 | 55 | `qa-2ba6f776-e5e7-4468-ace8-9d35467e44d9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-9da0fbd0-1f3e-4e58-afc3-7b44a665eb3f` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-26ff81a2-f204-416d-9f49-b680dcebb076` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aa22e48e-6aeb-4988-a31c-99f9bacce106

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa22e48e-6aeb-4988-a31c-99f9bacce106
Content-Type: application/json

--- request body ---
{"handle":"qa-4e5e524487d3","displayName":"QA 4e5e524487d3","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa22e48e-6aeb-4988-a31c-99f9bacce106
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 8
Location: /v1/accounts/qa-4e5e524487d3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b2b778e5-0992-4426-adde-6516090c3f91","handle":"qa-4e5e524487d3","displayName":"QA 4e5e524487d3","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.873934098Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-87e9efa0-bff7-4ab6-89d4-dba625a987f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87e9efa0-bff7-4ab6-89d4-dba625a987f7
Content-Type: application/json

--- request body ---
{"handle":"qa-545160d84e3b","displayName":"QA 545160d84e3b","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-87e9efa0-bff7-4ab6-89d4-dba625a987f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Location: /v1/accounts/qa-545160d84e3b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_92d96a12-9f95-4360-a46f-11b9b1d1fd6c","handle":"qa-545160d84e3b","displayName":"QA 545160d84e3b","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.928249443Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-171e0636-088e-41ad-aa9b-356ffcccf671

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-171e0636-088e-41ad-aa9b-356ffcccf671
Content-Type: application/json

--- request body ---
{"handle":"qa-4e5e524487d3","password":"****"}

--- response: 200 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-171e0636-088e-41ad-aa9b-356ffcccf671
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b2b778e5-0992-4426-adde-6516090c3f91"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ae6c49de-1ec9-424d-83d0-5d21ee06b1f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae6c49de-1ec9-424d-83d0-5d21ee06b1f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-545160d84e3b","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae6c49de-1ec9-424d-83d0-5d21ee06b1f4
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
Location: /v1/conversations/cnv_8ec9c6c1-6647-43a5-b7bf-302e54ccd255
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8ec9c6c1-6647-43a5-b7bf-302e54ccd255","subject":"Error contract","status":"open","region":"eu","participants":["qa-4e5e524487d3","qa-545160d84e3b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.007276859Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_8ec9c6c1-6647-43a5-b7bf-302e54ccd255/messages
correlation: qa-99412ce2-cd39-4d50-962d-00afddfd3b24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99412ce2-cd39-4d50-962d-00afddfd3b24
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99412ce2-cd39-4d50-962d-00afddfd3b24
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_8ec9c6c1-6647-43a5-b7bf-302e54ccd255/messages","correlationId":"qa-99412ce2-cd39-4d50-962d-00afddfd3b24","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9c33ccee-18fd-4ecf-99da-d410798367ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c33ccee-18fd-4ecf-99da-d410798367ae
Content-Type: application/json

--- request body ---
{"handle":"qa-545160d84e3b","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c33ccee-18fd-4ecf-99da-d410798367ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_92d96a12-9f95-4360-a46f-11b9b1d1fd6c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5db2bfbf-3f87-4371-a5bf-f8f87361dc38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5db2bfbf-3f87-4371-a5bf-f8f87361dc38
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5db2bfbf-3f87-4371-a5bf-f8f87361dc38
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
correlation: qa-2ba6f776-e5e7-4468-ace8-9d35467e44d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ba6f776-e5e7-4468-ace8-9d35467e44d9
Content-Type: application/json

--- request body ---
{"handle":"qa-545160d84e3b","password":"****"}

--- response: 401 in 55 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ba6f776-e5e7-4468-ace8-9d35467e44d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2ba6f776-e5e7-4468-ace8-9d35467e44d9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9da0fbd0-1f3e-4e58-afc3-7b44a665eb3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9da0fbd0-1f3e-4e58-afc3-7b44a665eb3f
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9da0fbd0-1f3e-4e58-afc3-7b44a665eb3f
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
correlation: qa-26ff81a2-f204-416d-9f49-b680dcebb076

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26ff81a2-f204-416d-9f49-b680dcebb076
Content-Type: application/json

--- request body ---
{"handle":"qa-4e5e524487d3","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26ff81a2-f204-416d-9f49-b680dcebb076
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-26ff81a2-f204-416d-9f49-b680dcebb076"}
```
