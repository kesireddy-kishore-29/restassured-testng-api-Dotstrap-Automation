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
| 1 | `POST /v1/accounts` | 201 | 308 | `qa-65af253b-9ee8-4a4a-8b70-7e3732392791` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-df495ce9-adff-4288-9f20-3e5e713170e6` |
| 3 | `POST /v1/accounts` | 201 | 17 | `qa-39f27e05-b97b-4c8a-9952-42ce1f54ae21` |
| 4 | `POST /v1/auth/token` | 200 | 24 | `qa-0caae3a7-4db2-43d2-8e42-0cfd11d6550d` |
| 5 | `POST /v1/conversations` | 201 | 36 | `qa-0d44f473-5ee9-4c73-9410-d3ce6e1648a7` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-98fd113f-9171-4b0a-bc02-fd733a48ccdd` |
| 7 | `GET /v1/conversations/{id}` | 403 | 17 | `qa-ddcb0d65-ecfd-46c8-952a-7ae1aa4cc90b` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-71ce3e1b-bdbc-4479-bbf2-51389bf858c8` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 17 | `qa-c8a0a622-66e3-4b3d-8029-2ec2d9f2a472` |
| 10 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-ec0b3cd9-a733-4b9f-b4f4-a575b8704dca` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-36598b91-5906-4a8b-b925-c92e3189e08c` |
| 12 | `POST /v1/auth/token` | 200 | 21 | `qa-225a61da-93fa-4c5f-a813-fc081e0b5931` |
| 13 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-f3f48a9c-3c60-4ba2-8cff-147d806821b2` |
| 14 | `POST /v1/auth/token` | 401 | 19 | `qa-d752e37d-08c2-49d4-a703-acba4556b76a` |
| 15 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-276c0ca5-1ea1-454f-879f-9c9617f247a7` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-5baca466-6f80-40ab-8244-b0d332047d41` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-65af253b-9ee8-4a4a-8b70-7e3732392791

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65af253b-9ee8-4a4a-8b70-7e3732392791
Content-Type: application/json

--- request body ---
{"handle":"qa-f801c9e95a99","displayName":"QA f801c9e95a99","password":"****","region":"eu"}

--- response: 201 in 308 ms ---
Date: Mon, 14 Dec 2026 17:40:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-65af253b-9ee8-4a4a-8b70-7e3732392791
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
Location: /v1/accounts/qa-f801c9e95a99
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22b25a1f-67ba-457f-b505-3840f8fcb066","handle":"qa-f801c9e95a99","displayName":"QA f801c9e95a99","region":"eu","role":"user","createdAt":"2026-12-14T17:40:19.695111036Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-df495ce9-adff-4288-9f20-3e5e713170e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df495ce9-adff-4288-9f20-3e5e713170e6
Content-Type: application/json

