# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 498 | `qa-9e405864-5936-46f4-9266-64b934d6baf9` |
| 2 | `POST /v1/accounts` | 201 | 73 | `qa-d91e5837-85a7-4535-8b47-efcacdcd5658` |
| 3 | `POST /v1/accounts` | 201 | 29 | `qa-ce14270e-843d-42d3-9322-b96df849d00a` |
| 4 | `POST /v1/auth/token` | 200 | 44 | `qa-2ad55021-6414-4e18-b5e4-c79ca6052482` |
| 5 | `POST /v1/conversations` | 201 | 21 | `qa-c1001f23-9d07-4e40-9555-30211774138e` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-8aa09827-738e-4b5b-b0ff-d983597dc830` |
| 7 | `GET /v1/conversations/{id}` | 403 | 26 | `qa-2e8ccf6a-b237-4e16-9fa5-14701605ce9c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-0423aaf6-d65b-4751-af92-fc5a20273331` |
| 9 | `POST /v1/auth/token` | 401 | 25 | `qa-f30376d8-56e2-4367-8aa3-81260dba62ef` |
| 10 | `POST /v1/auth/token` | 200 | 56 | `qa-afa3579a-6399-4e18-8a79-20926edea3f2` |
| 11 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-25189a1f-1237-4910-aaa9-16fbfc9183a9` |
| 12 | `POST /v1/auth/token` | 401 | 16 | `qa-f4c96ac1-eb79-4437-98d8-353ab603868b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-cefae6cc-8df1-42be-8d2d-24bfbbc74b8b` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-25edebb3-86c9-430e-a3c5-cccb5ba46cc4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e405864-5936-46f4-9266-64b934d6baf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e405864-5936-46f4-9266-64b934d6baf9
Content-Type: application/json

--- request body ---
{"handle":"qa-079834e7f504","displayName":"QA 079834e7f504","password":"****","region":"eu"}

--- response: 201 in 498 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e405864-5936-46f4-9266-64b934d6baf9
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
Location: /v1/accounts/qa-079834e7f504
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fdae0797-d1ce-486d-ab6c-7f35248d486e","handle":"qa-079834e7f504","displayName":"QA 079834e7f504","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.117532155Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d91e5837-85a7-4535-8b47-efcacdcd5658

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d91e5837-85a7-4535-8b47-efcacdcd5658
Content-Type: application/json

--- request body ---
{"handle":"qa-59e2e260e359","displayName":"QA 59e2e260e359","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d91e5837-85a7-4535-8b47-efcacdcd5658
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
Location: /v1/accounts/qa-59e2e260e359
X-Served-Region: eu
Content-Length: 181

{"id":"acc_92948d81-0993-4fb5-bdf8-456067553eb6","handle":"qa-59e2e260e359","displayName":"QA 59e2e260e359","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.678985340Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-ce14270e-843d-42d3-9322-b96df849d00a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce14270e-843d-42d3-9322-b96df849d00a
Content-Type: application/json

--- request body ---
{"handle":"qa-7b176731472e","displayName":"QA 7b176731472e","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce14270e-843d-42d3-9322-b96df849d00a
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
Location: /v1/accounts/qa-7b176731472e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a658ff3b-3717-458e-9a11-489e3fd0f668","handle":"qa-7b176731472e","displayName":"QA 7b176731472e","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.743275462Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-2ad55021-6414-4e18-b5e4-c79ca6052482

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ad55021-6414-4e18-b5e4-c79ca6052482
Content-Type: application/json

--- request body ---
{"handle":"qa-079834e7f504","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ad55021-6414-4e18-b5e4-c79ca6052482
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fdae0797-d1ce-486d-ab6c-7f35248d486e"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c1001f23-9d07-4e40-9555-30211774138e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1001f23-9d07-4e40-9555-30211774138e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-59e2e260e359","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1001f23-9d07-4e40-9555-30211774138e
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
Location: /v1/conversations/cnv_16597f3a-2390-4c12-bf25-bee7822c17a2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_16597f3a-2390-4c12-bf25-bee7822c17a2","subject":"Error contract","status":"open","region":"eu","participants":["qa-079834e7f504","qa-59e2e260e359"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.878914652Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8aa09827-738e-4b5b-b0ff-d983597dc830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aa09827-738e-4b5b-b0ff-d983597dc830
Content-Type: application/json

--- request body ---
{"handle":"qa-7b176731472e","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8aa09827-738e-4b5b-b0ff-d983597dc830
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a658ff3b-3717-458e-9a11-489e3fd0f668"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_16597f3a-2390-4c12-bf25-bee7822c17a2
correlation: qa-2e8ccf6a-b237-4e16-9fa5-14701605ce9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e8ccf6a-b237-4e16-9fa5-14701605ce9c
Content-Type: application/json

--- response: 403 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e8ccf6a-b237-4e16-9fa5-14701605ce9c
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_16597f3a-2390-4c12-bf25-bee7822c17a2","correlationId":"qa-2e8ccf6a-b237-4e16-9fa5-14701605ce9c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0423aaf6-d65b-4751-af92-fc5a20273331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0423aaf6-d65b-4751-af92-fc5a20273331
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0423aaf6-d65b-4751-af92-fc5a20273331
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
correlation: qa-f30376d8-56e2-4367-8aa3-81260dba62ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f30376d8-56e2-4367-8aa3-81260dba62ef
Content-Type: application/json

--- request body ---
{"handle":"qa-7b176731472e","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f30376d8-56e2-4367-8aa3-81260dba62ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f30376d8-56e2-4367-8aa3-81260dba62ef"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-afa3579a-6399-4e18-8a79-20926edea3f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afa3579a-6399-4e18-8a79-20926edea3f2
Content-Type: application/json

--- request body ---
{"handle":"qa-59e2e260e359","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-afa3579a-6399-4e18-8a79-20926edea3f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_92948d81-0993-4fb5-bdf8-456067553eb6"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25189a1f-1237-4910-aaa9-16fbfc9183a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25189a1f-1237-4910-aaa9-16fbfc9183a9
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25189a1f-1237-4910-aaa9-16fbfc9183a9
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
correlation: qa-f4c96ac1-eb79-4437-98d8-353ab603868b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4c96ac1-eb79-4437-98d8-353ab603868b
Content-Type: application/json

--- request body ---
{"handle":"qa-59e2e260e359","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4c96ac1-eb79-4437-98d8-353ab603868b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4c96ac1-eb79-4437-98d8-353ab603868b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cefae6cc-8df1-42be-8d2d-24bfbbc74b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cefae6cc-8df1-42be-8d2d-24bfbbc74b8b
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cefae6cc-8df1-42be-8d2d-24bfbbc74b8b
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
correlation: qa-25edebb3-86c9-430e-a3c5-cccb5ba46cc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25edebb3-86c9-430e-a3c5-cccb5ba46cc4
Content-Type: application/json

--- request body ---
{"handle":"qa-079834e7f504","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25edebb3-86c9-430e-a3c5-cccb5ba46cc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25edebb3-86c9-430e-a3c5-cccb5ba46cc4"}
```
