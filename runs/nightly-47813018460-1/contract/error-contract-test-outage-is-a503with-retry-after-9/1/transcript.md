# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-f8650ce2-36db-4daa-92f9-13a38b6f5c36` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-428501ef-cd5d-4ada-b229-a365c5ae41c9` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-5a4dfe2f-5cb4-476a-88d1-ea9561826266` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-cf6e1923-39ee-4361-aa91-caad1b644526` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 23 | `qa-e1942d99-3d87-4cfa-9e74-3e4ac8edfbf0` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-9cfe9c34-298d-463c-a3ea-f963bc51b1e1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-aac915db-4e93-4334-9b4d-0fe8e2e6911f` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-b7b55cdf-27a8-4030-a529-93d82cfc44b7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-c190dfa7-8322-41a6-903d-45cfe1c53f4a` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-15344d9e-7a35-4da3-b4a4-fe99a0f5d87b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f8650ce2-36db-4daa-92f9-13a38b6f5c36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8650ce2-36db-4daa-92f9-13a38b6f5c36
Content-Type: application/json

--- request body ---
{"handle":"qa-7952556482c8","displayName":"QA 7952556482c8","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8650ce2-36db-4daa-92f9-13a38b6f5c36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Location: /v1/accounts/qa-7952556482c8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_186f86ad-5174-4814-b15a-9c1889a8ad1a","handle":"qa-7952556482c8","displayName":"QA 7952556482c8","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.673631980Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-428501ef-cd5d-4ada-b229-a365c5ae41c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-428501ef-cd5d-4ada-b229-a365c5ae41c9
Content-Type: application/json

--- request body ---
{"handle":"qa-d93097f14661","displayName":"QA d93097f14661","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-428501ef-cd5d-4ada-b229-a365c5ae41c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Location: /v1/accounts/qa-d93097f14661
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4bd9824e-7b7e-4acf-8a50-785fe44c9af1","handle":"qa-d93097f14661","displayName":"QA d93097f14661","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.751426281Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5a4dfe2f-5cb4-476a-88d1-ea9561826266

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a4dfe2f-5cb4-476a-88d1-ea9561826266
Content-Type: application/json

--- request body ---
{"handle":"qa-7952556482c8","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a4dfe2f-5cb4-476a-88d1-ea9561826266
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_186f86ad-5174-4814-b15a-9c1889a8ad1a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cf6e1923-39ee-4361-aa91-caad1b644526

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf6e1923-39ee-4361-aa91-caad1b644526
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d93097f14661","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf6e1923-39ee-4361-aa91-caad1b644526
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
Location: /v1/conversations/cnv_d5cc3ae0-b3f2-47b8-a04d-344b9588cae6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d5cc3ae0-b3f2-47b8-a04d-344b9588cae6","subject":"Error contract","status":"open","region":"eu","participants":["qa-7952556482c8","qa-d93097f14661"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.846561462Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_d5cc3ae0-b3f2-47b8-a04d-344b9588cae6/messages
correlation: qa-e1942d99-3d87-4cfa-9e74-3e4ac8edfbf0

--- request headers ---
Accept: application/json
X-Fault-Key: 67cf6b2a-fb63-4300-ab96-1f9c7342c071
X-Fault: unavailable-once
X-Correlation-Id: qa-e1942d99-3d87-4cfa-9e74-3e4ac8edfbf0
Content-Type: application/json

--- response: 503 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1942d99-3d87-4cfa-9e74-3e4ac8edfbf0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_d5cc3ae0-b3f2-47b8-a04d-344b9588cae6/messages","correlationId":"qa-e1942d99-3d87-4cfa-9e74-3e4ac8edfbf0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9cfe9c34-298d-463c-a3ea-f963bc51b1e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cfe9c34-298d-463c-a3ea-f963bc51b1e1
Content-Type: application/json

--- request body ---
{"handle":"qa-d93097f14661","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cfe9c34-298d-463c-a3ea-f963bc51b1e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4bd9824e-7b7e-4acf-8a50-785fe44c9af1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aac915db-4e93-4334-9b4d-0fe8e2e6911f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aac915db-4e93-4334-9b4d-0fe8e2e6911f
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aac915db-4e93-4334-9b4d-0fe8e2e6911f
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
correlation: qa-b7b55cdf-27a8-4030-a529-93d82cfc44b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7b55cdf-27a8-4030-a529-93d82cfc44b7
Content-Type: application/json

--- request body ---
{"handle":"qa-d93097f14661","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7b55cdf-27a8-4030-a529-93d82cfc44b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b7b55cdf-27a8-4030-a529-93d82cfc44b7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c190dfa7-8322-41a6-903d-45cfe1c53f4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c190dfa7-8322-41a6-903d-45cfe1c53f4a
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c190dfa7-8322-41a6-903d-45cfe1c53f4a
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-15344d9e-7a35-4da3-b4a4-fe99a0f5d87b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15344d9e-7a35-4da3-b4a4-fe99a0f5d87b
Content-Type: application/json

--- request body ---
{"handle":"qa-7952556482c8","password":"****"}

--- response: 401 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15344d9e-7a35-4da3-b4a4-fe99a0f5d87b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15344d9e-7a35-4da3-b4a4-fe99a0f5d87b"}
```
