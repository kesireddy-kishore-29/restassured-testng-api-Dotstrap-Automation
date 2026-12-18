# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 546 | `qa-eba0db51-f496-404e-bf48-0b0c8f448b02` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-2a3b8146-a45f-4271-9a57-82d239783672` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-4b4f71bb-358d-4999-8a06-904bb22dffe0` |
| 4 | `POST /v1/conversations` | 201 | 76 | `qa-93d56556-f034-41a0-a704-f331c262f21b` |
| 5 | `GET /v1/conversations` | 200 | 16 | `qa-fa38dbc4-ebdc-48f1-b7c3-7f50f7c0ecfa` |
| 6 | `GET /v1/conversations/{id}` | 200 | 23 | `qa-b5f502de-ef2b-4c0c-a76d-ab547fe95c85` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 26 | `qa-9352c4a5-a9be-4b71-99b6-ecf3329d28f0` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 21 | `qa-bb4102fe-ca00-4935-9f2f-d25621e031aa` |
| 9 | `POST /v1/auth/token` | 200 | 29 | `qa-c08bafeb-2d9f-4d94-b4cb-cadb9e070211` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 17 | `qa-c946e89a-e83e-4c4b-9f0a-43c120a62dfd` |
| 11 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-33c09d1f-b832-4b0f-9733-e81b9fb3cf8a` |
| 12 | `POST /v1/auth/token` | 401 | 16 | `qa-871bdcc7-05bc-4cd1-a2d8-f4e29d69a0ef` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c43cea84-ec91-48ec-9916-c327d32ef9d8` |
| 14 | `POST /v1/auth/token` | 401 | 10 | `qa-d81e474e-45a8-4545-b482-1a535db364b7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-eba0db51-f496-404e-bf48-0b0c8f448b02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eba0db51-f496-404e-bf48-0b0c8f448b02
Content-Type: application/json

--- request body ---
{"handle":"qa-a967cdd86b6c","displayName":"QA a967cdd86b6c","password":"****","region":"eu"}

--- response: 201 in 546 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-eba0db51-f496-404e-bf48-0b0c8f448b02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-a967cdd86b6c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5fb7e441-cc63-43a9-89fc-db9d7412ea11","handle":"qa-a967cdd86b6c","displayName":"QA a967cdd86b6c","region":"eu","role":"user","createdAt":"2026-12-13T16:11:37.079358718Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2a3b8146-a45f-4271-9a57-82d239783672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a3b8146-a45f-4271-9a57-82d239783672
Content-Type: application/json

--- request body ---
{"handle":"qa-82c5d91078ee","displayName":"QA 82c5d91078ee","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a3b8146-a45f-4271-9a57-82d239783672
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
Location: /v1/accounts/qa-82c5d91078ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f8304b8-98ad-4bd0-99b0-3d6e1c0b446f","handle":"qa-82c5d91078ee","displayName":"QA 82c5d91078ee","region":"eu","role":"user","createdAt":"2026-12-13T16:11:37.622559793Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4b4f71bb-358d-4999-8a06-904bb22dffe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b4f71bb-358d-4999-8a06-904bb22dffe0
Content-Type: application/json

--- request body ---
{"handle":"qa-a967cdd86b6c","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b4f71bb-358d-4999-8a06-904bb22dffe0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5fb7e441-cc63-43a9-89fc-db9d7412ea11"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-93d56556-f034-41a0-a704-f331c262f21b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93d56556-f034-41a0-a704-f331c262f21b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-82c5d91078ee","subject":"Contract check","message":"Hello"}

--- response: 201 in 76 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-93d56556-f034-41a0-a704-f331c262f21b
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
Location: /v1/conversations/cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7","subject":"Contract check","status":"open","region":"eu","participants":["qa-a967cdd86b6c","qa-82c5d91078ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:37.768031540Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-fa38dbc4-ebdc-48f1-b7c3-7f50f7c0ecfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa38dbc4-ebdc-48f1-b7c3-7f50f7c0ecfa
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa38dbc4-ebdc-48f1-b7c3-7f50f7c0ecfa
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
Content-Length: 259

{"items":[{"id":"cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7","subject":"Contract check","status":"open","region":"eu","participants":["qa-a967cdd86b6c","qa-82c5d91078ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:37.768031540Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7
correlation: qa-b5f502de-ef2b-4c0c-a76d-ab547fe95c85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5f502de-ef2b-4c0c-a76d-ab547fe95c85
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5f502de-ef2b-4c0c-a76d-ab547fe95c85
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7","subject":"Contract check","status":"open","region":"eu","participants":["qa-a967cdd86b6c","qa-82c5d91078ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:37.768031540Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7/messages
correlation: qa-9352c4a5-a9be-4b71-99b6-ecf3329d28f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9352c4a5-a9be-4b71-99b6-ecf3329d28f0
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-9352c4a5-a9be-4b71-99b6-ecf3329d28f0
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
Content-Length: 197

{"id":"msg_b58a1108-4a4e-45a6-ba3e-16a592a9e170","conversationId":"cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7","sender":"qa-a967cdd86b6c","body":"Second","createdAt":"2026-12-13T16:11:37.938949382Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7/messages
correlation: qa-bb4102fe-ca00-4935-9f2f-d25621e031aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb4102fe-ca00-4935-9f2f-d25621e031aa
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb4102fe-ca00-4935-9f2f-d25621e031aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_7d3a22bd-8275-4b2f-b67d-a0ad81829730","conversationId":"cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7","sender":"qa-a967cdd86b6c","body":"Hello","createdAt":"2026-12-13T16:11:37.768317499Z"},{"id":"msg_b58a1108-4a4e-45a6-ba3e-16a592a9e170","conversationId":"cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7","sender":"qa-a967cdd86b6c","body":"Second","createdAt":"2026-12-13T16:11:37.938949382Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-c08bafeb-2d9f-4d94-b4cb-cadb9e070211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c08bafeb-2d9f-4d94-b4cb-cadb9e070211
Content-Type: application/json

--- request body ---
{"handle":"qa-82c5d91078ee","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c08bafeb-2d9f-4d94-b4cb-cadb9e070211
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f8304b8-98ad-4bd0-99b0-3d6e1c0b446f"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7/read
correlation: qa-c946e89a-e83e-4c4b-9f0a-43c120a62dfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c946e89a-e83e-4c4b-9f0a-43c120a62dfd
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c946e89a-e83e-4c4b-9f0a-43c120a62dfd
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
Content-Length: 77

{"conversationId":"cnv_5db570f3-1a8b-4664-b110-8aa14f6f55e7","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33c09d1f-b832-4b0f-9733-e81b9fb3cf8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33c09d1f-b832-4b0f-9733-e81b9fb3cf8a
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33c09d1f-b832-4b0f-9733-e81b9fb3cf8a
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-871bdcc7-05bc-4cd1-a2d8-f4e29d69a0ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-871bdcc7-05bc-4cd1-a2d8-f4e29d69a0ef
Content-Type: application/json

--- request body ---
{"handle":"qa-82c5d91078ee","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-871bdcc7-05bc-4cd1-a2d8-f4e29d69a0ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-871bdcc7-05bc-4cd1-a2d8-f4e29d69a0ef"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c43cea84-ec91-48ec-9916-c327d32ef9d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c43cea84-ec91-48ec-9916-c327d32ef9d8
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c43cea84-ec91-48ec-9916-c327d32ef9d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-d81e474e-45a8-4545-b482-1a535db364b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d81e474e-45a8-4545-b482-1a535db364b7
Content-Type: application/json

--- request body ---
{"handle":"qa-a967cdd86b6c","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d81e474e-45a8-4545-b482-1a535db364b7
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d81e474e-45a8-4545-b482-1a535db364b7"}
```
