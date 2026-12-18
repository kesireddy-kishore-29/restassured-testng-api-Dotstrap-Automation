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
| 1 | `POST /v1/accounts` | 201 | 370 | `qa-f23eb895-0cb0-42df-90fa-d723542d8209` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-10c56231-a608-406d-a79f-3615a290da46` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-fe757397-d9a8-4d79-8583-b70a58f6cda0` |
| 4 | `POST /v1/auth/token` | 200 | 43 | `qa-d5900cef-a887-49d9-9161-1c3cfcf25f83` |
| 5 | `POST /v1/conversations` | 201 | 36 | `qa-0c096a64-9bd1-4ff9-92e6-38ffcba25847` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-5c84610d-c109-4a2c-a4ac-234f88c7b7d6` |
| 7 | `GET /v1/conversations/{id}` | 403 | 21 | `qa-0c3cf5fc-7549-4f8c-bf63-71ad23cc58cc` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 13 | `qa-ec030193-1b8f-474c-9e48-f7b2cd576be9` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 15 | `qa-11716a12-ba64-4e56-b7c9-bfc959f9b716` |
| 10 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-90590642-0bc5-478d-8203-63874ab0e91d` |
| 11 | `POST /v1/auth/token` | 401 | 15 | `qa-90d3caab-8651-46f0-ad76-c852aa9bb0f0` |
| 12 | `POST /v1/auth/token` | 200 | 31 | `qa-b68e79ec-5154-4796-b05d-95edd7805648` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-58687666-9430-4858-9194-b1b64a631768` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-857a7964-a719-4331-b497-a2e858c2b122` |
| 15 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-41b3b7f4-5777-4594-87e4-72f278e664df` |
| 16 | `POST /v1/auth/token` | 401 | 14 | `qa-5691f53d-dfaa-4629-b46b-4b0d4343567e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f23eb895-0cb0-42df-90fa-d723542d8209

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f23eb895-0cb0-42df-90fa-d723542d8209
Content-Type: application/json

--- request body ---
{"handle":"qa-a774c444e0d4","displayName":"QA a774c444e0d4","password":"****","region":"eu"}

--- response: 201 in 370 ms ---
Date: Wed, 16 Dec 2026 13:34:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-f23eb895-0cb0-42df-90fa-d723542d8209
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-a774c444e0d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57b3ba12-5c16-4098-ac92-5a85bdffb170","handle":"qa-a774c444e0d4","displayName":"QA a774c444e0d4","region":"eu","role":"user","createdAt":"2026-12-16T13:34:36.658876250Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-10c56231-a608-406d-a79f-3615a290da46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10c56231-a608-406d-a79f-3615a290da46
Content-Type: application/json

