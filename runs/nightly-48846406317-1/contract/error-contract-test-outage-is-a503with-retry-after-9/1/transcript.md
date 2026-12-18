# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-64bd8ad8-df4c-498b-a58c-7826146b0ddd` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-84c1ee69-0763-45a8-b322-783026442ee8` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-039868e2-58c9-4ec8-87cf-507f08c7a5c7` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-3e32787b-c30e-46cb-bfff-63e97f26aab2` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 13 | `qa-1c7dd43e-636c-4a91-8597-6c5083f6c38f` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-d6fca39a-1267-41c8-88bf-a493c24392d4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-2fea8806-b800-4c1c-9711-b31ec04eade2` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-d988cade-e80e-4447-9450-920bc53e1c9a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-9e45110b-8431-4a83-87a7-bab9ec43f152` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-211056f4-a194-4eba-be40-af44491fe417` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-64bd8ad8-df4c-498b-a58c-7826146b0ddd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64bd8ad8-df4c-498b-a58c-7826146b0ddd
Content-Type: application/json

--- request body ---
{"handle":"qa-fec5602729ad","displayName":"QA fec5602729ad","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-64bd8ad8-df4c-498b-a58c-7826146b0ddd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Location: /v1/accounts/qa-fec5602729ad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_89682972-14d5-4ea6-a407-31f2bf43f58e","handle":"qa-fec5602729ad","displayName":"QA fec5602729ad","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.923408964Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-84c1ee69-0763-45a8-b322-783026442ee8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84c1ee69-0763-45a8-b322-783026442ee8
Content-Type: application/json

--- request body ---
{"handle":"qa-bd9be4876996","displayName":"QA bd9be4876996","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-84c1ee69-0763-45a8-b322-783026442ee8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Location: /v1/accounts/qa-bd9be4876996
X-Served-Region: eu
Content-Length: 181

{"id":"acc_43ac1e36-8eda-436b-abf5-824b9d9eebb9","handle":"qa-bd9be4876996","displayName":"QA bd9be4876996","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.958344374Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-039868e2-58c9-4ec8-87cf-507f08c7a5c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-039868e2-58c9-4ec8-87cf-507f08c7a5c7
Content-Type: application/json

--- request body ---
{"handle":"qa-fec5602729ad","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-039868e2-58c9-4ec8-87cf-507f08c7a5c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_89682972-14d5-4ea6-a407-31f2bf43f58e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3e32787b-c30e-46cb-bfff-63e97f26aab2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e32787b-c30e-46cb-bfff-63e97f26aab2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bd9be4876996","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e32787b-c30e-46cb-bfff-63e97f26aab2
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
Location: /v1/conversations/cnv_27f691ef-2124-4048-aee9-0211ee428d4d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_27f691ef-2124-4048-aee9-0211ee428d4d","subject":"Error contract","status":"open","region":"eu","participants":["qa-fec5602729ad","qa-bd9be4876996"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.045641811Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_27f691ef-2124-4048-aee9-0211ee428d4d/messages
correlation: qa-1c7dd43e-636c-4a91-8597-6c5083f6c38f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 9add492f-e160-449f-b40c-d7803b0f3df6
X-Correlation-Id: qa-1c7dd43e-636c-4a91-8597-6c5083f6c38f
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c7dd43e-636c-4a91-8597-6c5083f6c38f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_27f691ef-2124-4048-aee9-0211ee428d4d/messages","correlationId":"qa-1c7dd43e-636c-4a91-8597-6c5083f6c38f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d6fca39a-1267-41c8-88bf-a493c24392d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6fca39a-1267-41c8-88bf-a493c24392d4
Content-Type: application/json

--- request body ---
{"handle":"qa-bd9be4876996","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6fca39a-1267-41c8-88bf-a493c24392d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_43ac1e36-8eda-436b-abf5-824b9d9eebb9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2fea8806-b800-4c1c-9711-b31ec04eade2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fea8806-b800-4c1c-9711-b31ec04eade2
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2fea8806-b800-4c1c-9711-b31ec04eade2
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
correlation: qa-d988cade-e80e-4447-9450-920bc53e1c9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d988cade-e80e-4447-9450-920bc53e1c9a
Content-Type: application/json

--- request body ---
{"handle":"qa-bd9be4876996","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d988cade-e80e-4447-9450-920bc53e1c9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d988cade-e80e-4447-9450-920bc53e1c9a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e45110b-8431-4a83-87a7-bab9ec43f152

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e45110b-8431-4a83-87a7-bab9ec43f152
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e45110b-8431-4a83-87a7-bab9ec43f152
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
correlation: qa-211056f4-a194-4eba-be40-af44491fe417

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-211056f4-a194-4eba-be40-af44491fe417
Content-Type: application/json

--- request body ---
{"handle":"qa-fec5602729ad","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-211056f4-a194-4eba-be40-af44491fe417
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-211056f4-a194-4eba-be40-af44491fe417"}
```
