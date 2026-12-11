# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-214032d3-a68b-4f0e-94b2-b8def54dede2` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-aa734da9-1fdf-484b-93db-bdad9845cdc6` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-97fb6583-6faa-4819-865f-4d674893c1c6` |
| 4 | `POST /v1/auth/token` | 200 | 20 | `qa-a0896301-25e4-4bad-afd1-b7b74ad5820b` |
| 5 | `POST /v1/conversations` | 201 | 25 | `qa-8a9d546f-8635-482a-b756-b07505c5c2d4` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-64a691ae-dff1-4771-bcdf-f0f3c19aa599` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 12 | `qa-66e718c8-60a9-4d02-982d-9fdc0d5dc87e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-b5ee8710-0ff8-45fd-a447-9a0dccc29423` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-eb264281-c785-458b-b543-2c4438a50b23` |
| 10 | `POST /v1/auth/token` | 200 | 26 | `qa-d644c674-7d12-4540-87ef-0ba2d1d22bb0` |
| 11 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-7c809525-c79a-4258-95e0-919c92b3e3fc` |
| 12 | `POST /v1/auth/token` | 401 | 17 | `qa-46e1005c-31cb-40d9-9d44-cbcc3f36e7d0` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-0602d1ba-22a6-4b4d-8cf9-3cc666eb0498` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-8dd5248e-da90-493a-aa22-197da5f44364` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-214032d3-a68b-4f0e-94b2-b8def54dede2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-214032d3-a68b-4f0e-94b2-b8def54dede2
Content-Type: application/json

--- request body ---
{"handle":"qa-5b236d4cb00c","displayName":"QA 5b236d4cb00c","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-214032d3-a68b-4f0e-94b2-b8def54dede2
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
Location: /v1/accounts/qa-5b236d4cb00c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_17653c7a-270b-4387-9442-f58f324bad36","handle":"qa-5b236d4cb00c","displayName":"QA 5b236d4cb00c","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.122539992Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-aa734da9-1fdf-484b-93db-bdad9845cdc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa734da9-1fdf-484b-93db-bdad9845cdc6
Content-Type: application/json

--- request body ---
{"handle":"qa-ef459a4a0ca1","displayName":"QA ef459a4a0ca1","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa734da9-1fdf-484b-93db-bdad9845cdc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Location: /v1/accounts/qa-ef459a4a0ca1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ad9c3c9-4e52-4bf5-8662-a298160cc92f","handle":"qa-ef459a4a0ca1","displayName":"QA ef459a4a0ca1","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.152647498Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-97fb6583-6faa-4819-865f-4d674893c1c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97fb6583-6faa-4819-865f-4d674893c1c6
Content-Type: application/json

--- request body ---
{"handle":"qa-685537a58aae","displayName":"QA 685537a58aae","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-97fb6583-6faa-4819-865f-4d674893c1c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Location: /v1/accounts/qa-685537a58aae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f9ff4be-9d0c-47fc-9376-bdb8851c6c14","handle":"qa-685537a58aae","displayName":"QA 685537a58aae","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.203076504Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a0896301-25e4-4bad-afd1-b7b74ad5820b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0896301-25e4-4bad-afd1-b7b74ad5820b
Content-Type: application/json

--- request body ---
{"handle":"qa-5b236d4cb00c","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0896301-25e4-4bad-afd1-b7b74ad5820b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_17653c7a-270b-4387-9442-f58f324bad36"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-8a9d546f-8635-482a-b756-b07505c5c2d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a9d546f-8635-482a-b756-b07505c5c2d4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ef459a4a0ca1","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a9d546f-8635-482a-b756-b07505c5c2d4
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
Location: /v1/conversations/cnv_dbb527b3-0a27-4109-bcf7-eed6fb6ba7f5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dbb527b3-0a27-4109-bcf7-eed6fb6ba7f5","subject":"Error contract","status":"open","region":"eu","participants":["qa-5b236d4cb00c","qa-ef459a4a0ca1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.259543026Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-64a691ae-dff1-4771-bcdf-f0f3c19aa599

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64a691ae-dff1-4771-bcdf-f0f3c19aa599
Content-Type: application/json

--- request body ---
{"handle":"qa-685537a58aae","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-64a691ae-dff1-4771-bcdf-f0f3c19aa599
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f9ff4be-9d0c-47fc-9376-bdb8851c6c14"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_dbb527b3-0a27-4109-bcf7-eed6fb6ba7f5/close
correlation: qa-66e718c8-60a9-4d02-982d-9fdc0d5dc87e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66e718c8-60a9-4d02-982d-9fdc0d5dc87e
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66e718c8-60a9-4d02-982d-9fdc0d5dc87e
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_dbb527b3-0a27-4109-bcf7-eed6fb6ba7f5/close","correlationId":"qa-66e718c8-60a9-4d02-982d-9fdc0d5dc87e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b5ee8710-0ff8-45fd-a447-9a0dccc29423

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5ee8710-0ff8-45fd-a447-9a0dccc29423
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b5ee8710-0ff8-45fd-a447-9a0dccc29423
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
correlation: qa-eb264281-c785-458b-b543-2c4438a50b23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb264281-c785-458b-b543-2c4438a50b23
Content-Type: application/json

--- request body ---
{"handle":"qa-685537a58aae","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb264281-c785-458b-b543-2c4438a50b23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb264281-c785-458b-b543-2c4438a50b23"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d644c674-7d12-4540-87ef-0ba2d1d22bb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d644c674-7d12-4540-87ef-0ba2d1d22bb0
Content-Type: application/json

--- request body ---
{"handle":"qa-ef459a4a0ca1","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d644c674-7d12-4540-87ef-0ba2d1d22bb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ad9c3c9-4e52-4bf5-8662-a298160cc92f"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7c809525-c79a-4258-95e0-919c92b3e3fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c809525-c79a-4258-95e0-919c92b3e3fc
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7c809525-c79a-4258-95e0-919c92b3e3fc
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
correlation: qa-46e1005c-31cb-40d9-9d44-cbcc3f36e7d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46e1005c-31cb-40d9-9d44-cbcc3f36e7d0
Content-Type: application/json

--- request body ---
{"handle":"qa-ef459a4a0ca1","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-46e1005c-31cb-40d9-9d44-cbcc3f36e7d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-46e1005c-31cb-40d9-9d44-cbcc3f36e7d0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0602d1ba-22a6-4b4d-8cf9-3cc666eb0498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0602d1ba-22a6-4b4d-8cf9-3cc666eb0498
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0602d1ba-22a6-4b4d-8cf9-3cc666eb0498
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-8dd5248e-da90-493a-aa22-197da5f44364

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dd5248e-da90-493a-aa22-197da5f44364
Content-Type: application/json

--- request body ---
{"handle":"qa-5b236d4cb00c","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8dd5248e-da90-493a-aa22-197da5f44364
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8dd5248e-da90-493a-aa22-197da5f44364"}
```
