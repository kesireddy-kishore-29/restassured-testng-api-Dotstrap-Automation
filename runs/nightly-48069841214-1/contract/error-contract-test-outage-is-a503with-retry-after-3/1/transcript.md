# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-254f2ccf-3bb0-4029-985a-5c5553ec67d5` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-f49e27b8-2bba-4e1c-88a9-1842dccf2dd9` |
| 3 | `POST /v1/auth/token` | 200 | 76 | `qa-06f3c673-4bdf-4757-b6eb-9e1cdc5f143b` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-409c7055-4fef-44e3-bd43-ddbd26dc8ba3` |
| 5 | `PATCH /v1/accounts/me` | 503 | 8 | `qa-a6a835bd-c1dc-476b-8861-86dd672d764e` |
| 6 | `POST /v1/auth/token` | 200 | 67 | `qa-adc3a6b0-ada0-4a64-9077-0c123fcb3ddc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 53 | `qa-ed45ea38-feac-4e84-babc-0843801269aa` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-a9ba2357-6117-4384-8caf-c958fc2fd501` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-302c3068-79fd-42de-8cc0-905f62ac7bc6` |
| 10 | `POST /v1/auth/token` | 401 | 45 | `qa-56f11fd0-c06f-4c2d-8742-f1f62aa425d0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-254f2ccf-3bb0-4029-985a-5c5553ec67d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-254f2ccf-3bb0-4029-985a-5c5553ec67d5
Content-Type: application/json

--- request body ---
{"handle":"qa-1c3c3cd6a822","displayName":"QA 1c3c3cd6a822","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-254f2ccf-3bb0-4029-985a-5c5553ec67d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-1c3c3cd6a822
X-Served-Region: eu
Content-Length: 181

{"id":"acc_009ecedb-7047-4576-9eb7-46d106763d3b","handle":"qa-1c3c3cd6a822","displayName":"QA 1c3c3cd6a822","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.736390127Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f49e27b8-2bba-4e1c-88a9-1842dccf2dd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f49e27b8-2bba-4e1c-88a9-1842dccf2dd9
Content-Type: application/json

--- request body ---
{"handle":"qa-5447b436272b","displayName":"QA 5447b436272b","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f49e27b8-2bba-4e1c-88a9-1842dccf2dd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Location: /v1/accounts/qa-5447b436272b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8e617c66-a665-4ee7-b31f-9e5253b1fe71","handle":"qa-5447b436272b","displayName":"QA 5447b436272b","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.806418526Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-06f3c673-4bdf-4757-b6eb-9e1cdc5f143b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06f3c673-4bdf-4757-b6eb-9e1cdc5f143b
Content-Type: application/json

--- request body ---
{"handle":"qa-1c3c3cd6a822","password":"****"}

--- response: 200 in 76 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-06f3c673-4bdf-4757-b6eb-9e1cdc5f143b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_009ecedb-7047-4576-9eb7-46d106763d3b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-409c7055-4fef-44e3-bd43-ddbd26dc8ba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-409c7055-4fef-44e3-bd43-ddbd26dc8ba3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5447b436272b","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-409c7055-4fef-44e3-bd43-ddbd26dc8ba3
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
Location: /v1/conversations/cnv_3f21089f-cef3-44ce-9037-49707430a52e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3f21089f-cef3-44ce-9037-49707430a52e","subject":"Error contract","status":"open","region":"eu","participants":["qa-1c3c3cd6a822","qa-5447b436272b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.954599274Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-a6a835bd-c1dc-476b-8861-86dd672d764e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 3240c685-f8ac-4645-ba1f-1e24592e80de
X-Correlation-Id: qa-a6a835bd-c1dc-476b-8861-86dd672d764e
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6a835bd-c1dc-476b-8861-86dd672d764e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-a6a835bd-c1dc-476b-8861-86dd672d764e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-adc3a6b0-ada0-4a64-9077-0c123fcb3ddc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adc3a6b0-ada0-4a64-9077-0c123fcb3ddc
Content-Type: application/json

--- request body ---
{"handle":"qa-5447b436272b","password":"****"}

--- response: 200 in 67 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-adc3a6b0-ada0-4a64-9077-0c123fcb3ddc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8e617c66-a665-4ee7-b31f-9e5253b1fe71"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed45ea38-feac-4e84-babc-0843801269aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed45ea38-feac-4e84-babc-0843801269aa
Content-Type: application/json

--- response: 204 in 53 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed45ea38-feac-4e84-babc-0843801269aa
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
correlation: qa-a9ba2357-6117-4384-8caf-c958fc2fd501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9ba2357-6117-4384-8caf-c958fc2fd501
Content-Type: application/json

--- request body ---
{"handle":"qa-5447b436272b","password":"****"}

--- response: 401 in 38 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9ba2357-6117-4384-8caf-c958fc2fd501
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a9ba2357-6117-4384-8caf-c958fc2fd501"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-302c3068-79fd-42de-8cc0-905f62ac7bc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-302c3068-79fd-42de-8cc0-905f62ac7bc6
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-302c3068-79fd-42de-8cc0-905f62ac7bc6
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-56f11fd0-c06f-4c2d-8742-f1f62aa425d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56f11fd0-c06f-4c2d-8742-f1f62aa425d0
Content-Type: application/json

--- request body ---
{"handle":"qa-1c3c3cd6a822","password":"****"}

--- response: 401 in 45 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56f11fd0-c06f-4c2d-8742-f1f62aa425d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-56f11fd0-c06f-4c2d-8742-f1f62aa425d0"}
```
