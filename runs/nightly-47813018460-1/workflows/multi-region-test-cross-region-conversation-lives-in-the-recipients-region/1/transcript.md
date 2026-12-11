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
| 1 | `POST /v1/accounts` | 201 | 440 | `qa-fb333c59-ceea-442e-882c-96a81d8637ff` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-f9e153be-e5ea-432b-ab17-6bcb0f0e4479` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-cb31d2c1-b39b-4a06-acde-5f55b5c99f39` |
| 4 | `POST /v1/conversations` | 201 | 77 | `qa-eddb5b79-a68b-4122-a2e1-37edb964f857` |
| 5 | `GET /v1/conversations/{id}` | 200 | 51 | `qa-5a4a4027-e525-41c9-8a99-11c509a4f3bc` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-95161723-fb88-410b-9a32-8b3392f7cb79` |
| 7 | `GET /v1/conversations/{id}` | 200 | 19 | `qa-d7ec5d17-a617-47e6-9af4-1fa894f7cc4c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-760afd29-c310-4aed-beff-94bfd16311b1` |
| 9 | `POST /v1/auth/token` | 401 | 15 | `qa-30916165-3fb0-4297-b209-31c9e6bc522b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-03bb9c0d-2c8b-43bd-b025-7d5f24c5b719` |
| 11 | `POST /v1/auth/token` | 401 | 22 | `qa-6774cef4-67aa-4133-a7ad-dd5694d4df1b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fb333c59-ceea-442e-882c-96a81d8637ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb333c59-ceea-442e-882c-96a81d8637ff
Content-Type: application/json

--- request body ---
{"handle":"qa-3d540a39157b","displayName":"QA 3d540a39157b","password":"****","region":"in"}

--- response: 201 in 440 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb333c59-ceea-442e-882c-96a81d8637ff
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
Location: /v1/accounts/qa-3d540a39157b
X-Served-Region: in
Content-Length: 181

{"id":"acc_ba19780e-244c-4245-b5c2-d1daa35e12af","handle":"qa-3d540a39157b","displayName":"QA 3d540a39157b","region":"in","role":"user","createdAt":"2026-12-07T11:44:49.846398359Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f9e153be-e5ea-432b-ab17-6bcb0f0e4479

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9e153be-e5ea-432b-ab17-6bcb0f0e4479
Content-Type: application/json

--- request body ---
{"handle":"qa-807db489f514","displayName":"QA 807db489f514","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9e153be-e5ea-432b-ab17-6bcb0f0e4479
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-807db489f514
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f8116c93-e8b2-45a6-812f-168251346f86","handle":"qa-807db489f514","displayName":"QA 807db489f514","region":"eu","role":"user","createdAt":"2026-12-07T11:44:50.307862380Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cb31d2c1-b39b-4a06-acde-5f55b5c99f39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb31d2c1-b39b-4a06-acde-5f55b5c99f39
Content-Type: application/json

--- request body ---
{"handle":"qa-3d540a39157b","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb31d2c1-b39b-4a06-acde-5f55b5c99f39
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba19780e-244c-4245-b5c2-d1daa35e12af"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-eddb5b79-a68b-4122-a2e1-37edb964f857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eddb5b79-a68b-4122-a2e1-37edb964f857
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-807db489f514","subject":"Across regions","message":"Namaste"}

--- response: 201 in 77 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-eddb5b79-a68b-4122-a2e1-37edb964f857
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
Location: /v1/conversations/cnv_6c22196f-1468-4351-94f3-11890f125d1c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6c22196f-1468-4351-94f3-11890f125d1c","subject":"Across regions","status":"open","region":"eu","participants":["qa-3d540a39157b","qa-807db489f514"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:50.456591305Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_6c22196f-1468-4351-94f3-11890f125d1c
correlation: qa-5a4a4027-e525-41c9-8a99-11c509a4f3bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a4a4027-e525-41c9-8a99-11c509a4f3bc
Content-Type: application/json

--- response: 200 in 51 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a4a4027-e525-41c9-8a99-11c509a4f3bc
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

{"id":"cnv_6c22196f-1468-4351-94f3-11890f125d1c","subject":"Across regions","status":"open","region":"eu","participants":["qa-3d540a39157b","qa-807db489f514"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:50.456591305Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-95161723-fb88-410b-9a32-8b3392f7cb79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95161723-fb88-410b-9a32-8b3392f7cb79
Content-Type: application/json

--- request body ---
{"handle":"qa-807db489f514","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-95161723-fb88-410b-9a32-8b3392f7cb79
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f8116c93-e8b2-45a6-812f-168251346f86"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_6c22196f-1468-4351-94f3-11890f125d1c
correlation: qa-d7ec5d17-a617-47e6-9af4-1fa894f7cc4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7ec5d17-a617-47e6-9af4-1fa894f7cc4c
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7ec5d17-a617-47e6-9af4-1fa894f7cc4c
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

{"id":"cnv_6c22196f-1468-4351-94f3-11890f125d1c","subject":"Across regions","status":"open","region":"eu","participants":["qa-3d540a39157b","qa-807db489f514"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-07T11:44:50.456591305Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-760afd29-c310-4aed-beff-94bfd16311b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-760afd29-c310-4aed-beff-94bfd16311b1
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-760afd29-c310-4aed-beff-94bfd16311b1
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
correlation: qa-30916165-3fb0-4297-b209-31c9e6bc522b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30916165-3fb0-4297-b209-31c9e6bc522b
Content-Type: application/json

--- request body ---
{"handle":"qa-807db489f514","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30916165-3fb0-4297-b209-31c9e6bc522b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-30916165-3fb0-4297-b209-31c9e6bc522b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-03bb9c0d-2c8b-43bd-b025-7d5f24c5b719

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03bb9c0d-2c8b-43bd-b025-7d5f24c5b719
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-03bb9c0d-2c8b-43bd-b025-7d5f24c5b719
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
correlation: qa-6774cef4-67aa-4133-a7ad-dd5694d4df1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6774cef4-67aa-4133-a7ad-dd5694d4df1b
Content-Type: application/json

--- request body ---
{"handle":"qa-3d540a39157b","password":"****"}

--- response: 401 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6774cef4-67aa-4133-a7ad-dd5694d4df1b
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6774cef4-67aa-4133-a7ad-dd5694d4df1b"}
```
