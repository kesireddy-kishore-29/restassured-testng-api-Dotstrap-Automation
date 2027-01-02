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
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-3eaed92f-5d32-4459-a270-36d91f9977d2` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-c19df35f-4750-402d-816c-d2f64ca44c76` |
| 3 | `POST /v1/accounts` | 201 | 28 | `qa-3d9dff83-2ea3-485c-a456-72f27d28ba26` |
| 4 | `POST /v1/auth/token` | 200 | 13 | `qa-a7451809-6732-415a-8b70-018fb2c4a41c` |
| 5 | `POST /v1/conversations` | 201 | 11 | `qa-24a8eaf2-37d7-4cf2-8bc9-c817f0ade41b` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-ff4936e8-f10d-4f6d-8072-d3a9131102dc` |
| 7 | `GET /v1/conversations/{id}` | 403 | 39 | `qa-75f97b05-ee6f-49d4-8a3b-99034c4f8a46` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 18 | `qa-2b3a14f6-49d6-4eee-987b-62d69d9c715b` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 8 | `qa-6bb29170-8296-410f-9f38-8531b5ea2cce` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0a8b6642-ea12-43ff-b948-e5a9f053f17a` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-ec73108e-69e5-47c7-890b-e2a47853e9b1` |
| 12 | `POST /v1/auth/token` | 200 | 14 | `qa-ec5b5a31-d421-4acd-975d-fb36cb89d51a` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e72da5ce-2b2e-4d41-8f04-880b49ea156c` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-81f95845-905c-4981-a878-67d86775e5d0` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-5f73f058-b5d7-45e7-8142-727fce2c4c65` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-42bdeeb9-21f3-472b-879d-f58319063290` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3eaed92f-5d32-4459-a270-36d91f9977d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eaed92f-5d32-4459-a270-36d91f9977d2
Content-Type: application/json

--- request body ---
{"handle":"qa-8e820719945d","displayName":"QA 8e820719945d","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3eaed92f-5d32-4459-a270-36d91f9977d2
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
Location: /v1/accounts/qa-8e820719945d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0abeab3-c406-4eae-baa7-21352a96567c","handle":"qa-8e820719945d","displayName":"QA 8e820719945d","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.057499611Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c19df35f-4750-402d-816c-d2f64ca44c76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c19df35f-4750-402d-816c-d2f64ca44c76
Content-Type: application/json

--- request body ---
{"handle":"qa-bf204881c97c","displayName":"QA bf204881c97c","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c19df35f-4750-402d-816c-d2f64ca44c76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-bf204881c97c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df8c10e3-7691-4ffe-8d8e-56e621cf09b0","handle":"qa-bf204881c97c","displayName":"QA bf204881c97c","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.110348356Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3d9dff83-2ea3-485c-a456-72f27d28ba26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9dff83-2ea3-485c-a456-72f27d28ba26
Content-Type: application/json

--- request body ---
{"handle":"qa-fee94d59c578","displayName":"QA fee94d59c578","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d9dff83-2ea3-485c-a456-72f27d28ba26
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
Location: /v1/accounts/qa-fee94d59c578
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46561942-b5a3-4871-841d-f60af1aa3edc","handle":"qa-fee94d59c578","displayName":"QA fee94d59c578","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.151182715Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a7451809-6732-415a-8b70-018fb2c4a41c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7451809-6732-415a-8b70-018fb2c4a41c
Content-Type: application/json

--- request body ---
{"handle":"qa-8e820719945d","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7451809-6732-415a-8b70-018fb2c4a41c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0abeab3-c406-4eae-baa7-21352a96567c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-24a8eaf2-37d7-4cf2-8bc9-c817f0ade41b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24a8eaf2-37d7-4cf2-8bc9-c817f0ade41b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf204881c97c","subject":"Private","message":"Just us"}

--- response: 201 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-24a8eaf2-37d7-4cf2-8bc9-c817f0ade41b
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
Location: /v1/conversations/cnv_6a9de537-853f-48e5-a994-b5123e3f350f
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_6a9de537-853f-48e5-a994-b5123e3f350f","subject":"Private","status":"open","region":"eu","participants":["qa-8e820719945d","qa-bf204881c97c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.195546862Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ff4936e8-f10d-4f6d-8072-d3a9131102dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff4936e8-f10d-4f6d-8072-d3a9131102dc
Content-Type: application/json

--- request body ---
{"handle":"qa-fee94d59c578","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff4936e8-f10d-4f6d-8072-d3a9131102dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46561942-b5a3-4871-841d-f60af1aa3edc"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_6a9de537-853f-48e5-a994-b5123e3f350f
correlation: qa-75f97b05-ee6f-49d4-8a3b-99034c4f8a46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75f97b05-ee6f-49d4-8a3b-99034c4f8a46
Content-Type: application/json

--- response: 403 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75f97b05-ee6f-49d4-8a3b-99034c4f8a46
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6a9de537-853f-48e5-a994-b5123e3f350f","correlationId":"qa-75f97b05-ee6f-49d4-8a3b-99034c4f8a46"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_6a9de537-853f-48e5-a994-b5123e3f350f/messages
correlation: qa-2b3a14f6-49d6-4eee-987b-62d69d9c715b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b3a14f6-49d6-4eee-987b-62d69d9c715b
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b3a14f6-49d6-4eee-987b-62d69d9c715b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6a9de537-853f-48e5-a994-b5123e3f350f/messages","correlationId":"qa-2b3a14f6-49d6-4eee-987b-62d69d9c715b"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_6a9de537-853f-48e5-a994-b5123e3f350f/messages
correlation: qa-6bb29170-8296-410f-9f38-8531b5ea2cce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bb29170-8296-410f-9f38-8531b5ea2cce
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6bb29170-8296-410f-9f38-8531b5ea2cce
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6a9de537-853f-48e5-a994-b5123e3f350f/messages","correlationId":"qa-6bb29170-8296-410f-9f38-8531b5ea2cce"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a8b6642-ea12-43ff-b948-e5a9f053f17a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a8b6642-ea12-43ff-b948-e5a9f053f17a
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a8b6642-ea12-43ff-b948-e5a9f053f17a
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
correlation: qa-ec73108e-69e5-47c7-890b-e2a47853e9b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec73108e-69e5-47c7-890b-e2a47853e9b1
Content-Type: application/json

--- request body ---
{"handle":"qa-fee94d59c578","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec73108e-69e5-47c7-890b-e2a47853e9b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ec73108e-69e5-47c7-890b-e2a47853e9b1"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-ec5b5a31-d421-4acd-975d-fb36cb89d51a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec5b5a31-d421-4acd-975d-fb36cb89d51a
Content-Type: application/json

--- request body ---
{"handle":"qa-bf204881c97c","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec5b5a31-d421-4acd-975d-fb36cb89d51a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df8c10e3-7691-4ffe-8d8e-56e621cf09b0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e72da5ce-2b2e-4d41-8f04-880b49ea156c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e72da5ce-2b2e-4d41-8f04-880b49ea156c
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e72da5ce-2b2e-4d41-8f04-880b49ea156c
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
correlation: qa-81f95845-905c-4981-a878-67d86775e5d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81f95845-905c-4981-a878-67d86775e5d0
Content-Type: application/json

--- request body ---
{"handle":"qa-bf204881c97c","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81f95845-905c-4981-a878-67d86775e5d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81f95845-905c-4981-a878-67d86775e5d0"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f73f058-b5d7-45e7-8142-727fce2c4c65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f73f058-b5d7-45e7-8142-727fce2c4c65
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f73f058-b5d7-45e7-8142-727fce2c4c65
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
correlation: qa-42bdeeb9-21f3-472b-879d-f58319063290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42bdeeb9-21f3-472b-879d-f58319063290
Content-Type: application/json

--- request body ---
{"handle":"qa-8e820719945d","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42bdeeb9-21f3-472b-879d-f58319063290
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42bdeeb9-21f3-472b-879d-f58319063290"}
```
