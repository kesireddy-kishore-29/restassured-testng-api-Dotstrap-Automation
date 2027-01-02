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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-1a439698-06fe-456a-b365-c3ef4e79dd52` |
| 2 | `POST /v1/accounts` | 201 | 9 | `qa-171152be-ab3c-4280-916e-80b02d470ef7` |
| 3 | `POST /v1/accounts` | 201 | 15 | `qa-cbe41cc0-04fe-4af2-9830-67c317825dfb` |
| 4 | `POST /v1/auth/token` | 200 | 8 | `qa-642a5b4d-b812-4bcd-8683-342ca1cf3a4d` |
| 5 | `POST /v1/conversations` | 201 | 4 | `qa-fc26abb1-b8af-4da6-8540-787b286b7f95` |
| 6 | `POST /v1/auth/token` | 200 | 7 | `qa-ee7e1d23-82d2-46ea-8c76-9175e78dab72` |
| 7 | `GET /v1/conversations/{id}` | 403 | 7 | `qa-0ee890e5-a096-4b0c-8c12-b0d776ff2e0a` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 5 | `qa-1da3ca69-40a0-4b51-bcd7-ab03b8dd1b5f` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 5 | `qa-41ec4108-e76a-48c4-b7c8-fcf84687bd74` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-a2828d75-be73-4dba-be0a-608919eb4d03` |
| 11 | `POST /v1/auth/token` | 401 | 18 | `qa-c005e6c7-aa3f-4b86-ba6c-451b77621775` |
| 12 | `POST /v1/auth/token` | 200 | 11 | `qa-ecc308d7-f032-4e5f-8242-b0273ebecd44` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-869fa538-f33c-48b0-b0bd-1c061d5230d1` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-35948f44-8af4-43b4-ab15-8c23eb62aff3` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-689a3945-aef0-43c4-8212-e3278cdd8c0f` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-1b41f2b7-97c3-434d-b5c1-d7e782914196` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1a439698-06fe-456a-b365-c3ef4e79dd52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a439698-06fe-456a-b365-c3ef4e79dd52
Content-Type: application/json

