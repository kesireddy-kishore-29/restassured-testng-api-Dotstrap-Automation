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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-e4ce4ced-8054-467c-b764-0682c364c3b9` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-f302f137-76cd-41de-83f4-b14a1afaed05` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-9ae60b05-ffbd-4dc5-af2c-7bbcc5affa06` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-7de429d9-1d04-407a-9373-cfecc5682357` |
| 5 | `DELETE /v1/accounts/me` | 503 | 20 | `qa-78008471-e28f-4e43-8ca4-f2cd93bd4271` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-b9f8bfcf-7f6f-43bc-9be7-0c0ee0f975bc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-d81a6814-efa4-47d0-876b-b0776f49c183` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-b451be69-4d5a-4e01-b0d5-2f010b9b609e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-2513ff5d-1bad-4d7c-9d71-a1c2f7adddd5` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-dfea370a-b670-4437-a2d7-a0b51e3d4620` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e4ce4ced-8054-467c-b764-0682c364c3b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4ce4ced-8054-467c-b764-0682c364c3b9
Content-Type: application/json

--- request body ---
{"handle":"qa-23e86066c53c","displayName":"QA 23e86066c53c","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4ce4ced-8054-467c-b764-0682c364c3b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 9
Location: /v1/accounts/qa-23e86066c53c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ffa14179-1cec-47cf-84b4-da7089c55fb1","handle":"qa-23e86066c53c","displayName":"QA 23e86066c53c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.040249018Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f302f137-76cd-41de-83f4-b14a1afaed05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f302f137-76cd-41de-83f4-b14a1afaed05
Content-Type: application/json

--- request body ---
{"handle":"qa-aeadf01d5e70","displayName":"QA aeadf01d5e70","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f302f137-76cd-41de-83f4-b14a1afaed05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 9
Location: /v1/accounts/qa-aeadf01d5e70
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d8fc13c-5151-4287-8325-1cdd1a309de2","handle":"qa-aeadf01d5e70","displayName":"QA aeadf01d5e70","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.097023063Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9ae60b05-ffbd-4dc5-af2c-7bbcc5affa06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ae60b05-ffbd-4dc5-af2c-7bbcc5affa06
Content-Type: application/json

--- request body ---
{"handle":"qa-23e86066c53c","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ae60b05-ffbd-4dc5-af2c-7bbcc5affa06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ffa14179-1cec-47cf-84b4-da7089c55fb1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7de429d9-1d04-407a-9373-cfecc5682357

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7de429d9-1d04-407a-9373-cfecc5682357
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-aeadf01d5e70","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7de429d9-1d04-407a-9373-cfecc5682357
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
Location: /v1/conversations/cnv_95d40581-8151-458f-8e9a-c3085e8e1202
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_95d40581-8151-458f-8e9a-c3085e8e1202","subject":"Error contract","status":"open","region":"eu","participants":["qa-23e86066c53c","qa-aeadf01d5e70"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.171433997Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78008471-e28f-4e43-8ca4-f2cd93bd4271

--- request headers ---
Accept: application/json
X-Fault-Key: 27652b7e-c8d7-49fb-b152-bc3595add1fb
X-Fault: unavailable-once
X-Correlation-Id: qa-78008471-e28f-4e43-8ca4-f2cd93bd4271
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78008471-e28f-4e43-8ca4-f2cd93bd4271
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-78008471-e28f-4e43-8ca4-f2cd93bd4271"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b9f8bfcf-7f6f-43bc-9be7-0c0ee0f975bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9f8bfcf-7f6f-43bc-9be7-0c0ee0f975bc
Content-Type: application/json

--- request body ---
{"handle":"qa-aeadf01d5e70","password":"****"}

--- response: 200 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9f8bfcf-7f6f-43bc-9be7-0c0ee0f975bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d8fc13c-5151-4287-8325-1cdd1a309de2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d81a6814-efa4-47d0-876b-b0776f49c183

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d81a6814-efa4-47d0-876b-b0776f49c183
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d81a6814-efa4-47d0-876b-b0776f49c183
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
correlation: qa-b451be69-4d5a-4e01-b0d5-2f010b9b609e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b451be69-4d5a-4e01-b0d5-2f010b9b609e
Content-Type: application/json

--- request body ---
{"handle":"qa-aeadf01d5e70","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b451be69-4d5a-4e01-b0d5-2f010b9b609e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b451be69-4d5a-4e01-b0d5-2f010b9b609e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2513ff5d-1bad-4d7c-9d71-a1c2f7adddd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2513ff5d-1bad-4d7c-9d71-a1c2f7adddd5
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2513ff5d-1bad-4d7c-9d71-a1c2f7adddd5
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
correlation: qa-dfea370a-b670-4437-a2d7-a0b51e3d4620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfea370a-b670-4437-a2d7-a0b51e3d4620
Content-Type: application/json

--- request body ---
{"handle":"qa-23e86066c53c","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfea370a-b670-4437-a2d7-a0b51e3d4620
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfea370a-b670-4437-a2d7-a0b51e3d4620"}
```
