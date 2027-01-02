# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 94 | `qa-5d23193d-5e99-4586-84c2-3e8ab2c6e582` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-5edfc143-f998-4ec4-a9e9-a1679024e7a4` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-9b9fcd20-e028-4bc1-9c85-42f17759af17` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-638e9d50-fbcf-4c93-9513-b05bc05d0e20` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 37 | `qa-d7d74371-65df-43ab-a25d-f9a825db2315` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-f37cbc1e-4972-4730-bd9d-4229b7f058e7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-d9e324f1-0fc0-4309-9644-aae76ee2f068` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-984ef1c2-4160-4154-87f4-bda601429ec3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-0a5dff5b-95ef-4b0d-86f4-0c391a7a40f1` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-1718fe52-e64f-4a80-9341-b816394f889f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5d23193d-5e99-4586-84c2-3e8ab2c6e582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d23193d-5e99-4586-84c2-3e8ab2c6e582
Content-Type: application/json

--- request body ---
{"handle":"qa-45d4abbc7741","displayName":"QA 45d4abbc7741","password":"****","region":"eu"}

--- response: 201 in 94 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d23193d-5e99-4586-84c2-3e8ab2c6e582
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Location: /v1/accounts/qa-45d4abbc7741
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b45ae23a-8562-4a69-be0f-06ccad9eca7d","handle":"qa-45d4abbc7741","displayName":"QA 45d4abbc7741","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.814651425Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5edfc143-f998-4ec4-a9e9-a1679024e7a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5edfc143-f998-4ec4-a9e9-a1679024e7a4
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd7399dcc18","displayName":"QA 2fd7399dcc18","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-5edfc143-f998-4ec4-a9e9-a1679024e7a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Location: /v1/accounts/qa-2fd7399dcc18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b8db40b3-ae10-4ea3-bba5-96f2d94953d8","handle":"qa-2fd7399dcc18","displayName":"QA 2fd7399dcc18","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.917880996Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9b9fcd20-e028-4bc1-9c85-42f17759af17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b9fcd20-e028-4bc1-9c85-42f17759af17
Content-Type: application/json

--- request body ---
{"handle":"qa-45d4abbc7741","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b9fcd20-e028-4bc1-9c85-42f17759af17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b45ae23a-8562-4a69-be0f-06ccad9eca7d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-638e9d50-fbcf-4c93-9513-b05bc05d0e20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-638e9d50-fbcf-4c93-9513-b05bc05d0e20
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2fd7399dcc18","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-638e9d50-fbcf-4c93-9513-b05bc05d0e20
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
Location: /v1/conversations/cnv_24853d6e-c329-486c-929c-ecd5ffbabde5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_24853d6e-c329-486c-929c-ecd5ffbabde5","subject":"Error contract","status":"open","region":"eu","participants":["qa-45d4abbc7741","qa-2fd7399dcc18"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.063576136Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-45d4abbc7741
correlation: qa-d7d74371-65df-43ab-a25d-f9a825db2315

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f0971529-dc3b-43ae-9b40-07647f9da081
X-Correlation-Id: qa-d7d74371-65df-43ab-a25d-f9a825db2315
Content-Type: application/json

--- response: 503 in 37 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7d74371-65df-43ab-a25d-f9a825db2315
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-45d4abbc7741","correlationId":"qa-d7d74371-65df-43ab-a25d-f9a825db2315"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f37cbc1e-4972-4730-bd9d-4229b7f058e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f37cbc1e-4972-4730-bd9d-4229b7f058e7
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd7399dcc18","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f37cbc1e-4972-4730-bd9d-4229b7f058e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b8db40b3-ae10-4ea3-bba5-96f2d94953d8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d9e324f1-0fc0-4309-9644-aae76ee2f068

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9e324f1-0fc0-4309-9644-aae76ee2f068
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d9e324f1-0fc0-4309-9644-aae76ee2f068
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
correlation: qa-984ef1c2-4160-4154-87f4-bda601429ec3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-984ef1c2-4160-4154-87f4-bda601429ec3
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd7399dcc18","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-984ef1c2-4160-4154-87f4-bda601429ec3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-984ef1c2-4160-4154-87f4-bda601429ec3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a5dff5b-95ef-4b0d-86f4-0c391a7a40f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a5dff5b-95ef-4b0d-86f4-0c391a7a40f1
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a5dff5b-95ef-4b0d-86f4-0c391a7a40f1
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
correlation: qa-1718fe52-e64f-4a80-9341-b816394f889f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1718fe52-e64f-4a80-9341-b816394f889f
Content-Type: application/json

--- request body ---
{"handle":"qa-45d4abbc7741","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1718fe52-e64f-4a80-9341-b816394f889f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1718fe52-e64f-4a80-9341-b816394f889f"}
```
