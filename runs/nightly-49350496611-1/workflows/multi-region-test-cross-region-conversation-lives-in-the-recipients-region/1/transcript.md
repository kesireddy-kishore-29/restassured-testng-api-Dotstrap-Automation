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
| 1 | `POST /v1/accounts` | 201 | 427 | `qa-36b78a53-dfbe-4320-ae55-c0eee91b7656` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-2e43358f-d836-4656-8b55-c5cc9dcbe895` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-2a650005-8cc6-401b-997d-22f7baed5485` |
| 4 | `POST /v1/conversations` | 201 | 80 | `qa-ebc585a2-a7a5-478b-af01-bc9eb0a86f32` |
| 5 | `GET /v1/conversations/{id}` | 200 | 22 | `qa-21d3a517-8d61-47ae-afaa-24e87b46910d` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-4b3e5d53-dfba-461b-bd4a-87f6fb627b59` |
| 7 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-93e4b761-f133-45f8-9f61-e1ec4a0690a9` |
| 8 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-68389076-7dd9-4a9e-8f1d-e5c46d31236b` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-0fc3034c-44ff-4109-9f0c-453befb7e2ae` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a78a8a3b-6907-49a8-a75b-f7c10ebfd5d5` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-bfb76544-1d2b-4926-a941-a5d83292f014` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-36b78a53-dfbe-4320-ae55-c0eee91b7656

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36b78a53-dfbe-4320-ae55-c0eee91b7656
Content-Type: application/json

--- request body ---
{"handle":"qa-8e04d74f7c67","displayName":"QA 8e04d74f7c67","password":"****","region":"in"}

--- response: 201 in 427 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-36b78a53-dfbe-4320-ae55-c0eee91b7656
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-8e04d74f7c67
X-Served-Region: in
Content-Length: 181

{"id":"acc_3c3d0439-f18e-4d8e-b894-4d7d35b09d48","handle":"qa-8e04d74f7c67","displayName":"QA 8e04d74f7c67","region":"in","role":"user","createdAt":"2026-12-14T17:40:26.966237178Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2e43358f-d836-4656-8b55-c5cc9dcbe895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e43358f-d836-4656-8b55-c5cc9dcbe895
Content-Type: application/json

--- request body ---
{"handle":"qa-b6313e30a121","displayName":"QA b6313e30a121","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e43358f-d836-4656-8b55-c5cc9dcbe895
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
Location: /v1/accounts/qa-b6313e30a121
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b91b9be-dac2-4e36-9667-a0be6d4e9f18","handle":"qa-b6313e30a121","displayName":"QA b6313e30a121","region":"eu","role":"user","createdAt":"2026-12-14T17:40:27.340846090Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2a650005-8cc6-401b-997d-22f7baed5485

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a650005-8cc6-401b-997d-22f7baed5485
Content-Type: application/json

--- request body ---
{"handle":"qa-8e04d74f7c67","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a650005-8cc6-401b-997d-22f7baed5485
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c3d0439-f18e-4d8e-b894-4d7d35b09d48"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ebc585a2-a7a5-478b-af01-bc9eb0a86f32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebc585a2-a7a5-478b-af01-bc9eb0a86f32
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b6313e30a121","subject":"Across regions","message":"Namaste"}

--- response: 201 in 80 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebc585a2-a7a5-478b-af01-bc9eb0a86f32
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
Location: /v1/conversations/cnv_de4a0704-4645-41d7-b2c0-1f28f3aa92d7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_de4a0704-4645-41d7-b2c0-1f28f3aa92d7","subject":"Across regions","status":"open","region":"eu","participants":["qa-8e04d74f7c67","qa-b6313e30a121"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:27.461663249Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_de4a0704-4645-41d7-b2c0-1f28f3aa92d7
correlation: qa-21d3a517-8d61-47ae-afaa-24e87b46910d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21d3a517-8d61-47ae-afaa-24e87b46910d
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-21d3a517-8d61-47ae-afaa-24e87b46910d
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

{"id":"cnv_de4a0704-4645-41d7-b2c0-1f28f3aa92d7","subject":"Across regions","status":"open","region":"eu","participants":["qa-8e04d74f7c67","qa-b6313e30a121"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:27.461663249Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4b3e5d53-dfba-461b-bd4a-87f6fb627b59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b3e5d53-dfba-461b-bd4a-87f6fb627b59
Content-Type: application/json

--- request body ---
{"handle":"qa-b6313e30a121","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b3e5d53-dfba-461b-bd4a-87f6fb627b59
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b91b9be-dac2-4e36-9667-a0be6d4e9f18"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_de4a0704-4645-41d7-b2c0-1f28f3aa92d7
correlation: qa-93e4b761-f133-45f8-9f61-e1ec4a0690a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93e4b761-f133-45f8-9f61-e1ec4a0690a9
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-93e4b761-f133-45f8-9f61-e1ec4a0690a9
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

{"id":"cnv_de4a0704-4645-41d7-b2c0-1f28f3aa92d7","subject":"Across regions","status":"open","region":"eu","participants":["qa-8e04d74f7c67","qa-b6313e30a121"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-14T17:40:27.461663249Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-68389076-7dd9-4a9e-8f1d-e5c46d31236b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68389076-7dd9-4a9e-8f1d-e5c46d31236b
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-68389076-7dd9-4a9e-8f1d-e5c46d31236b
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
correlation: qa-0fc3034c-44ff-4109-9f0c-453befb7e2ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fc3034c-44ff-4109-9f0c-453befb7e2ae
Content-Type: application/json

--- request body ---
{"handle":"qa-b6313e30a121","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fc3034c-44ff-4109-9f0c-453befb7e2ae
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0fc3034c-44ff-4109-9f0c-453befb7e2ae"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a78a8a3b-6907-49a8-a75b-f7c10ebfd5d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a78a8a3b-6907-49a8-a75b-f7c10ebfd5d5
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a78a8a3b-6907-49a8-a75b-f7c10ebfd5d5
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
correlation: qa-bfb76544-1d2b-4926-a941-a5d83292f014

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfb76544-1d2b-4926-a941-a5d83292f014
Content-Type: application/json

--- request body ---
{"handle":"qa-8e04d74f7c67","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfb76544-1d2b-4926-a941-a5d83292f014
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bfb76544-1d2b-4926-a941-a5d83292f014"}
```
