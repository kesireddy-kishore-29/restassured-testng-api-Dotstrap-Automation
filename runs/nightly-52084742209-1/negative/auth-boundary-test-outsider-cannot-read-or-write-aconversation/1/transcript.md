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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-25f985da-a177-4ddc-b1c2-56c9aa8280b3` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-2ff3bddf-2e35-4cb9-a5a8-b8d6ee654671` |
| 3 | `POST /v1/accounts` | 201 | 27 | `qa-3e51a4bb-2603-454c-8573-d0f2ac8cede5` |
| 4 | `POST /v1/auth/token` | 200 | 34 | `qa-932421ef-3ecd-46ca-a950-f9e67b2ac0b3` |
| 5 | `POST /v1/conversations` | 201 | 26 | `qa-30df07f9-c704-4779-a4bb-8e2d8fa8ca37` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-9df485c7-46ab-4515-bd35-e36d7f505888` |
| 7 | `GET /v1/conversations/{id}` | 403 | 8 | `qa-1b82b86c-0e65-4a03-8912-4ceec55367db` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 7 | `qa-d725241e-ee69-43e3-9778-1e68bd6562dd` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 12 | `qa-ce0ea0c1-0de3-4f43-beb8-5432127fa33f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a52e9d3a-cb3e-4303-be39-5d00752ce7ee` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-de8460ef-be8e-4305-8c24-11ef231261f5` |
| 12 | `POST /v1/auth/token` | 200 | 8 | `qa-214b0818-c5ec-49eb-a0ad-51621621e9a9` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-800659c1-259d-4489-a71f-a42ef8f4527b` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-b7be2f2c-f9d7-4160-a288-8f633bb72d26` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1ea85848-b92e-4964-8146-85ddbf0d6386` |
| 16 | `POST /v1/auth/token` | 401 | 8 | `qa-415f94f6-c07d-4b08-9d90-744ccc30ddc2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-25f985da-a177-4ddc-b1c2-56c9aa8280b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25f985da-a177-4ddc-b1c2-56c9aa8280b3
Content-Type: application/json

