# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-bce15fde-dbaa-4469-9db8-4998f618787e` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-bfb0b22f-188c-4a60-a6b2-968b54f1d2c1` |
| 3 | `POST /v1/accounts` | 201 | 51 | `qa-8f828b7b-9bf7-4bc6-8053-88b2a41604f4` |
| 4 | `POST /v1/auth/token` | 200 | 33 | `qa-90743cb0-eef7-4ae9-95a4-3d34fce7b4bb` |
| 5 | `POST /v1/conversations` | 201 | 18 | `qa-e7561db2-a14c-4ddf-931d-56f83feb0476` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-7b4c4665-ca98-4d2f-b3bf-9501805f0e97` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 26 | `qa-c24ca331-dc80-4a43-9aa9-4ee9f91d637d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 56 | `qa-1cad5009-6177-4390-afa0-3681cfd9ecd3` |
| 9 | `POST /v1/auth/token` | 401 | 21 | `qa-d3a7c97b-5cae-47ed-be13-b888bc7eca01` |
| 10 | `POST /v1/auth/token` | 200 | 66 | `qa-92fc1a42-f99d-44e8-9980-caa4905f414b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 54 | `qa-35e4c496-4666-4080-87d7-0a17d8995245` |
| 12 | `POST /v1/auth/token` | 401 | 34 | `qa-3b865480-5ee8-4703-95b9-61d9038683e8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-0e398f77-e8b4-4da0-bbbd-07ea8ba2f2c3` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-ccf63bf2-4f73-4374-b607-55d5999ad020` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bce15fde-dbaa-4469-9db8-4998f618787e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bce15fde-dbaa-4469-9db8-4998f618787e
Content-Type: application/json

--- request body ---
{"handle":"qa-b00999cd826a","displayName":"QA b00999cd826a","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-bce15fde-dbaa-4469-9db8-4998f618787e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Location: /v1/accounts/qa-b00999cd826a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e703599-bcd1-48ab-abf9-cdaed663467c","handle":"qa-b00999cd826a","displayName":"QA b00999cd826a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.141063969Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bfb0b22f-188c-4a60-a6b2-968b54f1d2c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfb0b22f-188c-4a60-a6b2-968b54f1d2c1
Content-Type: application/json

--- request body ---
{"handle":"qa-ece822d8248a","displayName":"QA ece822d8248a","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfb0b22f-188c-4a60-a6b2-968b54f1d2c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Location: /v1/accounts/qa-ece822d8248a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fddf1e78-10c3-45bf-8d03-208e68088f75","handle":"qa-ece822d8248a","displayName":"QA ece822d8248a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.229592607Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-8f828b7b-9bf7-4bc6-8053-88b2a41604f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f828b7b-9bf7-4bc6-8053-88b2a41604f4
Content-Type: application/json

--- request body ---
{"handle":"qa-898b2705ec90","displayName":"QA 898b2705ec90","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f828b7b-9bf7-4bc6-8053-88b2a41604f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-898b2705ec90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c2d3c16d-0e2a-40fc-98d8-9a31850426a8","handle":"qa-898b2705ec90","displayName":"QA 898b2705ec90","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.311556660Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-90743cb0-eef7-4ae9-95a4-3d34fce7b4bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90743cb0-eef7-4ae9-95a4-3d34fce7b4bb
Content-Type: application/json

--- request body ---
{"handle":"qa-b00999cd826a","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-90743cb0-eef7-4ae9-95a4-3d34fce7b4bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e703599-bcd1-48ab-abf9-cdaed663467c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e7561db2-a14c-4ddf-931d-56f83feb0476

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7561db2-a14c-4ddf-931d-56f83feb0476
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ece822d8248a","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7561db2-a14c-4ddf-931d-56f83feb0476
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
Location: /v1/conversations/cnv_eb369254-1151-4b2d-b90a-6b4847634b6a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eb369254-1151-4b2d-b90a-6b4847634b6a","subject":"Error contract","status":"open","region":"eu","participants":["qa-b00999cd826a","qa-ece822d8248a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.405259266Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7b4c4665-ca98-4d2f-b3bf-9501805f0e97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b4c4665-ca98-4d2f-b3bf-9501805f0e97
Content-Type: application/json

--- request body ---
{"handle":"qa-898b2705ec90","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b4c4665-ca98-4d2f-b3bf-9501805f0e97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c2d3c16d-0e2a-40fc-98d8-9a31850426a8"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_eb369254-1151-4b2d-b90a-6b4847634b6a/read
correlation: qa-c24ca331-dc80-4a43-9aa9-4ee9f91d637d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c24ca331-dc80-4a43-9aa9-4ee9f91d637d
Content-Type: application/json

--- response: 403 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c24ca331-dc80-4a43-9aa9-4ee9f91d637d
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_eb369254-1151-4b2d-b90a-6b4847634b6a/read","correlationId":"qa-c24ca331-dc80-4a43-9aa9-4ee9f91d637d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1cad5009-6177-4390-afa0-3681cfd9ecd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cad5009-6177-4390-afa0-3681cfd9ecd3
Content-Type: application/json

--- response: 204 in 56 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1cad5009-6177-4390-afa0-3681cfd9ecd3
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
correlation: qa-d3a7c97b-5cae-47ed-be13-b888bc7eca01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3a7c97b-5cae-47ed-be13-b888bc7eca01
Content-Type: application/json

--- request body ---
{"handle":"qa-898b2705ec90","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3a7c97b-5cae-47ed-be13-b888bc7eca01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3a7c97b-5cae-47ed-be13-b888bc7eca01"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-92fc1a42-f99d-44e8-9980-caa4905f414b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92fc1a42-f99d-44e8-9980-caa4905f414b
Content-Type: application/json

--- request body ---
{"handle":"qa-ece822d8248a","password":"****"}

--- response: 200 in 66 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-92fc1a42-f99d-44e8-9980-caa4905f414b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fddf1e78-10c3-45bf-8d03-208e68088f75"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35e4c496-4666-4080-87d7-0a17d8995245

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35e4c496-4666-4080-87d7-0a17d8995245
Content-Type: application/json

--- response: 204 in 54 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35e4c496-4666-4080-87d7-0a17d8995245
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-3b865480-5ee8-4703-95b9-61d9038683e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b865480-5ee8-4703-95b9-61d9038683e8
Content-Type: application/json

--- request body ---
{"handle":"qa-ece822d8248a","password":"****"}

--- response: 401 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b865480-5ee8-4703-95b9-61d9038683e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b865480-5ee8-4703-95b9-61d9038683e8"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0e398f77-e8b4-4da0-bbbd-07ea8ba2f2c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e398f77-e8b4-4da0-bbbd-07ea8ba2f2c3
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0e398f77-e8b4-4da0-bbbd-07ea8ba2f2c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-ccf63bf2-4f73-4374-b607-55d5999ad020

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccf63bf2-4f73-4374-b607-55d5999ad020
Content-Type: application/json

--- request body ---
{"handle":"qa-b00999cd826a","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccf63bf2-4f73-4374-b607-55d5999ad020
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ccf63bf2-4f73-4374-b607-55d5999ad020"}
```