--- request body ---
{"handle":"qa-17c35670dcdb","displayName":"QA 17c35670dcdb","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a439698-06fe-456a-b365-c3ef4e79dd52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-17c35670dcdb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d57c1f2-5486-4e70-81ea-33bd2316f314","handle":"qa-17c35670dcdb","displayName":"QA 17c35670dcdb","region":"eu","role":"user","createdAt":"2026-12-28T09:57:28.564106157Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-171152be-ab3c-4280-916e-80b02d470ef7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-171152be-ab3c-4280-916e-80b02d470ef7
Content-Type: application/json

--- request body ---
{"handle":"qa-50fe64337744","displayName":"QA 50fe64337744","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-171152be-ab3c-4280-916e-80b02d470ef7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-50fe64337744
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06986b7f-d50e-4751-9b00-96b29dcab6a3","handle":"qa-50fe64337744","displayName":"QA 50fe64337744","region":"eu","role":"user","createdAt":"2026-12-28T09:57:28.577888898Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-cbe41cc0-04fe-4af2-9830-67c317825dfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbe41cc0-04fe-4af2-9830-67c317825dfb
Content-Type: application/json

--- request body ---
{"handle":"qa-62fd4fe82870","displayName":"QA 62fd4fe82870","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbe41cc0-04fe-4af2-9830-67c317825dfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Location: /v1/accounts/qa-62fd4fe82870
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1af04fa9-9772-4374-aa5f-e90f52a2d5a8","handle":"qa-62fd4fe82870","displayName":"QA 62fd4fe82870","region":"eu","role":"user","createdAt":"2026-12-28T09:57:28.598957492Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-642a5b4d-b812-4bcd-8683-342ca1cf3a4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-642a5b4d-b812-4bcd-8683-342ca1cf3a4d
Content-Type: application/json

--- request body ---
{"handle":"qa-17c35670dcdb","password":"****"}

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-642a5b4d-b812-4bcd-8683-342ca1cf3a4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d57c1f2-5486-4e70-81ea-33bd2316f314"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-fc26abb1-b8af-4da6-8540-787b286b7f95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc26abb1-b8af-4da6-8540-787b286b7f95
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-50fe64337744","subject":"Private","message":"Just us"}

--- response: 201 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc26abb1-b8af-4da6-8540-787b286b7f95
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
Location: /v1/conversations/cnv_4ad9f3ee-3d15-4e75-b90b-467e20a3c37d
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_4ad9f3ee-3d15-4e75-b90b-467e20a3c37d","subject":"Private","status":"open","region":"eu","participants":["qa-17c35670dcdb","qa-50fe64337744"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:28.621551979Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ee7e1d23-82d2-46ea-8c76-9175e78dab72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee7e1d23-82d2-46ea-8c76-9175e78dab72
Content-Type: application/json

--- request body ---
{"handle":"qa-62fd4fe82870","password":"****"}

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee7e1d23-82d2-46ea-8c76-9175e78dab72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1af04fa9-9772-4374-aa5f-e90f52a2d5a8"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_4ad9f3ee-3d15-4e75-b90b-467e20a3c37d
correlation: qa-0ee890e5-a096-4b0c-8c12-b0d776ff2e0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ee890e5-a096-4b0c-8c12-b0d776ff2e0a
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ee890e5-a096-4b0c-8c12-b0d776ff2e0a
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4ad9f3ee-3d15-4e75-b90b-467e20a3c37d","correlationId":"qa-0ee890e5-a096-4b0c-8c12-b0d776ff2e0a"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_4ad9f3ee-3d15-4e75-b90b-467e20a3c37d/messages
correlation: qa-1da3ca69-40a0-4b51-bcd7-ab03b8dd1b5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1da3ca69-40a0-4b51-bcd7-ab03b8dd1b5f
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1da3ca69-40a0-4b51-bcd7-ab03b8dd1b5f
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4ad9f3ee-3d15-4e75-b90b-467e20a3c37d/messages","correlationId":"qa-1da3ca69-40a0-4b51-bcd7-ab03b8dd1b5f"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_4ad9f3ee-3d15-4e75-b90b-467e20a3c37d/messages
correlation: qa-41ec4108-e76a-48c4-b7c8-fcf84687bd74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41ec4108-e76a-48c4-b7c8-fcf84687bd74
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41ec4108-e76a-48c4-b7c8-fcf84687bd74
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4ad9f3ee-3d15-4e75-b90b-467e20a3c37d/messages","correlationId":"qa-41ec4108-e76a-48c4-b7c8-fcf84687bd74"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2828d75-be73-4dba-be0a-608919eb4d03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2828d75-be73-4dba-be0a-608919eb4d03
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2828d75-be73-4dba-be0a-608919eb4d03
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
correlation: qa-c005e6c7-aa3f-4b86-ba6c-451b77621775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c005e6c7-aa3f-4b86-ba6c-451b77621775
Content-Type: application/json

--- request body ---
{"handle":"qa-62fd4fe82870","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c005e6c7-aa3f-4b86-ba6c-451b77621775
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c005e6c7-aa3f-4b86-ba6c-451b77621775"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-ecc308d7-f032-4e5f-8242-b0273ebecd44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecc308d7-f032-4e5f-8242-b0273ebecd44
Content-Type: application/json

--- request body ---
{"handle":"qa-50fe64337744","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecc308d7-f032-4e5f-8242-b0273ebecd44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06986b7f-d50e-4751-9b00-96b29dcab6a3"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-869fa538-f33c-48b0-b0bd-1c061d5230d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-869fa538-f33c-48b0-b0bd-1c061d5230d1
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-869fa538-f33c-48b0-b0bd-1c061d5230d1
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
correlation: qa-35948f44-8af4-43b4-ab15-8c23eb62aff3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35948f44-8af4-43b4-ab15-8c23eb62aff3
Content-Type: application/json

--- request body ---
{"handle":"qa-50fe64337744","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35948f44-8af4-43b4-ab15-8c23eb62aff3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-35948f44-8af4-43b4-ab15-8c23eb62aff3"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-689a3945-aef0-43c4-8212-e3278cdd8c0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-689a3945-aef0-43c4-8212-e3278cdd8c0f
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-689a3945-aef0-43c4-8212-e3278cdd8c0f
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
correlation: qa-1b41f2b7-97c3-434d-b5c1-d7e782914196

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b41f2b7-97c3-434d-b5c1-d7e782914196
Content-Type: application/json

--- request body ---
{"handle":"qa-17c35670dcdb","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b41f2b7-97c3-434d-b5c1-d7e782914196
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1b41f2b7-97c3-434d-b5c1-d7e782914196"}
```
