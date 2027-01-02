# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-df9f5519-713f-4d58-aa9d-841e9f435439` |
| 2 | `POST /v1/accounts` | 201 | 67 | `qa-78563da0-ac56-4ce0-ba96-df28de117dff` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-af5c24f0-5f19-43c7-a30d-a6ebc74fc3be` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-d47ad8a3-e256-48f2-9099-22d9ebeed6c3` |
| 5 | `GET /v1/credits/balance` | 503 | 26 | `qa-f4d75d69-94a9-41a8-a759-72ee37b4f258` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-a4300c4d-893d-43c4-9dbc-a04d840f8b4d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-b95ba8a8-7360-4089-b549-e6a89a71d99b` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-8bd70415-afa2-4842-ac8b-82ecbf829f80` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-cbbf4458-c5e1-4850-91ee-3eed335a83bb` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-a8934d5a-68b6-4c02-9c03-7be3450c07a6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-df9f5519-713f-4d58-aa9d-841e9f435439

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df9f5519-713f-4d58-aa9d-841e9f435439
Content-Type: application/json

--- request body ---
{"handle":"qa-1737d550adb1","displayName":"QA 1737d550adb1","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-df9f5519-713f-4d58-aa9d-841e9f435439
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Location: /v1/accounts/qa-1737d550adb1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d046624-114b-4108-8dd0-e1505aa0bc07","handle":"qa-1737d550adb1","displayName":"QA 1737d550adb1","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.770524509Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-78563da0-ac56-4ce0-ba96-df28de117dff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78563da0-ac56-4ce0-ba96-df28de117dff
Content-Type: application/json

--- request body ---
{"handle":"qa-c9dad7d013b1","displayName":"QA c9dad7d013b1","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-78563da0-ac56-4ce0-ba96-df28de117dff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Location: /v1/accounts/qa-c9dad7d013b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_412d1601-0afe-473a-8097-75fcff0f5e45","handle":"qa-c9dad7d013b1","displayName":"QA c9dad7d013b1","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.831784503Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af5c24f0-5f19-43c7-a30d-a6ebc74fc3be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af5c24f0-5f19-43c7-a30d-a6ebc74fc3be
Content-Type: application/json

--- request body ---
{"handle":"qa-1737d550adb1","password":"****"}

--- response: 200 in 41 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-af5c24f0-5f19-43c7-a30d-a6ebc74fc3be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d046624-114b-4108-8dd0-e1505aa0bc07"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d47ad8a3-e256-48f2-9099-22d9ebeed6c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d47ad8a3-e256-48f2-9099-22d9ebeed6c3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c9dad7d013b1","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d47ad8a3-e256-48f2-9099-22d9ebeed6c3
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
Location: /v1/conversations/cnv_797e223c-11b4-411e-94ee-7ea849bd6185
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_797e223c-11b4-411e-94ee-7ea849bd6185","subject":"Error contract","status":"open","region":"eu","participants":["qa-1737d550adb1","qa-c9dad7d013b1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.954142051Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f4d75d69-94a9-41a8-a759-72ee37b4f258

--- request headers ---
Accept: application/json
X-Fault-Key: 35f3a7bc-ff18-4a6b-bd60-31c55c9a8622
X-Fault: unavailable-once
X-Correlation-Id: qa-f4d75d69-94a9-41a8-a759-72ee37b4f258
Content-Type: application/json

--- response: 503 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4d75d69-94a9-41a8-a759-72ee37b4f258
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-f4d75d69-94a9-41a8-a759-72ee37b4f258"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a4300c4d-893d-43c4-9dbc-a04d840f8b4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4300c4d-893d-43c4-9dbc-a04d840f8b4d
Content-Type: application/json

--- request body ---
{"handle":"qa-c9dad7d013b1","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4300c4d-893d-43c4-9dbc-a04d840f8b4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_412d1601-0afe-473a-8097-75fcff0f5e45"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b95ba8a8-7360-4089-b549-e6a89a71d99b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b95ba8a8-7360-4089-b549-e6a89a71d99b
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b95ba8a8-7360-4089-b549-e6a89a71d99b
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
correlation: qa-8bd70415-afa2-4842-ac8b-82ecbf829f80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bd70415-afa2-4842-ac8b-82ecbf829f80
Content-Type: application/json

--- request body ---
{"handle":"qa-c9dad7d013b1","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bd70415-afa2-4842-ac8b-82ecbf829f80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8bd70415-afa2-4842-ac8b-82ecbf829f80"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cbbf4458-c5e1-4850-91ee-3eed335a83bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbbf4458-c5e1-4850-91ee-3eed335a83bb
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cbbf4458-c5e1-4850-91ee-3eed335a83bb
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
correlation: qa-a8934d5a-68b6-4c02-9c03-7be3450c07a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8934d5a-68b6-4c02-9c03-7be3450c07a6
Content-Type: application/json

--- request body ---
{"handle":"qa-1737d550adb1","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8934d5a-68b6-4c02-9c03-7be3450c07a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8934d5a-68b6-4c02-9c03-7be3450c07a6"}
```
