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
| 1 | `POST /v1/accounts` | 201 | 456 | `qa-d5db95d6-b18a-4b34-99e8-8eeaa2bb756b` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-c0e262a7-1132-470e-95c5-d69ee5778ce3` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-223ad360-a96d-4fd8-9605-2dea7465c828` |
| 4 | `POST /v1/conversations` | 201 | 70 | `qa-e4e817d9-9ef8-4f22-b9c0-aa954b630d29` |
| 5 | `GET /v1/conversations/{id}` | 200 | 36 | `qa-2c25da1d-8104-470d-9677-52ef5ad9032e` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-5b02b35f-2da7-45a5-92d2-5120e3c4dee3` |
| 7 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-cef3c991-b40b-4af5-9007-895f97b96009` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8ee8b917-8fb4-4773-a0a7-312e99cb32f5` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-9e9e3902-3771-4dc7-aa4b-ed5aa002445f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-4642a3e1-93cb-4a1e-8613-e811dd3879bb` |
| 11 | `POST /v1/auth/token` | 401 | 16 | `qa-46b63f8a-41da-4586-bf99-2afd50944875` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5db95d6-b18a-4b34-99e8-8eeaa2bb756b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5db95d6-b18a-4b34-99e8-8eeaa2bb756b
Content-Type: application/json

--- request body ---
{"handle":"qa-99ae1079a915","displayName":"QA 99ae1079a915","password":"****","region":"in"}

--- response: 201 in 456 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5db95d6-b18a-4b34-99e8-8eeaa2bb756b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-99ae1079a915
X-Served-Region: in
Content-Length: 181

{"id":"acc_5fd927f1-0718-40df-bbcb-eeb932c2f8a9","handle":"qa-99ae1079a915","displayName":"QA 99ae1079a915","region":"in","role":"user","createdAt":"2026-12-12T17:00:11.851985680Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c0e262a7-1132-470e-95c5-d69ee5778ce3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0e262a7-1132-470e-95c5-d69ee5778ce3
Content-Type: application/json

--- request body ---
{"handle":"qa-c5b74d1871a5","displayName":"QA c5b74d1871a5","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0e262a7-1132-470e-95c5-d69ee5778ce3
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
Location: /v1/accounts/qa-c5b74d1871a5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9fec84ad-ee0f-4cbe-a5ed-76755050aa9f","handle":"qa-c5b74d1871a5","displayName":"QA c5b74d1871a5","region":"eu","role":"user","createdAt":"2026-12-12T17:00:12.352038100Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-223ad360-a96d-4fd8-9605-2dea7465c828

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-223ad360-a96d-4fd8-9605-2dea7465c828
Content-Type: application/json

--- request body ---
{"handle":"qa-99ae1079a915","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-223ad360-a96d-4fd8-9605-2dea7465c828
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5fd927f1-0718-40df-bbcb-eeb932c2f8a9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e4e817d9-9ef8-4f22-b9c0-aa954b630d29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4e817d9-9ef8-4f22-b9c0-aa954b630d29
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c5b74d1871a5","subject":"Across regions","message":"Namaste"}

--- response: 201 in 70 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4e817d9-9ef8-4f22-b9c0-aa954b630d29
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
Location: /v1/conversations/cnv_2bbba122-bd52-4995-99e6-7bb4755c852e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2bbba122-bd52-4995-99e6-7bb4755c852e","subject":"Across regions","status":"open","region":"eu","participants":["qa-99ae1079a915","qa-c5b74d1871a5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:12.532757660Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_2bbba122-bd52-4995-99e6-7bb4755c852e
correlation: qa-2c25da1d-8104-470d-9677-52ef5ad9032e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c25da1d-8104-470d-9677-52ef5ad9032e
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c25da1d-8104-470d-9677-52ef5ad9032e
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

{"id":"cnv_2bbba122-bd52-4995-99e6-7bb4755c852e","subject":"Across regions","status":"open","region":"eu","participants":["qa-99ae1079a915","qa-c5b74d1871a5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:12.532757660Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5b02b35f-2da7-45a5-92d2-5120e3c4dee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b02b35f-2da7-45a5-92d2-5120e3c4dee3
Content-Type: application/json

--- request body ---
{"handle":"qa-c5b74d1871a5","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b02b35f-2da7-45a5-92d2-5120e3c4dee3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9fec84ad-ee0f-4cbe-a5ed-76755050aa9f"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_2bbba122-bd52-4995-99e6-7bb4755c852e
correlation: qa-cef3c991-b40b-4af5-9007-895f97b96009

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cef3c991-b40b-4af5-9007-895f97b96009
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-cef3c991-b40b-4af5-9007-895f97b96009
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

{"id":"cnv_2bbba122-bd52-4995-99e6-7bb4755c852e","subject":"Across regions","status":"open","region":"eu","participants":["qa-99ae1079a915","qa-c5b74d1871a5"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-12T17:00:12.532757660Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ee8b917-8fb4-4773-a0a7-312e99cb32f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ee8b917-8fb4-4773-a0a7-312e99cb32f5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ee8b917-8fb4-4773-a0a7-312e99cb32f5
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
correlation: qa-9e9e3902-3771-4dc7-aa4b-ed5aa002445f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e9e3902-3771-4dc7-aa4b-ed5aa002445f
Content-Type: application/json

--- request body ---
{"handle":"qa-c5b74d1871a5","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e9e3902-3771-4dc7-aa4b-ed5aa002445f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e9e3902-3771-4dc7-aa4b-ed5aa002445f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4642a3e1-93cb-4a1e-8613-e811dd3879bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4642a3e1-93cb-4a1e-8613-e811dd3879bb
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4642a3e1-93cb-4a1e-8613-e811dd3879bb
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
correlation: qa-46b63f8a-41da-4586-bf99-2afd50944875

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46b63f8a-41da-4586-bf99-2afd50944875
Content-Type: application/json

--- request body ---
{"handle":"qa-99ae1079a915","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-46b63f8a-41da-4586-bf99-2afd50944875
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-46b63f8a-41da-4586-bf99-2afd50944875"}
```
