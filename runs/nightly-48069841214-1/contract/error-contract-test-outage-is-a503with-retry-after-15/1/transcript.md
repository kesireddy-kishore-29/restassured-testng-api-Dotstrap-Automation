# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-3f63470d-ed43-446a-91da-a751f9152a05` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-a3e60d00-d436-4c99-92c4-3385b670590f` |
| 3 | `POST /v1/auth/token` | 200 | 72 | `qa-1ec6b98a-be91-462f-a60d-559b53701c8d` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-77717499-693a-40c3-abf5-b239cde4fb03` |
| 5 | `POST /v1/credits/purchases` | 503 | 26 | `qa-47afc147-b06f-4e3f-8ecd-a37f650274a8` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-425e0058-a879-4904-abb5-85d49fa7e13a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-a46b7eb1-e1a2-43fe-b1e4-fd65dec91500` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-5a38f1ee-4675-4d5f-a2b2-0b6d423d3d69` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-c806b553-4bc7-449c-88c0-86a3df955fc7` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-348d86b7-3ddc-4aeb-b449-41c5c5fd8a14` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3f63470d-ed43-446a-91da-a751f9152a05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f63470d-ed43-446a-91da-a751f9152a05
Content-Type: application/json

--- request body ---
{"handle":"qa-a9f26aab41fe","displayName":"QA a9f26aab41fe","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f63470d-ed43-446a-91da-a751f9152a05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Location: /v1/accounts/qa-a9f26aab41fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e393a039-349a-4f9f-8514-cf98f5be4a12","handle":"qa-a9f26aab41fe","displayName":"QA a9f26aab41fe","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.392878102Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a3e60d00-d436-4c99-92c4-3385b670590f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3e60d00-d436-4c99-92c4-3385b670590f
Content-Type: application/json

--- request body ---
{"handle":"qa-a98225939be7","displayName":"QA a98225939be7","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3e60d00-d436-4c99-92c4-3385b670590f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Location: /v1/accounts/qa-a98225939be7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22c51f79-c613-48ca-9682-193cf452543a","handle":"qa-a98225939be7","displayName":"QA a98225939be7","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.448986927Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1ec6b98a-be91-462f-a60d-559b53701c8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ec6b98a-be91-462f-a60d-559b53701c8d
Content-Type: application/json

--- request body ---
{"handle":"qa-a9f26aab41fe","password":"****"}

--- response: 200 in 72 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ec6b98a-be91-462f-a60d-559b53701c8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e393a039-349a-4f9f-8514-cf98f5be4a12"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-77717499-693a-40c3-abf5-b239cde4fb03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77717499-693a-40c3-abf5-b239cde4fb03
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a98225939be7","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-77717499-693a-40c3-abf5-b239cde4fb03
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
Location: /v1/conversations/cnv_b8cfdf79-efea-4d43-8845-694857b6f7d5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b8cfdf79-efea-4d43-8845-694857b6f7d5","subject":"Error contract","status":"open","region":"eu","participants":["qa-a9f26aab41fe","qa-a98225939be7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.605870407Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-47afc147-b06f-4e3f-8ecd-a37f650274a8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1f090c8f2ab54f3ca94455fdee3d6f1d
X-Fault-Key: a2d85254-07cb-468b-8381-23c2fe824fb1
X-Fault: unavailable-once
X-Correlation-Id: qa-47afc147-b06f-4e3f-8ecd-a37f650274a8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47afc147-b06f-4e3f-8ecd-a37f650274a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-47afc147-b06f-4e3f-8ecd-a37f650274a8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-425e0058-a879-4904-abb5-85d49fa7e13a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-425e0058-a879-4904-abb5-85d49fa7e13a
Content-Type: application/json

--- request body ---
{"handle":"qa-a98225939be7","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-425e0058-a879-4904-abb5-85d49fa7e13a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22c51f79-c613-48ca-9682-193cf452543a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a46b7eb1-e1a2-43fe-b1e4-fd65dec91500

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a46b7eb1-e1a2-43fe-b1e4-fd65dec91500
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a46b7eb1-e1a2-43fe-b1e4-fd65dec91500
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
correlation: qa-5a38f1ee-4675-4d5f-a2b2-0b6d423d3d69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a38f1ee-4675-4d5f-a2b2-0b6d423d3d69
Content-Type: application/json

--- request body ---
{"handle":"qa-a98225939be7","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a38f1ee-4675-4d5f-a2b2-0b6d423d3d69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5a38f1ee-4675-4d5f-a2b2-0b6d423d3d69"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c806b553-4bc7-449c-88c0-86a3df955fc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c806b553-4bc7-449c-88c0-86a3df955fc7
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c806b553-4bc7-449c-88c0-86a3df955fc7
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
correlation: qa-348d86b7-3ddc-4aeb-b449-41c5c5fd8a14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-348d86b7-3ddc-4aeb-b449-41c5c5fd8a14
Content-Type: application/json

--- request body ---
{"handle":"qa-a9f26aab41fe","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-348d86b7-3ddc-4aeb-b449-41c5c5fd8a14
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-348d86b7-3ddc-4aeb-b449-41c5c5fd8a14"}
```
