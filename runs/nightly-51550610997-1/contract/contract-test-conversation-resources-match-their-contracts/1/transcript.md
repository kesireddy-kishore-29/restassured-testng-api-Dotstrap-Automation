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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-886d0a59-7483-4149-8598-e813c03fa633` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-adb53167-f78f-4d42-91d3-4e6361c0ace9` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-8a0d35f0-3196-4dd8-a1bd-3bdf379fc9bb` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-eeac1961-a317-4f73-bcf0-8fc24c97d424` |
| 5 | `GET /v1/conversations` | 200 | 12 | `qa-aef42de8-3718-43b3-a2f5-753ec1ebc52c` |
| 6 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-73f7989e-7bfe-479b-ac17-b9b74bbfd886` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 4 | `qa-014fbf9d-4896-40d8-ac76-7e65697b88e0` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-fa010341-e3dc-4ec0-ad67-bd94e04fcb8f` |
| 9 | `POST /v1/auth/token` | 200 | 11 | `qa-3ae0cd0d-f997-4ffa-8973-b9646f50a9c0` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 11 | `qa-7823ecc2-cb41-4e51-a797-1cea146d1dd5` |
| 11 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d6b6e158-d88c-45f2-853a-a461ef2b61d9` |
| 12 | `POST /v1/auth/token` | 401 | 3 | `qa-9de91ada-f06b-4f3d-9c9f-75aa2fbe9305` |
| 13 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-731cacde-a971-4562-9979-1e8613b34d9e` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-e072a62c-6811-4146-8aca-1240707fa215` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-886d0a59-7483-4149-8598-e813c03fa633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-886d0a59-7483-4149-8598-e813c03fa633
Content-Type: application/json

--- request body ---
{"handle":"qa-343a25a36c44","displayName":"QA 343a25a36c44","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-886d0a59-7483-4149-8598-e813c03fa633
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 6
Location: /v1/accounts/qa-343a25a36c44
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5f6f14f7-50dd-4691-a9c3-2e5bd7cac506","handle":"qa-343a25a36c44","displayName":"QA 343a25a36c44","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.877572233Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-adb53167-f78f-4d42-91d3-4e6361c0ace9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adb53167-f78f-4d42-91d3-4e6361c0ace9
Content-Type: application/json

--- request body ---
{"handle":"qa-7f4db03e5f4c","displayName":"QA 7f4db03e5f4c","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-adb53167-f78f-4d42-91d3-4e6361c0ace9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 6
Location: /v1/accounts/qa-7f4db03e5f4c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c5be53b-42b7-45cc-9df4-0c9b37e50b9f","handle":"qa-7f4db03e5f4c","displayName":"QA 7f4db03e5f4c","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.898317220Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8a0d35f0-3196-4dd8-a1bd-3bdf379fc9bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a0d35f0-3196-4dd8-a1bd-3bdf379fc9bb
Content-Type: application/json

--- request body ---
{"handle":"qa-343a25a36c44","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a0d35f0-3196-4dd8-a1bd-3bdf379fc9bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f6f14f7-50dd-4691-a9c3-2e5bd7cac506"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-eeac1961-a317-4f73-bcf0-8fc24c97d424

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeac1961-a317-4f73-bcf0-8fc24c97d424
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7f4db03e5f4c","subject":"Contract check","message":"Hello"}

--- response: 201 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-eeac1961-a317-4f73-bcf0-8fc24c97d424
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
Location: /v1/conversations/cnv_999b9910-0a54-43c1-844f-e40d40db068f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_999b9910-0a54-43c1-844f-e40d40db068f","subject":"Contract check","status":"open","region":"eu","participants":["qa-343a25a36c44","qa-7f4db03e5f4c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:21.940198525Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-aef42de8-3718-43b3-a2f5-753ec1ebc52c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aef42de8-3718-43b3-a2f5-753ec1ebc52c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-aef42de8-3718-43b3-a2f5-753ec1ebc52c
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

{"items":[{"id":"cnv_999b9910-0a54-43c1-844f-e40d40db068f","subject":"Contract check","status":"open","region":"eu","participants":["qa-343a25a36c44","qa-7f4db03e5f4c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:21.940198525Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_999b9910-0a54-43c1-844f-e40d40db068f
correlation: qa-73f7989e-7bfe-479b-ac17-b9b74bbfd886

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73f7989e-7bfe-479b-ac17-b9b74bbfd886
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-73f7989e-7bfe-479b-ac17-b9b74bbfd886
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

{"id":"cnv_999b9910-0a54-43c1-844f-e40d40db068f","subject":"Contract check","status":"open","region":"eu","participants":["qa-343a25a36c44","qa-7f4db03e5f4c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:21.940198525Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_999b9910-0a54-43c1-844f-e40d40db068f/messages
correlation: qa-014fbf9d-4896-40d8-ac76-7e65697b88e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-014fbf9d-4896-40d8-ac76-7e65697b88e0
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-014fbf9d-4896-40d8-ac76-7e65697b88e0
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

{"id":"msg_a3e4b0ef-a34c-4964-b6ed-d924871ea661","conversationId":"cnv_999b9910-0a54-43c1-844f-e40d40db068f","sender":"qa-343a25a36c44","body":"Second","createdAt":"2026-12-24T08:59:22.002161556Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_999b9910-0a54-43c1-844f-e40d40db068f/messages
correlation: qa-fa010341-e3dc-4ec0-ad67-bd94e04fcb8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa010341-e3dc-4ec0-ad67-bd94e04fcb8f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa010341-e3dc-4ec0-ad67-bd94e04fcb8f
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

{"items":[{"id":"msg_24509da5-87e2-48fe-959e-50656fa615ea","conversationId":"cnv_999b9910-0a54-43c1-844f-e40d40db068f","sender":"qa-343a25a36c44","body":"Hello","createdAt":"2026-12-24T08:59:21.940218256Z"},{"id":"msg_a3e4b0ef-a34c-4964-b6ed-d924871ea661","conversationId":"cnv_999b9910-0a54-43c1-844f-e40d40db068f","sender":"qa-343a25a36c44","body":"Second","createdAt":"2026-12-24T08:59:22.002161556Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3ae0cd0d-f997-4ffa-8973-b9646f50a9c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ae0cd0d-f997-4ffa-8973-b9646f50a9c0
Content-Type: application/json

--- request body ---
{"handle":"qa-7f4db03e5f4c","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ae0cd0d-f997-4ffa-8973-b9646f50a9c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c5be53b-42b7-45cc-9df4-0c9b37e50b9f"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_999b9910-0a54-43c1-844f-e40d40db068f/read
correlation: qa-7823ecc2-cb41-4e51-a797-1cea146d1dd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7823ecc2-cb41-4e51-a797-1cea146d1dd5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7823ecc2-cb41-4e51-a797-1cea146d1dd5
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

{"conversationId":"cnv_999b9910-0a54-43c1-844f-e40d40db068f","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6b6e158-d88c-45f2-853a-a461ef2b61d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6b6e158-d88c-45f2-853a-a461ef2b61d9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6b6e158-d88c-45f2-853a-a461ef2b61d9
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
correlation: qa-9de91ada-f06b-4f3d-9c9f-75aa2fbe9305

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9de91ada-f06b-4f3d-9c9f-75aa2fbe9305
Content-Type: application/json

--- request body ---
{"handle":"qa-7f4db03e5f4c","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9de91ada-f06b-4f3d-9c9f-75aa2fbe9305
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9de91ada-f06b-4f3d-9c9f-75aa2fbe9305"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-731cacde-a971-4562-9979-1e8613b34d9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-731cacde-a971-4562-9979-1e8613b34d9e
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-731cacde-a971-4562-9979-1e8613b34d9e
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
correlation: qa-e072a62c-6811-4146-8aca-1240707fa215

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e072a62c-6811-4146-8aca-1240707fa215
Content-Type: application/json

--- request body ---
{"handle":"qa-343a25a36c44","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e072a62c-6811-4146-8aca-1240707fa215
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e072a62c-6811-4146-8aca-1240707fa215"}
```
