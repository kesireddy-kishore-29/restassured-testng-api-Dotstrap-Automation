# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-811736c5-61d4-41e7-a98c-359f921371ae` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-ab2d0b4a-ec47-4bec-9377-e73259b3242f` |
| 3 | `POST /v1/auth/token` | 200 | 5 | `qa-5fb7841e-82b8-4ce7-afb0-b1f875f374d1` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-948218dc-d301-472e-8f9f-7d72e12ff0e3` |
| 5 | `POST /v1/auth/token` | 200 | 17 | `qa-d4eb2f93-c70a-4899-9932-c90aba178f1c` |
| 6 | `GET /v1/admin/stats` | 200 | 14 | `qa-45438674-ac48-4c7c-b38d-81caefbc062a` |
| 7 | `POST /v1/auth/token` | 200 | 22 | `qa-58a33b94-9551-4634-920f-b82a13fec2e8` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7c70909f-81a3-44e7-abba-a4fa135f179e` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-3f3835d0-ee4d-4fdd-8e71-06a62d423850` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-2bccb2a8-b12b-46b8-8a77-a290fca177a3` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-fb87f080-a51e-49e1-b38b-df099e0f5811` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-811736c5-61d4-41e7-a98c-359f921371ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-811736c5-61d4-41e7-a98c-359f921371ae
Content-Type: application/json

--- request body ---
{"handle":"qa-1702bc937961","displayName":"QA 1702bc937961","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-811736c5-61d4-41e7-a98c-359f921371ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 7
Location: /v1/accounts/qa-1702bc937961
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bb7c4e29-d29e-414a-9bf2-a8d7a075e5a0","handle":"qa-1702bc937961","displayName":"QA 1702bc937961","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.645697476Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ab2d0b4a-ec47-4bec-9377-e73259b3242f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab2d0b4a-ec47-4bec-9377-e73259b3242f
Content-Type: application/json

--- request body ---
{"handle":"qa-f6883814c767","displayName":"QA f6883814c767","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab2d0b4a-ec47-4bec-9377-e73259b3242f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Location: /v1/accounts/qa-f6883814c767
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8b467644-48f5-4550-90c2-61c3cf241fc8","handle":"qa-f6883814c767","displayName":"QA f6883814c767","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.684075366Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5fb7841e-82b8-4ce7-afb0-b1f875f374d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fb7841e-82b8-4ce7-afb0-b1f875f374d1
Content-Type: application/json

--- request body ---
{"handle":"qa-1702bc937961","password":"****"}

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fb7841e-82b8-4ce7-afb0-b1f875f374d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb7c4e29-d29e-414a-9bf2-a8d7a075e5a0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-948218dc-d301-472e-8f9f-7d72e12ff0e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-948218dc-d301-472e-8f9f-7d72e12ff0e3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f6883814c767","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-948218dc-d301-472e-8f9f-7d72e12ff0e3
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
Location: /v1/conversations/cnv_d640bf91-f32c-40f6-93af-7b92b627ece4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d640bf91-f32c-40f6-93af-7b92b627ece4","subject":"Error contract","status":"open","region":"eu","participants":["qa-1702bc937961","qa-f6883814c767"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.708061329Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d4eb2f93-c70a-4899-9932-c90aba178f1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4eb2f93-c70a-4899-9932-c90aba178f1c
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4eb2f93-c70a-4899-9932-c90aba178f1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f483ab13-e867-4701-a17c-1c10126c5746"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-45438674-ac48-4c7c-b38d-81caefbc062a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45438674-ac48-4c7c-b38d-81caefbc062a
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-45438674-ac48-4c7c-b38d-81caefbc062a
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
Content-Length: 46

{"accounts":5,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-58a33b94-9551-4634-920f-b82a13fec2e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58a33b94-9551-4634-920f-b82a13fec2e8
Content-Type: application/json

--- request body ---
{"handle":"qa-f6883814c767","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-58a33b94-9551-4634-920f-b82a13fec2e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b467644-48f5-4550-90c2-61c3cf241fc8"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7c70909f-81a3-44e7-abba-a4fa135f179e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c70909f-81a3-44e7-abba-a4fa135f179e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7c70909f-81a3-44e7-abba-a4fa135f179e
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3f3835d0-ee4d-4fdd-8e71-06a62d423850

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f3835d0-ee4d-4fdd-8e71-06a62d423850
Content-Type: application/json

--- request body ---
{"handle":"qa-f6883814c767","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f3835d0-ee4d-4fdd-8e71-06a62d423850
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3f3835d0-ee4d-4fdd-8e71-06a62d423850"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2bccb2a8-b12b-46b8-8a77-a290fca177a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bccb2a8-b12b-46b8-8a77-a290fca177a3
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2bccb2a8-b12b-46b8-8a77-a290fca177a3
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-fb87f080-a51e-49e1-b38b-df099e0f5811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb87f080-a51e-49e1-b38b-df099e0f5811
Content-Type: application/json

--- request body ---
{"handle":"qa-1702bc937961","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb87f080-a51e-49e1-b38b-df099e0f5811
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb87f080-a51e-49e1-b38b-df099e0f5811"}
```
