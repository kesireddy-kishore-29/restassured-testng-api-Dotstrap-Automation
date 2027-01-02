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
| 1 | `POST /v1/accounts` | 201 | 340 | `qa-8504a551-4d4c-47dd-ae9a-c96f40eb6ddd` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-2f962fbc-6453-4489-9e13-edbedbdacf88` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-a7e5d0aa-f045-49dd-a61c-daa16e920aab` |
| 4 | `POST /v1/conversations` | 201 | 61 | `qa-3d97f29b-0cf7-42f0-8be7-0d2c20f38704` |
| 5 | `GET /v1/conversations/{id}` | 200 | 35 | `qa-0a6be028-eb82-476f-8c3a-fbe118b3f283` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-5e30e99a-7add-4706-b77e-2fd256743bd6` |
| 7 | `GET /v1/conversations/{id}` | 200 | 5 | `qa-381d0134-a7ac-4bf2-b11a-79441fe0ca1e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-f6d8935a-5dec-4b1d-b8fc-d3bead483508` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-d0834880-7266-4869-96a8-508c2672f9f6` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-7c96a038-ab8a-4214-bc54-73be77503620` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-266dc661-85ec-417d-8f45-9a9f3771c131` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8504a551-4d4c-47dd-ae9a-c96f40eb6ddd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8504a551-4d4c-47dd-ae9a-c96f40eb6ddd
Content-Type: application/json

--- request body ---
{"handle":"qa-df0e0e33c122","displayName":"QA df0e0e33c122","password":"****","region":"in"}

--- response: 201 in 340 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8504a551-4d4c-47dd-ae9a-c96f40eb6ddd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-df0e0e33c122
X-Served-Region: in
Content-Length: 181

{"id":"acc_933485db-adeb-40a4-b4f3-a431b824bfb8","handle":"qa-df0e0e33c122","displayName":"QA df0e0e33c122","region":"in","role":"user","createdAt":"2026-12-28T09:57:14.563473690Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2f962fbc-6453-4489-9e13-edbedbdacf88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f962fbc-6453-4489-9e13-edbedbdacf88
Content-Type: application/json

--- request body ---
{"handle":"qa-a12f6392eebf","displayName":"QA a12f6392eebf","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f962fbc-6453-4489-9e13-edbedbdacf88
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
Location: /v1/accounts/qa-a12f6392eebf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7c53f499-7cc0-42a5-a853-ef024ecf5b36","handle":"qa-a12f6392eebf","displayName":"QA a12f6392eebf","region":"eu","role":"user","createdAt":"2026-12-28T09:57:14.884087474Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a7e5d0aa-f045-49dd-a61c-daa16e920aab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7e5d0aa-f045-49dd-a61c-daa16e920aab
Content-Type: application/json

--- request body ---
{"handle":"qa-df0e0e33c122","password":"****"}

--- response: 200 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7e5d0aa-f045-49dd-a61c-daa16e920aab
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_933485db-adeb-40a4-b4f3-a431b824bfb8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3d97f29b-0cf7-42f0-8be7-0d2c20f38704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d97f29b-0cf7-42f0-8be7-0d2c20f38704
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a12f6392eebf","subject":"Across regions","message":"Namaste"}

--- response: 201 in 61 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d97f29b-0cf7-42f0-8be7-0d2c20f38704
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
Location: /v1/conversations/cnv_eb5f18a1-7428-44fc-ba30-fe943a34045b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eb5f18a1-7428-44fc-ba30-fe943a34045b","subject":"Across regions","status":"open","region":"eu","participants":["qa-df0e0e33c122","qa-a12f6392eebf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:15.065046749Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_eb5f18a1-7428-44fc-ba30-fe943a34045b
correlation: qa-0a6be028-eb82-476f-8c3a-fbe118b3f283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a6be028-eb82-476f-8c3a-fbe118b3f283
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a6be028-eb82-476f-8c3a-fbe118b3f283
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

{"id":"cnv_eb5f18a1-7428-44fc-ba30-fe943a34045b","subject":"Across regions","status":"open","region":"eu","participants":["qa-df0e0e33c122","qa-a12f6392eebf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:15.065046749Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5e30e99a-7add-4706-b77e-2fd256743bd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e30e99a-7add-4706-b77e-2fd256743bd6
Content-Type: application/json

--- request body ---
{"handle":"qa-a12f6392eebf","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e30e99a-7add-4706-b77e-2fd256743bd6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c53f499-7cc0-42a5-a853-ef024ecf5b36"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_eb5f18a1-7428-44fc-ba30-fe943a34045b
correlation: qa-381d0134-a7ac-4bf2-b11a-79441fe0ca1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-381d0134-a7ac-4bf2-b11a-79441fe0ca1e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-381d0134-a7ac-4bf2-b11a-79441fe0ca1e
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

{"id":"cnv_eb5f18a1-7428-44fc-ba30-fe943a34045b","subject":"Across regions","status":"open","region":"eu","participants":["qa-df0e0e33c122","qa-a12f6392eebf"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-28T09:57:15.065046749Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6d8935a-5dec-4b1d-b8fc-d3bead483508

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6d8935a-5dec-4b1d-b8fc-d3bead483508
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6d8935a-5dec-4b1d-b8fc-d3bead483508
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
correlation: qa-d0834880-7266-4869-96a8-508c2672f9f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0834880-7266-4869-96a8-508c2672f9f6
Content-Type: application/json

--- request body ---
{"handle":"qa-a12f6392eebf","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0834880-7266-4869-96a8-508c2672f9f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0834880-7266-4869-96a8-508c2672f9f6"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7c96a038-ab8a-4214-bc54-73be77503620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c96a038-ab8a-4214-bc54-73be77503620
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7c96a038-ab8a-4214-bc54-73be77503620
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
correlation: qa-266dc661-85ec-417d-8f45-9a9f3771c131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-266dc661-85ec-417d-8f45-9a9f3771c131
Content-Type: application/json

--- request body ---
{"handle":"qa-df0e0e33c122","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-266dc661-85ec-417d-8f45-9a9f3771c131
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-266dc661-85ec-417d-8f45-9a9f3771c131"}
```