--- request body ---
{"handle":"qa-85cf7327917b","displayName":"QA 85cf7327917b","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-df495ce9-adff-4288-9f20-3e5e713170e6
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
Location: /v1/accounts/qa-85cf7327917b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd29b84d-14d5-4421-82e0-9116aef3d7ef","handle":"qa-85cf7327917b","displayName":"QA 85cf7327917b","region":"eu","role":"user","createdAt":"2026-12-14T17:40:19.958934338Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-39f27e05-b97b-4c8a-9952-42ce1f54ae21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39f27e05-b97b-4c8a-9952-42ce1f54ae21
Content-Type: application/json

--- request body ---
{"handle":"qa-0d86e164332c","displayName":"QA 0d86e164332c","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-39f27e05-b97b-4c8a-9952-42ce1f54ae21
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
Location: /v1/accounts/qa-0d86e164332c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_385fe490-7b7f-4302-9da1-9c8d3a63dbe1","handle":"qa-0d86e164332c","displayName":"QA 0d86e164332c","region":"eu","role":"user","createdAt":"2026-12-14T17:40:19.992259044Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-0caae3a7-4db2-43d2-8e42-0cfd11d6550d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0caae3a7-4db2-43d2-8e42-0cfd11d6550d
Content-Type: application/json

--- request body ---
{"handle":"qa-f801c9e95a99","password":"****"}

--- response: 200 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0caae3a7-4db2-43d2-8e42-0cfd11d6550d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22b25a1f-67ba-457f-b505-3840f8fcb066"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-0d44f473-5ee9-4c73-9410-d3ce6e1648a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d44f473-5ee9-4c73-9410-d3ce6e1648a7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-85cf7327917b","subject":"Private","message":"Just us"}

--- response: 201 in 36 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d44f473-5ee9-4c73-9410-d3ce6e1648a7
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
Location: /v1/conversations/cnv_fd1e088f-0a86-4643-bcca-e85e9af42685
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_fd1e088f-0a86-4643-bcca-e85e9af42685","subject":"Private","status":"open","region":"eu","participants":["qa-f801c9e95a99","qa-85cf7327917b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:20.102563258Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-98fd113f-9171-4b0a-bc02-fd733a48ccdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98fd113f-9171-4b0a-bc02-fd733a48ccdd
Content-Type: application/json

--- request body ---
{"handle":"qa-0d86e164332c","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-98fd113f-9171-4b0a-bc02-fd733a48ccdd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_385fe490-7b7f-4302-9da1-9c8d3a63dbe1"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_fd1e088f-0a86-4643-bcca-e85e9af42685
correlation: qa-ddcb0d65-ecfd-46c8-952a-7ae1aa4cc90b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddcb0d65-ecfd-46c8-952a-7ae1aa4cc90b
Content-Type: application/json

--- response: 403 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ddcb0d65-ecfd-46c8-952a-7ae1aa4cc90b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fd1e088f-0a86-4643-bcca-e85e9af42685","correlationId":"qa-ddcb0d65-ecfd-46c8-952a-7ae1aa4cc90b"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_fd1e088f-0a86-4643-bcca-e85e9af42685/messages
correlation: qa-71ce3e1b-bdbc-4479-bbf2-51389bf858c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71ce3e1b-bdbc-4479-bbf2-51389bf858c8
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71ce3e1b-bdbc-4479-bbf2-51389bf858c8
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fd1e088f-0a86-4643-bcca-e85e9af42685/messages","correlationId":"qa-71ce3e1b-bdbc-4479-bbf2-51389bf858c8"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_fd1e088f-0a86-4643-bcca-e85e9af42685/messages
correlation: qa-c8a0a622-66e3-4b3d-8029-2ec2d9f2a472

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8a0a622-66e3-4b3d-8029-2ec2d9f2a472
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8a0a622-66e3-4b3d-8029-2ec2d9f2a472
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fd1e088f-0a86-4643-bcca-e85e9af42685/messages","correlationId":"qa-c8a0a622-66e3-4b3d-8029-2ec2d9f2a472"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec0b3cd9-a733-4b9f-b4f4-a575b8704dca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec0b3cd9-a733-4b9f-b4f4-a575b8704dca
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec0b3cd9-a733-4b9f-b4f4-a575b8704dca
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
correlation: qa-36598b91-5906-4a8b-b925-c92e3189e08c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36598b91-5906-4a8b-b925-c92e3189e08c
Content-Type: application/json

--- request body ---
{"handle":"qa-0d86e164332c","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36598b91-5906-4a8b-b925-c92e3189e08c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36598b91-5906-4a8b-b925-c92e3189e08c"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-225a61da-93fa-4c5f-a813-fc081e0b5931

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-225a61da-93fa-4c5f-a813-fc081e0b5931
Content-Type: application/json

--- request body ---
{"handle":"qa-85cf7327917b","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-225a61da-93fa-4c5f-a813-fc081e0b5931
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd29b84d-14d5-4421-82e0-9116aef3d7ef"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3f48a9c-3c60-4ba2-8cff-147d806821b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3f48a9c-3c60-4ba2-8cff-147d806821b2
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3f48a9c-3c60-4ba2-8cff-147d806821b2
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
correlation: qa-d752e37d-08c2-49d4-a703-acba4556b76a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d752e37d-08c2-49d4-a703-acba4556b76a
Content-Type: application/json

--- request body ---
{"handle":"qa-85cf7327917b","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d752e37d-08c2-49d4-a703-acba4556b76a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d752e37d-08c2-49d4-a703-acba4556b76a"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-276c0ca5-1ea1-454f-879f-9c9617f247a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-276c0ca5-1ea1-454f-879f-9c9617f247a7
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-276c0ca5-1ea1-454f-879f-9c9617f247a7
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
correlation: qa-5baca466-6f80-40ab-8244-b0d332047d41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5baca466-6f80-40ab-8244-b0d332047d41
Content-Type: application/json

--- request body ---
{"handle":"qa-f801c9e95a99","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5baca466-6f80-40ab-8244-b0d332047d41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5baca466-6f80-40ab-8244-b0d332047d41"}
```
