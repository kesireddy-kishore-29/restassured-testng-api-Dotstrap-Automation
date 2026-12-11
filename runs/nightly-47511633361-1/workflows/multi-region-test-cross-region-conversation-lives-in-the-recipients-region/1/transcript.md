# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 390 | `qa-ef1584cb-9dce-4b12-b5c7-d9d33a11b47b` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-bf9d9e18-b123-4d66-82c5-6a7653dd84d3` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-b4b88052-f547-47f9-abed-18574acb1baa` |
| 4 | `POST /v1/conversations` | 201 | 78 | `qa-cf0d468d-99f7-490e-ac30-531cfa7c6cdb` |
| 5 | `GET /v1/conversations/{id}` | 200 | 28 | `qa-6c3fe985-f92c-4f6f-9790-6933205c702f` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-bf1b34ae-41ec-4342-aede-7223a76482a0` |
| 7 | `GET /v1/conversations/{id}` | 200 | 14 | `qa-43bdb18b-965f-43a2-925e-8423c6f6b480` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-77d8864d-784a-46ef-b5d5-3272cfc83e18` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-2cd4c723-4ad5-4b14-a95d-9563af8e5336` |
| 10 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-826b9d32-bcbb-4b75-a8fc-00d2c9495115` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-4e154ae1-0a4e-45aa-bf0e-3312a2ee926a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef1584cb-9dce-4b12-b5c7-d9d33a11b47b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef1584cb-9dce-4b12-b5c7-d9d33a11b47b
Content-Type: application/json

--- request body ---
{"handle":"qa-6dbffb64e29a","displayName":"QA 6dbffb64e29a","password":"****","region":"in"}

--- response: 201 in 390 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef1584cb-9dce-4b12-b5c7-d9d33a11b47b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-6dbffb64e29a
X-Served-Region: in
Content-Length: 181

{"id":"acc_3e2ae6a9-cf4f-4591-9e70-51c152db5264","handle":"qa-6dbffb64e29a","displayName":"QA 6dbffb64e29a","region":"in","role":"user","createdAt":"2026-12-05T10:53:37.274533188Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bf9d9e18-b123-4d66-82c5-6a7653dd84d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf9d9e18-b123-4d66-82c5-6a7653dd84d3
Content-Type: application/json

--- request body ---
{"handle":"qa-0011db84b7bf","displayName":"QA 0011db84b7bf","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf9d9e18-b123-4d66-82c5-6a7653dd84d3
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
Location: /v1/accounts/qa-0011db84b7bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_74c6670c-3ef7-47a5-ab57-ef8e4992320c","handle":"qa-0011db84b7bf","displayName":"QA 0011db84b7bf","region":"eu","role":"user","createdAt":"2026-12-05T10:53:37.636610164Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b4b88052-f547-47f9-abed-18574acb1baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4b88052-f547-47f9-abed-18574acb1baa
Content-Type: application/json

--- request body ---
{"handle":"qa-6dbffb64e29a","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4b88052-f547-47f9-abed-18574acb1baa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e2ae6a9-cf4f-4591-9e70-51c152db5264"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cf0d468d-99f7-490e-ac30-531cfa7c6cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf0d468d-99f7-490e-ac30-531cfa7c6cdb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0011db84b7bf","subject":"Across regions","message":"Namaste"}

--- response: 201 in 78 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf0d468d-99f7-490e-ac30-531cfa7c6cdb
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
X-Served-Region: in
Location: /v1/conversations/cnv_f79c9c33-d98c-4cbb-b159-7a910692d0bc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f79c9c33-d98c-4cbb-b159-7a910692d0bc","subject":"Across regions","status":"open","region":"eu","participants":["qa-6dbffb64e29a","qa-0011db84b7bf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:37.766049735Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_f79c9c33-d98c-4cbb-b159-7a910692d0bc
correlation: qa-6c3fe985-f92c-4f6f-9790-6933205c702f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c3fe985-f92c-4f6f-9790-6933205c702f
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c3fe985-f92c-4f6f-9790-6933205c702f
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
X-Served-Region: in
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f79c9c33-d98c-4cbb-b159-7a910692d0bc","subject":"Across regions","status":"open","region":"eu","participants":["qa-6dbffb64e29a","qa-0011db84b7bf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:37.766049735Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf1b34ae-41ec-4342-aede-7223a76482a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf1b34ae-41ec-4342-aede-7223a76482a0
Content-Type: application/json

--- request body ---
{"handle":"qa-0011db84b7bf","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf1b34ae-41ec-4342-aede-7223a76482a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_74c6670c-3ef7-47a5-ab57-ef8e4992320c"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_f79c9c33-d98c-4cbb-b159-7a910692d0bc
correlation: qa-43bdb18b-965f-43a2-925e-8423c6f6b480

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43bdb18b-965f-43a2-925e-8423c6f6b480
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-43bdb18b-965f-43a2-925e-8423c6f6b480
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f79c9c33-d98c-4cbb-b159-7a910692d0bc","subject":"Across regions","status":"open","region":"eu","participants":["qa-6dbffb64e29a","qa-0011db84b7bf"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-05T10:53:37.766049735Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-77d8864d-784a-46ef-b5d5-3272cfc83e18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77d8864d-784a-46ef-b5d5-3272cfc83e18
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-77d8864d-784a-46ef-b5d5-3272cfc83e18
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-2cd4c723-4ad5-4b14-a95d-9563af8e5336

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cd4c723-4ad5-4b14-a95d-9563af8e5336
Content-Type: application/json

--- request body ---
{"handle":"qa-0011db84b7bf","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cd4c723-4ad5-4b14-a95d-9563af8e5336
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2cd4c723-4ad5-4b14-a95d-9563af8e5336"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-826b9d32-bcbb-4b75-a8fc-00d2c9495115

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-826b9d32-bcbb-4b75-a8fc-00d2c9495115
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-826b9d32-bcbb-4b75-a8fc-00d2c9495115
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
X-Served-Region: in
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-4e154ae1-0a4e-45aa-bf0e-3312a2ee926a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e154ae1-0a4e-45aa-bf0e-3312a2ee926a
Content-Type: application/json

--- request body ---
{"handle":"qa-6dbffb64e29a","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e154ae1-0a4e-45aa-bf0e-3312a2ee926a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e154ae1-0a4e-45aa-bf0e-3312a2ee926a"}
```
