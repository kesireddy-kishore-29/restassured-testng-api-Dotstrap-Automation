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
| 1 | `POST /v1/accounts` | 201 | 305 | `qa-826e6031-9bf1-4361-ad4a-2c3267d2c0fc` |
| 2 | `POST /v1/accounts` | 201 | 73 | `qa-73f95923-f2a1-4c2b-81fa-e1ed92c94060` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-b0df2642-b783-4e93-8d60-ff7280e8a1f0` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-2ab24a81-71b6-47b2-bc3d-26940c4161ad` |
| 5 | `GET /v1/conversations/{id}` | 200 | 31 | `qa-706c6249-e9cf-4f8a-a542-3315a3442186` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-2f19d855-602b-499e-8fa1-267498037581` |
| 7 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-227136d2-8241-4629-8e58-405ff37da7b5` |
| 8 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-9956e3cd-2ed5-471b-ac98-cbb51c71ff9e` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-de834d68-78c2-41f5-be81-f6900740c919` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-2fcf3142-3874-41a6-8f7c-a2a627b0eccf` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-fe9c8d9e-47bf-477e-be86-b3178d700d42` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-826e6031-9bf1-4361-ad4a-2c3267d2c0fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-826e6031-9bf1-4361-ad4a-2c3267d2c0fc
Content-Type: application/json

--- request body ---
{"handle":"qa-22fe590b853a","displayName":"QA 22fe590b853a","password":"****","region":"in"}

--- response: 201 in 305 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-826e6031-9bf1-4361-ad4a-2c3267d2c0fc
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
Location: /v1/accounts/qa-22fe590b853a
X-Served-Region: in
Content-Length: 181

{"id":"acc_2cf7c726-e84c-49da-9223-bfccb93c0511","handle":"qa-22fe590b853a","displayName":"QA 22fe590b853a","region":"in","role":"user","createdAt":"2026-12-18T08:28:07.670167463Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-73f95923-f2a1-4c2b-81fa-e1ed92c94060

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73f95923-f2a1-4c2b-81fa-e1ed92c94060
Content-Type: application/json

--- request body ---
{"handle":"qa-44dbe00a6c5b","displayName":"QA 44dbe00a6c5b","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-73f95923-f2a1-4c2b-81fa-e1ed92c94060
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-44dbe00a6c5b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a0c25bf6-205f-474e-8394-2d70b8c39968","handle":"qa-44dbe00a6c5b","displayName":"QA 44dbe00a6c5b","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.003834427Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b0df2642-b783-4e93-8d60-ff7280e8a1f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0df2642-b783-4e93-8d60-ff7280e8a1f0
Content-Type: application/json

--- request body ---
{"handle":"qa-22fe590b853a","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0df2642-b783-4e93-8d60-ff7280e8a1f0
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2cf7c726-e84c-49da-9223-bfccb93c0511"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2ab24a81-71b6-47b2-bc3d-26940c4161ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ab24a81-71b6-47b2-bc3d-26940c4161ad
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-44dbe00a6c5b","subject":"Across regions","message":"Namaste"}

--- response: 201 in 38 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ab24a81-71b6-47b2-bc3d-26940c4161ad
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
Location: /v1/conversations/cnv_1eda932a-d019-47f7-8677-e4d37528219d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1eda932a-d019-47f7-8677-e4d37528219d","subject":"Across regions","status":"open","region":"eu","participants":["qa-22fe590b853a","qa-44dbe00a6c5b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:08.140972413Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_1eda932a-d019-47f7-8677-e4d37528219d
correlation: qa-706c6249-e9cf-4f8a-a542-3315a3442186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-706c6249-e9cf-4f8a-a542-3315a3442186
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-706c6249-e9cf-4f8a-a542-3315a3442186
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

{"id":"cnv_1eda932a-d019-47f7-8677-e4d37528219d","subject":"Across regions","status":"open","region":"eu","participants":["qa-22fe590b853a","qa-44dbe00a6c5b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:08.140972413Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2f19d855-602b-499e-8fa1-267498037581

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f19d855-602b-499e-8fa1-267498037581
Content-Type: application/json

--- request body ---
{"handle":"qa-44dbe00a6c5b","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f19d855-602b-499e-8fa1-267498037581
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a0c25bf6-205f-474e-8394-2d70b8c39968"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_1eda932a-d019-47f7-8677-e4d37528219d
correlation: qa-227136d2-8241-4629-8e58-405ff37da7b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-227136d2-8241-4629-8e58-405ff37da7b5
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-227136d2-8241-4629-8e58-405ff37da7b5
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

{"id":"cnv_1eda932a-d019-47f7-8677-e4d37528219d","subject":"Across regions","status":"open","region":"eu","participants":["qa-22fe590b853a","qa-44dbe00a6c5b"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-18T08:28:08.140972413Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9956e3cd-2ed5-471b-ac98-cbb51c71ff9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9956e3cd-2ed5-471b-ac98-cbb51c71ff9e
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9956e3cd-2ed5-471b-ac98-cbb51c71ff9e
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
correlation: qa-de834d68-78c2-41f5-be81-f6900740c919

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de834d68-78c2-41f5-be81-f6900740c919
Content-Type: application/json

--- request body ---
{"handle":"qa-44dbe00a6c5b","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de834d68-78c2-41f5-be81-f6900740c919
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-de834d68-78c2-41f5-be81-f6900740c919"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2fcf3142-3874-41a6-8f7c-a2a627b0eccf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fcf3142-3874-41a6-8f7c-a2a627b0eccf
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2fcf3142-3874-41a6-8f7c-a2a627b0eccf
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
correlation: qa-fe9c8d9e-47bf-477e-be86-b3178d700d42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe9c8d9e-47bf-477e-be86-b3178d700d42
Content-Type: application/json

--- request body ---
{"handle":"qa-22fe590b853a","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe9c8d9e-47bf-477e-be86-b3178d700d42
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe9c8d9e-47bf-477e-be86-b3178d700d42"}
```
