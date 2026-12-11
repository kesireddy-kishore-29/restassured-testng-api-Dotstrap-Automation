# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 349 | `qa-c701ddf3-6280-429e-82e0-cf68239897e5` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-4a30b2ff-becf-458b-b0dd-8accc7e601ab` |
| 3 | `POST /v1/accounts` | 201 | 25 | `qa-e4826a2f-2f82-4781-88eb-6cc6bee5d1f5` |
| 4 | `POST /v1/auth/token` | 200 | 29 | `qa-6a43b461-cbca-48a6-a346-9c4de34302cd` |
| 5 | `POST /v1/conversations` | 201 | 29 | `qa-4f925d88-b3e9-47c1-b3f8-6539be530468` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-66d0217c-bf7b-4e95-ac6c-f9f2bcca6e78` |
| 7 | `GET /v1/conversations/{id}` | 403 | 25 | `qa-7da5d27a-aa16-4d66-ac99-e3f0a9ded074` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 23 | `qa-1e97f5b4-d2a3-498c-84bf-79a40abf23c2` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 25 | `qa-cb8731c0-c7f7-4cbe-9238-cdfbd7668886` |
| 10 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-0cc082b6-818e-4cb8-b3d3-bf4a7be9d917` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-46ad6800-682a-458e-9eea-26f81a2fbcd4` |
| 12 | `POST /v1/auth/token` | 200 | 23 | `qa-27791d56-f6ab-4bbf-a58c-4c025ffaeebd` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-51ef879b-9624-4b08-917a-434e97a0dbfc` |
| 14 | `POST /v1/auth/token` | 401 | 14 | `qa-3982eed8-4f01-43ba-86ef-e6ae7a15949e` |
| 15 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-101d6f0c-d01a-4afc-8114-49637ccba78a` |
| 16 | `POST /v1/auth/token` | 401 | 10 | `qa-2619b9b2-7478-4449-bec7-1c34315322a8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c701ddf3-6280-429e-82e0-cf68239897e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c701ddf3-6280-429e-82e0-cf68239897e5
Content-Type: application/json

--- request body ---
{"handle":"qa-b905d4e62c7e","displayName":"QA b905d4e62c7e","password":"****","region":"eu"}

--- response: 201 in 349 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-c701ddf3-6280-429e-82e0-cf68239897e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-b905d4e62c7e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8600095d-f6c3-408f-9d2f-2bc82150fac7","handle":"qa-b905d4e62c7e","displayName":"QA b905d4e62c7e","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.850574697Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4a30b2ff-becf-458b-b0dd-8accc7e601ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a30b2ff-becf-458b-b0dd-8accc7e601ab
Content-Type: application/json