--- request body ---
{"handle":"qa-768146072450","displayName":"QA 768146072450","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Wed, 16 Dec 2026 13:34:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-10c56231-a608-406d-a79f-3615a290da46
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
Location: /v1/accounts/qa-768146072450
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a129dc3-a1c6-4b10-b379-665318ad47d8","handle":"qa-768146072450","displayName":"QA 768146072450","region":"eu","role":"user","createdAt":"2026-12-16T13:34:36.953171952Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-fe757397-d9a8-4d79-8583-b70a58f6cda0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe757397-d9a8-4d79-8583-b70a58f6cda0
Content-Type: application/json

--- request body ---
{"handle":"qa-225a9c319ee8","displayName":"QA 225a9c319ee8","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe757397-d9a8-4d79-8583-b70a58f6cda0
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
Location: /v1/accounts/qa-225a9c319ee8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57fd32da-9564-429f-ba20-5fc5f2e3a87e","handle":"qa-225a9c319ee8","displayName":"QA 225a9c319ee8","region":"eu","role":"user","createdAt":"2026-12-16T13:34:37.018363425Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d5900cef-a887-49d9-9161-1c3cfcf25f83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5900cef-a887-49d9-9161-1c3cfcf25f83
Content-Type: application/json

--- request body ---
{"handle":"qa-a774c444e0d4","password":"****"}

--- response: 200 in 43 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5900cef-a887-49d9-9161-1c3cfcf25f83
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57b3ba12-5c16-4098-ac92-5a85bdffb170"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-0c096a64-9bd1-4ff9-92e6-38ffcba25847

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c096a64-9bd1-4ff9-92e6-38ffcba25847
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-768146072450","subject":"Private","message":"Just us"}

--- response: 201 in 36 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c096a64-9bd1-4ff9-92e6-38ffcba25847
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
Location: /v1/conversations/cnv_31dec71a-e41a-47a8-af97-8a2ccf1fc563
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_31dec71a-e41a-47a8-af97-8a2ccf1fc563","subject":"Private","status":"open","region":"eu","participants":["qa-a774c444e0d4","qa-768146072450"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:37.167153754Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5c84610d-c109-4a2c-a4ac-234f88c7b7d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c84610d-c109-4a2c-a4ac-234f88c7b7d6
Content-Type: application/json

--- request body ---
{"handle":"qa-225a9c319ee8","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c84610d-c109-4a2c-a4ac-234f88c7b7d6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57fd32da-9564-429f-ba20-5fc5f2e3a87e"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_31dec71a-e41a-47a8-af97-8a2ccf1fc563
correlation: qa-0c3cf5fc-7549-4f8c-bf63-71ad23cc58cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c3cf5fc-7549-4f8c-bf63-71ad23cc58cc
Content-Type: application/json

--- response: 403 in 21 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c3cf5fc-7549-4f8c-bf63-71ad23cc58cc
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_31dec71a-e41a-47a8-af97-8a2ccf1fc563","correlationId":"qa-0c3cf5fc-7549-4f8c-bf63-71ad23cc58cc"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_31dec71a-e41a-47a8-af97-8a2ccf1fc563/messages
correlation: qa-ec030193-1b8f-474c-9e48-f7b2cd576be9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec030193-1b8f-474c-9e48-f7b2cd576be9
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec030193-1b8f-474c-9e48-f7b2cd576be9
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_31dec71a-e41a-47a8-af97-8a2ccf1fc563/messages","correlationId":"qa-ec030193-1b8f-474c-9e48-f7b2cd576be9"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_31dec71a-e41a-47a8-af97-8a2ccf1fc563/messages
correlation: qa-11716a12-ba64-4e56-b7c9-bfc959f9b716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11716a12-ba64-4e56-b7c9-bfc959f9b716
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 15 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11716a12-ba64-4e56-b7c9-bfc959f9b716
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_31dec71a-e41a-47a8-af97-8a2ccf1fc563/messages","correlationId":"qa-11716a12-ba64-4e56-b7c9-bfc959f9b716"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90590642-0bc5-478d-8203-63874ab0e91d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90590642-0bc5-478d-8203-63874ab0e91d
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90590642-0bc5-478d-8203-63874ab0e91d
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
correlation: qa-90d3caab-8651-46f0-ad76-c852aa9bb0f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90d3caab-8651-46f0-ad76-c852aa9bb0f0
Content-Type: application/json

--- request body ---
{"handle":"qa-225a9c319ee8","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90d3caab-8651-46f0-ad76-c852aa9bb0f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-90d3caab-8651-46f0-ad76-c852aa9bb0f0"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-b68e79ec-5154-4796-b05d-95edd7805648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b68e79ec-5154-4796-b05d-95edd7805648
Content-Type: application/json

--- request body ---
{"handle":"qa-768146072450","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-b68e79ec-5154-4796-b05d-95edd7805648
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a129dc3-a1c6-4b10-b379-665318ad47d8"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-58687666-9430-4858-9194-b1b64a631768

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58687666-9430-4858-9194-b1b64a631768
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-58687666-9430-4858-9194-b1b64a631768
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
correlation: qa-857a7964-a719-4331-b497-a2e858c2b122

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-857a7964-a719-4331-b497-a2e858c2b122
Content-Type: application/json

--- request body ---
{"handle":"qa-768146072450","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-857a7964-a719-4331-b497-a2e858c2b122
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-857a7964-a719-4331-b497-a2e858c2b122"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-41b3b7f4-5777-4594-87e4-72f278e664df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41b3b7f4-5777-4594-87e4-72f278e664df
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-41b3b7f4-5777-4594-87e4-72f278e664df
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
correlation: qa-5691f53d-dfaa-4629-b46b-4b0d4343567e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5691f53d-dfaa-4629-b46b-4b0d4343567e
Content-Type: application/json

--- request body ---
{"handle":"qa-a774c444e0d4","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5691f53d-dfaa-4629-b46b-4b0d4343567e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5691f53d-dfaa-4629-b46b-4b0d4343567e"}
```
