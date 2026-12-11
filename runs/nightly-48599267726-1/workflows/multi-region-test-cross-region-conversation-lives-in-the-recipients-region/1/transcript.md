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
| 1 | `POST /v1/accounts` | 201 | 478 | `qa-a14d5c96-8d2a-4644-bde7-6776ff0d25f7` |
| 2 | `POST /v1/accounts` | 201 | 77 | `qa-54b3ff62-f952-408d-ac2e-3882de801a59` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-e1f3e038-7390-46ff-b6ff-1ebb56634caf` |
| 4 | `POST /v1/conversations` | 201 | 87 | `qa-7ddc5b6b-524f-49ff-b3e2-4ca5ec821c5a` |
| 5 | `GET /v1/conversations/{id}` | 200 | 29 | `qa-638aca94-f010-44a8-a60c-767136ed6404` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-a80b54a7-964d-4254-acee-0d554e5920d0` |
| 7 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-f14b3bc0-adc3-42f5-8d9d-c2ace98fe072` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-1c3f691a-8a89-45a2-8576-a3bbccb0b018` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-11bdff80-e9ed-4110-843f-3585fa15a401` |
| 10 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-592ba3d0-c006-4a68-9391-f16fef093b9d` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-aa926603-4077-436f-92ea-b42de65e1f22` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a14d5c96-8d2a-4644-bde7-6776ff0d25f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a14d5c96-8d2a-4644-bde7-6776ff0d25f7
Content-Type: application/json

--- request body ---
{"handle":"qa-0b9ccb866508","displayName":"QA 0b9ccb866508","password":"****","region":"in"}

--- response: 201 in 478 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a14d5c96-8d2a-4644-bde7-6776ff0d25f7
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
Location: /v1/accounts/qa-0b9ccb866508
X-Served-Region: in
Content-Length: 181

{"id":"acc_114a30a7-9563-4ef2-bfdb-bca6651e344d","handle":"qa-0b9ccb866508","displayName":"QA 0b9ccb866508","region":"in","role":"user","createdAt":"2026-12-10T16:58:16.489416978Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-54b3ff62-f952-408d-ac2e-3882de801a59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54b3ff62-f952-408d-ac2e-3882de801a59
Content-Type: application/json

--- request body ---
{"handle":"qa-d33eb144255f","displayName":"QA d33eb144255f","password":"****","region":"eu"}

--- response: 201 in 77 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-54b3ff62-f952-408d-ac2e-3882de801a59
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
Location: /v1/accounts/qa-d33eb144255f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4ae12726-907e-4886-84ff-74284fb95932","handle":"qa-d33eb144255f","displayName":"QA d33eb144255f","region":"eu","role":"user","createdAt":"2026-12-10T16:58:16.960611015Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1f3e038-7390-46ff-b6ff-1ebb56634caf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1f3e038-7390-46ff-b6ff-1ebb56634caf
Content-Type: application/json

--- request body ---
{"handle":"qa-0b9ccb866508","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1f3e038-7390-46ff-b6ff-1ebb56634caf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_114a30a7-9563-4ef2-bfdb-bca6651e344d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7ddc5b6b-524f-49ff-b3e2-4ca5ec821c5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ddc5b6b-524f-49ff-b3e2-4ca5ec821c5a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d33eb144255f","subject":"Across regions","message":"Namaste"}

--- response: 201 in 87 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ddc5b6b-524f-49ff-b3e2-4ca5ec821c5a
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
Location: /v1/conversations/cnv_be87e4f8-0b28-4bda-9ed9-7ae26b6f10e8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_be87e4f8-0b28-4bda-9ed9-7ae26b6f10e8","subject":"Across regions","status":"open","region":"eu","participants":["qa-0b9ccb866508","qa-d33eb144255f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:17.175912865Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_be87e4f8-0b28-4bda-9ed9-7ae26b6f10e8
correlation: qa-638aca94-f010-44a8-a60c-767136ed6404

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-638aca94-f010-44a8-a60c-767136ed6404
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-638aca94-f010-44a8-a60c-767136ed6404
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

{"id":"cnv_be87e4f8-0b28-4bda-9ed9-7ae26b6f10e8","subject":"Across regions","status":"open","region":"eu","participants":["qa-0b9ccb866508","qa-d33eb144255f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:17.175912865Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a80b54a7-964d-4254-acee-0d554e5920d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a80b54a7-964d-4254-acee-0d554e5920d0
Content-Type: application/json

--- request body ---
{"handle":"qa-d33eb144255f","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a80b54a7-964d-4254-acee-0d554e5920d0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4ae12726-907e-4886-84ff-74284fb95932"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_be87e4f8-0b28-4bda-9ed9-7ae26b6f10e8
correlation: qa-f14b3bc0-adc3-42f5-8d9d-c2ace98fe072

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f14b3bc0-adc3-42f5-8d9d-c2ace98fe072
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f14b3bc0-adc3-42f5-8d9d-c2ace98fe072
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

{"id":"cnv_be87e4f8-0b28-4bda-9ed9-7ae26b6f10e8","subject":"Across regions","status":"open","region":"eu","participants":["qa-0b9ccb866508","qa-d33eb144255f"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-10T16:58:17.175912865Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1c3f691a-8a89-45a2-8576-a3bbccb0b018

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c3f691a-8a89-45a2-8576-a3bbccb0b018
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1c3f691a-8a89-45a2-8576-a3bbccb0b018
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
correlation: qa-11bdff80-e9ed-4110-843f-3585fa15a401

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11bdff80-e9ed-4110-843f-3585fa15a401
Content-Type: application/json

--- request body ---
{"handle":"qa-d33eb144255f","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11bdff80-e9ed-4110-843f-3585fa15a401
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-11bdff80-e9ed-4110-843f-3585fa15a401"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-592ba3d0-c006-4a68-9391-f16fef093b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-592ba3d0-c006-4a68-9391-f16fef093b9d
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-592ba3d0-c006-4a68-9391-f16fef093b9d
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
correlation: qa-aa926603-4077-436f-92ea-b42de65e1f22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa926603-4077-436f-92ea-b42de65e1f22
Content-Type: application/json

--- request body ---
{"handle":"qa-0b9ccb866508","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa926603-4077-436f-92ea-b42de65e1f22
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aa926603-4077-436f-92ea-b42de65e1f22"}
```