--- request body ---
{"handle":"qa-192d7a820223","displayName":"QA 192d7a820223","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a30b2ff-becf-458b-b0dd-8accc7e601ab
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
Location: /v1/accounts/qa-192d7a820223
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e12a86f3-9ac2-413e-9fc4-3476893453f0","handle":"qa-192d7a820223","displayName":"QA 192d7a820223","region":"eu","role":"user","createdAt":"2026-12-01T19:31:37.171322182Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-e4826a2f-2f82-4781-88eb-6cc6bee5d1f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4826a2f-2f82-4781-88eb-6cc6bee5d1f5
Content-Type: application/json

--- request body ---
{"handle":"qa-115920f0f4d3","displayName":"QA 115920f0f4d3","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4826a2f-2f82-4781-88eb-6cc6bee5d1f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-115920f0f4d3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da8472c1-f498-4cfa-9306-e5fbeaddc65f","handle":"qa-115920f0f4d3","displayName":"QA 115920f0f4d3","region":"eu","role":"user","createdAt":"2026-12-01T19:31:37.213187494Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-6a43b461-cbca-48a6-a346-9c4de34302cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a43b461-cbca-48a6-a346-9c4de34302cd
Content-Type: application/json

--- request body ---
{"handle":"qa-b905d4e62c7e","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a43b461-cbca-48a6-a346-9c4de34302cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8600095d-f6c3-408f-9d2f-2bc82150fac7"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4f925d88-b3e9-47c1-b3f8-6539be530468

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f925d88-b3e9-47c1-b3f8-6539be530468
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-192d7a820223","subject":"Private","message":"Just us"}

--- response: 201 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f925d88-b3e9-47c1-b3f8-6539be530468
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
Location: /v1/conversations/cnv_c49d3b7f-78b9-4e34-837e-d5ef8fddb1d1
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_c49d3b7f-78b9-4e34-837e-d5ef8fddb1d1","subject":"Private","status":"open","region":"eu","participants":["qa-b905d4e62c7e","qa-192d7a820223"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:37.316927638Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-66d0217c-bf7b-4e95-ac6c-f9f2bcca6e78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66d0217c-bf7b-4e95-ac6c-f9f2bcca6e78
Content-Type: application/json

--- request body ---
{"handle":"qa-115920f0f4d3","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-66d0217c-bf7b-4e95-ac6c-f9f2bcca6e78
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da8472c1-f498-4cfa-9306-e5fbeaddc65f"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_c49d3b7f-78b9-4e34-837e-d5ef8fddb1d1
correlation: qa-7da5d27a-aa16-4d66-ac99-e3f0a9ded074

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7da5d27a-aa16-4d66-ac99-e3f0a9ded074
Content-Type: application/json

--- response: 403 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7da5d27a-aa16-4d66-ac99-e3f0a9ded074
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c49d3b7f-78b9-4e34-837e-d5ef8fddb1d1","correlationId":"qa-7da5d27a-aa16-4d66-ac99-e3f0a9ded074"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_c49d3b7f-78b9-4e34-837e-d5ef8fddb1d1/messages
correlation: qa-1e97f5b4-d2a3-498c-84bf-79a40abf23c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e97f5b4-d2a3-498c-84bf-79a40abf23c2
Content-Type: application/json

--- response: 403 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e97f5b4-d2a3-498c-84bf-79a40abf23c2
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c49d3b7f-78b9-4e34-837e-d5ef8fddb1d1/messages","correlationId":"qa-1e97f5b4-d2a3-498c-84bf-79a40abf23c2"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_c49d3b7f-78b9-4e34-837e-d5ef8fddb1d1/messages
correlation: qa-cb8731c0-c7f7-4cbe-9238-cdfbd7668886

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb8731c0-c7f7-4cbe-9238-cdfbd7668886
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb8731c0-c7f7-4cbe-9238-cdfbd7668886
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c49d3b7f-78b9-4e34-837e-d5ef8fddb1d1/messages","correlationId":"qa-cb8731c0-c7f7-4cbe-9238-cdfbd7668886"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0cc082b6-818e-4cb8-b3d3-bf4a7be9d917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cc082b6-818e-4cb8-b3d3-bf4a7be9d917
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0cc082b6-818e-4cb8-b3d3-bf4a7be9d917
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-46ad6800-682a-458e-9eea-26f81a2fbcd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46ad6800-682a-458e-9eea-26f81a2fbcd4
Content-Type: application/json

--- request body ---
{"handle":"qa-115920f0f4d3","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-46ad6800-682a-458e-9eea-26f81a2fbcd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-46ad6800-682a-458e-9eea-26f81a2fbcd4"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-27791d56-f6ab-4bbf-a58c-4c025ffaeebd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27791d56-f6ab-4bbf-a58c-4c025ffaeebd
Content-Type: application/json

--- request body ---
{"handle":"qa-192d7a820223","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-27791d56-f6ab-4bbf-a58c-4c025ffaeebd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e12a86f3-9ac2-413e-9fc4-3476893453f0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-51ef879b-9624-4b08-917a-434e97a0dbfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51ef879b-9624-4b08-917a-434e97a0dbfc
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-51ef879b-9624-4b08-917a-434e97a0dbfc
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-3982eed8-4f01-43ba-86ef-e6ae7a15949e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3982eed8-4f01-43ba-86ef-e6ae7a15949e
Content-Type: application/json

--- request body ---
{"handle":"qa-192d7a820223","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3982eed8-4f01-43ba-86ef-e6ae7a15949e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3982eed8-4f01-43ba-86ef-e6ae7a15949e"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-101d6f0c-d01a-4afc-8114-49637ccba78a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-101d6f0c-d01a-4afc-8114-49637ccba78a
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-101d6f0c-d01a-4afc-8114-49637ccba78a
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-2619b9b2-7478-4449-bec7-1c34315322a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2619b9b2-7478-4449-bec7-1c34315322a8
Content-Type: application/json

--- request body ---
{"handle":"qa-b905d4e62c7e","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2619b9b2-7478-4449-bec7-1c34315322a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2619b9b2-7478-4449-bec7-1c34315322a8"}
```
