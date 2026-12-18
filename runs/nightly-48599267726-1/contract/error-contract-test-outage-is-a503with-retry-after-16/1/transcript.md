# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-ee1ad3e0-9d24-4a95-a488-67df1558f9f1` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-5723edb0-c1b0-475e-8b58-d08b1f9bb950` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-9020764f-27e7-4ee2-8ba3-93d13e2cb62e` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-4ab22398-3a47-4738-af28-38271fda46f2` |
| 5 | `GET /v1/admin/stats` | 503 | 6 | `qa-748cc197-325f-4810-bd4a-d0fde902f63e` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-1d3b166a-1525-4627-881f-aa30c1448859` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-d7d5ea55-d901-4047-b153-f770459bb8ad` |
| 8 | `POST /v1/auth/token` | 401 | 3 | `qa-f2e07112-79b6-4d5c-9ea7-0ae6de78e691` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-96f2ca94-a355-4f44-8b93-8f229c415c6d` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-91382774-cc15-4197-924c-2cab6d1c6fef` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ee1ad3e0-9d24-4a95-a488-67df1558f9f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee1ad3e0-9d24-4a95-a488-67df1558f9f1
Content-Type: application/json

--- request body ---
{"handle":"qa-3bacc796320f","displayName":"QA 3bacc796320f","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee1ad3e0-9d24-4a95-a488-67df1558f9f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Location: /v1/accounts/qa-3bacc796320f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0cbb0f54-f2db-463c-a508-87f3fae1838e","handle":"qa-3bacc796320f","displayName":"QA 3bacc796320f","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.014311790Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5723edb0-c1b0-475e-8b58-d08b1f9bb950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5723edb0-c1b0-475e-8b58-d08b1f9bb950
Content-Type: application/json

--- request body ---
{"handle":"qa-171714b070cc","displayName":"QA 171714b070cc","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5723edb0-c1b0-475e-8b58-d08b1f9bb950
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Location: /v1/accounts/qa-171714b070cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eaae8cff-d805-4050-bbf4-df2170d73e17","handle":"qa-171714b070cc","displayName":"QA 171714b070cc","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.051314063Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9020764f-27e7-4ee2-8ba3-93d13e2cb62e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9020764f-27e7-4ee2-8ba3-93d13e2cb62e
Content-Type: application/json

--- request body ---
{"handle":"qa-3bacc796320f","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9020764f-27e7-4ee2-8ba3-93d13e2cb62e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0cbb0f54-f2db-463c-a508-87f3fae1838e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4ab22398-3a47-4738-af28-38271fda46f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ab22398-3a47-4738-af28-38271fda46f2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-171714b070cc","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ab22398-3a47-4738-af28-38271fda46f2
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
Location: /v1/conversations/cnv_3056b634-77af-4d98-bcde-c21f65e40b41
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3056b634-77af-4d98-bcde-c21f65e40b41","subject":"Error contract","status":"open","region":"eu","participants":["qa-3bacc796320f","qa-171714b070cc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:23.099513606Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-748cc197-325f-4810-bd4a-d0fde902f63e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b53523cb-ba4d-4fa7-8b20-c2efe3aa53f5
X-Correlation-Id: qa-748cc197-325f-4810-bd4a-d0fde902f63e
Content-Type: application/json

--- response: 503 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-748cc197-325f-4810-bd4a-d0fde902f63e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-748cc197-325f-4810-bd4a-d0fde902f63e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1d3b166a-1525-4627-881f-aa30c1448859

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d3b166a-1525-4627-881f-aa30c1448859
Content-Type: application/json

--- request body ---
{"handle":"qa-171714b070cc","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d3b166a-1525-4627-881f-aa30c1448859
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eaae8cff-d805-4050-bbf4-df2170d73e17"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d7d5ea55-d901-4047-b153-f770459bb8ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7d5ea55-d901-4047-b153-f770459bb8ad
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d7d5ea55-d901-4047-b153-f770459bb8ad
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-f2e07112-79b6-4d5c-9ea7-0ae6de78e691

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2e07112-79b6-4d5c-9ea7-0ae6de78e691
Content-Type: application/json

--- request body ---
{"handle":"qa-171714b070cc","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2e07112-79b6-4d5c-9ea7-0ae6de78e691
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2e07112-79b6-4d5c-9ea7-0ae6de78e691"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-96f2ca94-a355-4f44-8b93-8f229c415c6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96f2ca94-a355-4f44-8b93-8f229c415c6d
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-96f2ca94-a355-4f44-8b93-8f229c415c6d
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-91382774-cc15-4197-924c-2cab6d1c6fef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91382774-cc15-4197-924c-2cab6d1c6fef
Content-Type: application/json

--- request body ---
{"handle":"qa-3bacc796320f","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91382774-cc15-4197-924c-2cab6d1c6fef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91382774-cc15-4197-924c-2cab6d1c6fef"}
```