--- request body ---
{"handle":"qa-7debe6d7d83b","displayName":"QA 7debe6d7d83b","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-25f985da-a177-4ddc-b1c2-56c9aa8280b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Location: /v1/accounts/qa-7debe6d7d83b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c8b97eb7-1732-46a7-a47d-27b317b67aa8","handle":"qa-7debe6d7d83b","displayName":"QA 7debe6d7d83b","region":"eu","role":"user","createdAt":"2026-12-27T08:59:10.939487833Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ff3bddf-2e35-4cb9-a5a8-b8d6ee654671

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ff3bddf-2e35-4cb9-a5a8-b8d6ee654671
Content-Type: application/json

--- request body ---
{"handle":"qa-b6f09e519d31","displayName":"QA b6f09e519d31","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ff3bddf-2e35-4cb9-a5a8-b8d6ee654671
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
Location: /v1/accounts/qa-b6f09e519d31
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e857f3e-4da5-4ea2-b145-d52fbf19a26e","handle":"qa-b6f09e519d31","displayName":"QA b6f09e519d31","region":"eu","role":"user","createdAt":"2026-12-27T08:59:10.971320521Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3e51a4bb-2603-454c-8573-d0f2ac8cede5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e51a4bb-2603-454c-8573-d0f2ac8cede5
Content-Type: application/json

--- request body ---
{"handle":"qa-0215000c5deb","displayName":"QA 0215000c5deb","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e51a4bb-2603-454c-8573-d0f2ac8cede5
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
Location: /v1/accounts/qa-0215000c5deb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_abcc36ba-5759-482b-9ec4-b7a7a07ce191","handle":"qa-0215000c5deb","displayName":"QA 0215000c5deb","region":"eu","role":"user","createdAt":"2026-12-27T08:59:11.022457388Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-932421ef-3ecd-46ca-a950-f9e67b2ac0b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-932421ef-3ecd-46ca-a950-f9e67b2ac0b3
Content-Type: application/json

--- request body ---
{"handle":"qa-7debe6d7d83b","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-932421ef-3ecd-46ca-a950-f9e67b2ac0b3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c8b97eb7-1732-46a7-a47d-27b317b67aa8"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-30df07f9-c704-4779-a4bb-8e2d8fa8ca37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30df07f9-c704-4779-a4bb-8e2d8fa8ca37
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b6f09e519d31","subject":"Private","message":"Just us"}

--- response: 201 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-30df07f9-c704-4779-a4bb-8e2d8fa8ca37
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
Location: /v1/conversations/cnv_476f21bd-aa0f-40a0-a1f6-56eb2b4224a9
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_476f21bd-aa0f-40a0-a1f6-56eb2b4224a9","subject":"Private","status":"open","region":"eu","participants":["qa-7debe6d7d83b","qa-b6f09e519d31"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:11.100501317Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9df485c7-46ab-4515-bd35-e36d7f505888

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9df485c7-46ab-4515-bd35-e36d7f505888
Content-Type: application/json

--- request body ---
{"handle":"qa-0215000c5deb","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9df485c7-46ab-4515-bd35-e36d7f505888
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abcc36ba-5759-482b-9ec4-b7a7a07ce191"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_476f21bd-aa0f-40a0-a1f6-56eb2b4224a9
correlation: qa-1b82b86c-0e65-4a03-8912-4ceec55367db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b82b86c-0e65-4a03-8912-4ceec55367db
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b82b86c-0e65-4a03-8912-4ceec55367db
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_476f21bd-aa0f-40a0-a1f6-56eb2b4224a9","correlationId":"qa-1b82b86c-0e65-4a03-8912-4ceec55367db"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_476f21bd-aa0f-40a0-a1f6-56eb2b4224a9/messages
correlation: qa-d725241e-ee69-43e3-9778-1e68bd6562dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d725241e-ee69-43e3-9778-1e68bd6562dd
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d725241e-ee69-43e3-9778-1e68bd6562dd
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_476f21bd-aa0f-40a0-a1f6-56eb2b4224a9/messages","correlationId":"qa-d725241e-ee69-43e3-9778-1e68bd6562dd"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_476f21bd-aa0f-40a0-a1f6-56eb2b4224a9/messages
correlation: qa-ce0ea0c1-0de3-4f43-beb8-5432127fa33f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce0ea0c1-0de3-4f43-beb8-5432127fa33f
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce0ea0c1-0de3-4f43-beb8-5432127fa33f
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_476f21bd-aa0f-40a0-a1f6-56eb2b4224a9/messages","correlationId":"qa-ce0ea0c1-0de3-4f43-beb8-5432127fa33f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a52e9d3a-cb3e-4303-be39-5d00752ce7ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a52e9d3a-cb3e-4303-be39-5d00752ce7ee
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a52e9d3a-cb3e-4303-be39-5d00752ce7ee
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
correlation: qa-de8460ef-be8e-4305-8c24-11ef231261f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de8460ef-be8e-4305-8c24-11ef231261f5
Content-Type: application/json

--- request body ---
{"handle":"qa-0215000c5deb","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de8460ef-be8e-4305-8c24-11ef231261f5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-de8460ef-be8e-4305-8c24-11ef231261f5"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-214b0818-c5ec-49eb-a0ad-51621621e9a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-214b0818-c5ec-49eb-a0ad-51621621e9a9
Content-Type: application/json

--- request body ---
{"handle":"qa-b6f09e519d31","password":"****"}

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-214b0818-c5ec-49eb-a0ad-51621621e9a9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e857f3e-4da5-4ea2-b145-d52fbf19a26e"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-800659c1-259d-4489-a71f-a42ef8f4527b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-800659c1-259d-4489-a71f-a42ef8f4527b
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-800659c1-259d-4489-a71f-a42ef8f4527b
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
correlation: qa-b7be2f2c-f9d7-4160-a288-8f633bb72d26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7be2f2c-f9d7-4160-a288-8f633bb72d26
Content-Type: application/json

--- request body ---
{"handle":"qa-b6f09e519d31","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7be2f2c-f9d7-4160-a288-8f633bb72d26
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b7be2f2c-f9d7-4160-a288-8f633bb72d26"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ea85848-b92e-4964-8146-85ddbf0d6386

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ea85848-b92e-4964-8146-85ddbf0d6386
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ea85848-b92e-4964-8146-85ddbf0d6386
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
correlation: qa-415f94f6-c07d-4b08-9d90-744ccc30ddc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-415f94f6-c07d-4b08-9d90-744ccc30ddc2
Content-Type: application/json

--- request body ---
{"handle":"qa-7debe6d7d83b","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-415f94f6-c07d-4b08-9d90-744ccc30ddc2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-415f94f6-c07d-4b08-9d90-744ccc30ddc2"}
```
