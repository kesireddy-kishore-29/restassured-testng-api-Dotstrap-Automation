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
| 1 | `POST /v1/accounts` | 201 | 552 | `qa-dc7cdbb8-476c-40ad-a95b-67d4fb2031be` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-c75141f4-7b91-4950-85f9-0dd4f4dd3abd` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-d19b58a1-56ca-403c-b4a8-0905428cf50e` |
| 4 | `POST /v1/conversations` | 201 | 98 | `qa-c001b67a-f969-4d54-9b7f-4119df22b957` |
| 5 | `GET /v1/conversations/{id}` | 200 | 38 | `qa-0bd34327-a83b-459e-9396-dc48e14417b9` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-56ce731b-b99f-44a9-ad2d-f4b3281a3cbf` |
| 7 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-651926b5-ab61-400f-99e6-7588721a4c7a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-01eeebc5-265b-43cf-a14f-56077df39560` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-1ec96257-a645-4b59-8b35-e50886010aee` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-18d90af8-c9da-4d6b-9dde-7fa0d1d555de` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-3d704530-6f93-4811-8a17-6d2db5f05967` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc7cdbb8-476c-40ad-a95b-67d4fb2031be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc7cdbb8-476c-40ad-a95b-67d4fb2031be
Content-Type: application/json

--- request body ---
{"handle":"qa-ba7f7ca65a97","displayName":"QA ba7f7ca65a97","password":"****","region":"in"}

--- response: 201 in 552 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc7cdbb8-476c-40ad-a95b-67d4fb2031be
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
Location: /v1/accounts/qa-ba7f7ca65a97
X-Served-Region: in
Content-Length: 181

{"id":"acc_27fe0042-c8cf-4309-b194-d56881422ea1","handle":"qa-ba7f7ca65a97","displayName":"QA ba7f7ca65a97","region":"in","role":"user","createdAt":"2026-12-29T09:44:18.706697224Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c75141f4-7b91-4950-85f9-0dd4f4dd3abd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c75141f4-7b91-4950-85f9-0dd4f4dd3abd
Content-Type: application/json

--- request body ---
{"handle":"qa-2c7901bc6228","displayName":"QA 2c7901bc6228","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c75141f4-7b91-4950-85f9-0dd4f4dd3abd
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
Location: /v1/accounts/qa-2c7901bc6228
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76d78fd5-9f97-40c2-ab54-b4db4a559a27","handle":"qa-2c7901bc6228","displayName":"QA 2c7901bc6228","region":"eu","role":"user","createdAt":"2026-12-29T09:44:19.136085731Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d19b58a1-56ca-403c-b4a8-0905428cf50e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d19b58a1-56ca-403c-b4a8-0905428cf50e
Content-Type: application/json

--- request body ---
{"handle":"qa-ba7f7ca65a97","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d19b58a1-56ca-403c-b4a8-0905428cf50e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27fe0042-c8cf-4309-b194-d56881422ea1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c001b67a-f969-4d54-9b7f-4119df22b957

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c001b67a-f969-4d54-9b7f-4119df22b957
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2c7901bc6228","subject":"Across regions","message":"Namaste"}

--- response: 201 in 98 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c001b67a-f969-4d54-9b7f-4119df22b957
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
Location: /v1/conversations/cnv_420d928c-c671-4a3e-861c-632a49932298
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_420d928c-c671-4a3e-861c-632a49932298","subject":"Across regions","status":"open","region":"eu","participants":["qa-ba7f7ca65a97","qa-2c7901bc6228"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:19.289819037Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_420d928c-c671-4a3e-861c-632a49932298
correlation: qa-0bd34327-a83b-459e-9396-dc48e14417b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bd34327-a83b-459e-9396-dc48e14417b9
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bd34327-a83b-459e-9396-dc48e14417b9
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

{"id":"cnv_420d928c-c671-4a3e-861c-632a49932298","subject":"Across regions","status":"open","region":"eu","participants":["qa-ba7f7ca65a97","qa-2c7901bc6228"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:19.289819037Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-56ce731b-b99f-44a9-ad2d-f4b3281a3cbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56ce731b-b99f-44a9-ad2d-f4b3281a3cbf
Content-Type: application/json

--- request body ---
{"handle":"qa-2c7901bc6228","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-56ce731b-b99f-44a9-ad2d-f4b3281a3cbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76d78fd5-9f97-40c2-ab54-b4db4a559a27"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_420d928c-c671-4a3e-861c-632a49932298
correlation: qa-651926b5-ab61-400f-99e6-7588721a4c7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-651926b5-ab61-400f-99e6-7588721a4c7a
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-651926b5-ab61-400f-99e6-7588721a4c7a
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

{"id":"cnv_420d928c-c671-4a3e-861c-632a49932298","subject":"Across regions","status":"open","region":"eu","participants":["qa-ba7f7ca65a97","qa-2c7901bc6228"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-29T09:44:19.289819037Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01eeebc5-265b-43cf-a14f-56077df39560

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01eeebc5-265b-43cf-a14f-56077df39560
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01eeebc5-265b-43cf-a14f-56077df39560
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
correlation: qa-1ec96257-a645-4b59-8b35-e50886010aee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ec96257-a645-4b59-8b35-e50886010aee
Content-Type: application/json

--- request body ---
{"handle":"qa-2c7901bc6228","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ec96257-a645-4b59-8b35-e50886010aee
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1ec96257-a645-4b59-8b35-e50886010aee"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-18d90af8-c9da-4d6b-9dde-7fa0d1d555de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18d90af8-c9da-4d6b-9dde-7fa0d1d555de
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-18d90af8-c9da-4d6b-9dde-7fa0d1d555de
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
correlation: qa-3d704530-6f93-4811-8a17-6d2db5f05967

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d704530-6f93-4811-8a17-6d2db5f05967
Content-Type: application/json

--- request body ---
{"handle":"qa-ba7f7ca65a97","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d704530-6f93-4811-8a17-6d2db5f05967
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3d704530-6f93-4811-8a17-6d2db5f05967"}
```
