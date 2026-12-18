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
| 1 | `POST /v1/accounts` | 201 | 498 | `qa-f97d4555-9951-4825-a944-a263308ebc28` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-96a27f63-9f0d-452f-8c8a-1c58ccf1dd4b` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-5e4e385f-1c8d-4bf0-8c14-07c445baae5b` |
| 4 | `POST /v1/conversations` | 201 | 109 | `qa-a7bd743f-1666-458b-9cf9-673129ad3f0e` |
| 5 | `GET /v1/conversations/{id}` | 200 | 35 | `qa-0ebdf8b3-4901-48d2-915d-462360a04f67` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-3823406e-769f-4b65-935e-1cd7bbc46c21` |
| 7 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-59a33819-443f-40be-b511-2a89bd17ae04` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-35ffcbfb-5cdc-46d1-aeb8-26eb1ccc9e44` |
| 9 | `POST /v1/auth/token` | 401 | 19 | `qa-6031ba0a-2ef6-4590-a554-185992029a2f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-9c12456a-b34a-4f40-9e55-a26db344887a` |
| 11 | `POST /v1/auth/token` | 401 | 19 | `qa-15ed4586-d933-426b-a9db-beee7bcae892` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f97d4555-9951-4825-a944-a263308ebc28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f97d4555-9951-4825-a944-a263308ebc28
Content-Type: application/json

--- request body ---
{"handle":"qa-9154744ef100","displayName":"QA 9154744ef100","password":"****","region":"in"}

--- response: 201 in 498 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f97d4555-9951-4825-a944-a263308ebc28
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
Location: /v1/accounts/qa-9154744ef100
X-Served-Region: in
Content-Length: 181

{"id":"acc_5fa0d0c0-421b-4df6-a031-b3f3b17ab221","handle":"qa-9154744ef100","displayName":"QA 9154744ef100","region":"in","role":"user","createdAt":"2026-12-11T18:22:15.502623889Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-96a27f63-9f0d-452f-8c8a-1c58ccf1dd4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96a27f63-9f0d-452f-8c8a-1c58ccf1dd4b
Content-Type: application/json

--- request body ---
{"handle":"qa-30e863e7ca3c","displayName":"QA 30e863e7ca3c","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-96a27f63-9f0d-452f-8c8a-1c58ccf1dd4b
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
Location: /v1/accounts/qa-30e863e7ca3c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1e658b95-ca54-4cd5-a400-4fc40f4409c6","handle":"qa-30e863e7ca3c","displayName":"QA 30e863e7ca3c","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.940971873Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5e4e385f-1c8d-4bf0-8c14-07c445baae5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e4e385f-1c8d-4bf0-8c14-07c445baae5b
Content-Type: application/json

--- request body ---
{"handle":"qa-9154744ef100","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e4e385f-1c8d-4bf0-8c14-07c445baae5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5fa0d0c0-421b-4df6-a031-b3f3b17ab221"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a7bd743f-1666-458b-9cf9-673129ad3f0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7bd743f-1666-458b-9cf9-673129ad3f0e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-30e863e7ca3c","subject":"Across regions","message":"Namaste"}

--- response: 201 in 109 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7bd743f-1666-458b-9cf9-673129ad3f0e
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
Location: /v1/conversations/cnv_0517680c-5d29-410b-b17f-cac5d7a0cc51
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0517680c-5d29-410b-b17f-cac5d7a0cc51","subject":"Across regions","status":"open","region":"eu","participants":["qa-9154744ef100","qa-30e863e7ca3c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.133936369Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_0517680c-5d29-410b-b17f-cac5d7a0cc51
correlation: qa-0ebdf8b3-4901-48d2-915d-462360a04f67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ebdf8b3-4901-48d2-915d-462360a04f67
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ebdf8b3-4901-48d2-915d-462360a04f67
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

{"id":"cnv_0517680c-5d29-410b-b17f-cac5d7a0cc51","subject":"Across regions","status":"open","region":"eu","participants":["qa-9154744ef100","qa-30e863e7ca3c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.133936369Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3823406e-769f-4b65-935e-1cd7bbc46c21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3823406e-769f-4b65-935e-1cd7bbc46c21
Content-Type: application/json

--- request body ---
{"handle":"qa-30e863e7ca3c","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3823406e-769f-4b65-935e-1cd7bbc46c21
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1e658b95-ca54-4cd5-a400-4fc40f4409c6"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_0517680c-5d29-410b-b17f-cac5d7a0cc51
correlation: qa-59a33819-443f-40be-b511-2a89bd17ae04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59a33819-443f-40be-b511-2a89bd17ae04
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-59a33819-443f-40be-b511-2a89bd17ae04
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

{"id":"cnv_0517680c-5d29-410b-b17f-cac5d7a0cc51","subject":"Across regions","status":"open","region":"eu","participants":["qa-9154744ef100","qa-30e863e7ca3c"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-11T18:22:16.133936369Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35ffcbfb-5cdc-46d1-aeb8-26eb1ccc9e44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35ffcbfb-5cdc-46d1-aeb8-26eb1ccc9e44
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35ffcbfb-5cdc-46d1-aeb8-26eb1ccc9e44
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
correlation: qa-6031ba0a-2ef6-4590-a554-185992029a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6031ba0a-2ef6-4590-a554-185992029a2f
Content-Type: application/json

--- request body ---
{"handle":"qa-30e863e7ca3c","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6031ba0a-2ef6-4590-a554-185992029a2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6031ba0a-2ef6-4590-a554-185992029a2f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9c12456a-b34a-4f40-9e55-a26db344887a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c12456a-b34a-4f40-9e55-a26db344887a
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9c12456a-b34a-4f40-9e55-a26db344887a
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
correlation: qa-15ed4586-d933-426b-a9db-beee7bcae892

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15ed4586-d933-426b-a9db-beee7bcae892
Content-Type: application/json

--- request body ---
{"handle":"qa-9154744ef100","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15ed4586-d933-426b-a9db-beee7bcae892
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15ed4586-d933-426b-a9db-beee7bcae892"}
```
