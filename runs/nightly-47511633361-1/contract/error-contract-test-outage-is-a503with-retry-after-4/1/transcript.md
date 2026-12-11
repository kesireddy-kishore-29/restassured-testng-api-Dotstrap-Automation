# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-d404b30c-dcce-4ad9-b394-bd4507ad8ce4` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-4bb52171-14e7-4f5c-a670-ac69d47b008c` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-a7496f7a-87ea-4f8a-af93-1581a044fe5a` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-8868d330-0da4-4daf-aacc-0612d01c66a0` |
| 5 | `DELETE /v1/accounts/me` | 503 | 10 | `qa-c70f4135-9254-48c1-bcaa-f6aaf455eb28` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-6a9c4698-b6c3-48e5-87bc-d92f223cc97b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-14f888ef-1b66-4cd5-9c41-7047abea6d7c` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-2a14f81e-8822-403c-952c-7bd7fa759308` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-4c7ab95a-c730-4d95-a9b2-8319c9e39eed` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-62f176b8-d308-405a-9b47-ae0bc5e2ecff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d404b30c-dcce-4ad9-b394-bd4507ad8ce4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d404b30c-dcce-4ad9-b394-bd4507ad8ce4
Content-Type: application/json

--- request body ---
{"handle":"qa-c26f2afc06d1","displayName":"QA c26f2afc06d1","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-d404b30c-dcce-4ad9-b394-bd4507ad8ce4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Location: /v1/accounts/qa-c26f2afc06d1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_42f7eec4-65f3-42b3-9f51-18aeca7a047d","handle":"qa-c26f2afc06d1","displayName":"QA c26f2afc06d1","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.482954435Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4bb52171-14e7-4f5c-a670-ac69d47b008c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bb52171-14e7-4f5c-a670-ac69d47b008c
Content-Type: application/json

--- request body ---
{"handle":"qa-2a521a38964b","displayName":"QA 2a521a38964b","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bb52171-14e7-4f5c-a670-ac69d47b008c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-2a521a38964b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5f995bd7-954e-432c-b143-cc0fbb696e7f","handle":"qa-2a521a38964b","displayName":"QA 2a521a38964b","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.530688492Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a7496f7a-87ea-4f8a-af93-1581a044fe5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7496f7a-87ea-4f8a-af93-1581a044fe5a
Content-Type: application/json

--- request body ---
{"handle":"qa-c26f2afc06d1","password":"****"}

--- response: 200 in 56 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7496f7a-87ea-4f8a-af93-1581a044fe5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_42f7eec4-65f3-42b3-9f51-18aeca7a047d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8868d330-0da4-4daf-aacc-0612d01c66a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8868d330-0da4-4daf-aacc-0612d01c66a0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a521a38964b","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8868d330-0da4-4daf-aacc-0612d01c66a0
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
Location: /v1/conversations/cnv_947459d7-1ac4-4e55-b148-ba1bb20d41af
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_947459d7-1ac4-4e55-b148-ba1bb20d41af","subject":"Error contract","status":"open","region":"eu","participants":["qa-c26f2afc06d1","qa-2a521a38964b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.628332125Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c70f4135-9254-48c1-bcaa-f6aaf455eb28

--- request headers ---
Accept: application/json
X-Fault-Key: 573552b8-b6f8-40c8-886f-116c2ae8d18d
X-Fault: unavailable-once
X-Correlation-Id: qa-c70f4135-9254-48c1-bcaa-f6aaf455eb28
Content-Type: application/json

--- response: 503 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c70f4135-9254-48c1-bcaa-f6aaf455eb28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-c70f4135-9254-48c1-bcaa-f6aaf455eb28"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6a9c4698-b6c3-48e5-87bc-d92f223cc97b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a9c4698-b6c3-48e5-87bc-d92f223cc97b
Content-Type: application/json

--- request body ---
{"handle":"qa-2a521a38964b","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a9c4698-b6c3-48e5-87bc-d92f223cc97b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f995bd7-954e-432c-b143-cc0fbb696e7f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-14f888ef-1b66-4cd5-9c41-7047abea6d7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14f888ef-1b66-4cd5-9c41-7047abea6d7c
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-14f888ef-1b66-4cd5-9c41-7047abea6d7c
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
correlation: qa-2a14f81e-8822-403c-952c-7bd7fa759308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a14f81e-8822-403c-952c-7bd7fa759308
Content-Type: application/json

--- request body ---
{"handle":"qa-2a521a38964b","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a14f81e-8822-403c-952c-7bd7fa759308
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a14f81e-8822-403c-952c-7bd7fa759308"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c7ab95a-c730-4d95-a9b2-8319c9e39eed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c7ab95a-c730-4d95-a9b2-8319c9e39eed
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c7ab95a-c730-4d95-a9b2-8319c9e39eed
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
correlation: qa-62f176b8-d308-405a-9b47-ae0bc5e2ecff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62f176b8-d308-405a-9b47-ae0bc5e2ecff
Content-Type: application/json

--- request body ---
{"handle":"qa-c26f2afc06d1","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62f176b8-d308-405a-9b47-ae0bc5e2ecff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-62f176b8-d308-405a-9b47-ae0bc5e2ecff"}
```
