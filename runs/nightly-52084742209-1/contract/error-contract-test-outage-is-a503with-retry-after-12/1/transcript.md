# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-c369c3a2-d97d-4628-862c-fd394278e2bf` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-5f1230da-9b00-4e14-96c8-8b4f786cc55e` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-f6e478f2-b77b-403a-b2ee-195df37d707a` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-c69615d1-3dd2-4f43-b84e-c94ca7f9feeb` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 12 | `qa-31c8331b-b84d-4a5b-95a9-ab5e1bfbdf5b` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-4de42479-beec-4a9c-bc2b-72f896c115df` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-bd64cfd4-c109-4631-97fd-b1727311afba` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-d7361899-f340-4de1-bede-fdf54a23ff29` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a530ed60-ba41-46c1-bdb3-364a35f09f7d` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-ad87fab4-2cc8-40c9-a225-91db07fa9024` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c369c3a2-d97d-4628-862c-fd394278e2bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c369c3a2-d97d-4628-862c-fd394278e2bf
Content-Type: application/json

--- request body ---
{"handle":"qa-bb75caff918d","displayName":"QA bb75caff918d","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c369c3a2-d97d-4628-862c-fd394278e2bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Location: /v1/accounts/qa-bb75caff918d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3cc7e4f-fb80-470b-a66e-4951bd1e4ee9","handle":"qa-bb75caff918d","displayName":"QA bb75caff918d","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.238199261Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5f1230da-9b00-4e14-96c8-8b4f786cc55e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f1230da-9b00-4e14-96c8-8b4f786cc55e
Content-Type: application/json

--- request body ---
{"handle":"qa-0a47192ff665","displayName":"QA 0a47192ff665","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f1230da-9b00-4e14-96c8-8b4f786cc55e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Location: /v1/accounts/qa-0a47192ff665
X-Served-Region: eu
Content-Length: 181

{"id":"acc_59d625f6-c5cd-4a63-9dec-c4ad10e2bd96","handle":"qa-0a47192ff665","displayName":"QA 0a47192ff665","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.248423324Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f6e478f2-b77b-403a-b2ee-195df37d707a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6e478f2-b77b-403a-b2ee-195df37d707a
Content-Type: application/json

--- request body ---
{"handle":"qa-bb75caff918d","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6e478f2-b77b-403a-b2ee-195df37d707a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3cc7e4f-fb80-470b-a66e-4951bd1e4ee9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c69615d1-3dd2-4f43-b84e-c94ca7f9feeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c69615d1-3dd2-4f43-b84e-c94ca7f9feeb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0a47192ff665","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c69615d1-3dd2-4f43-b84e-c94ca7f9feeb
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
Location: /v1/conversations/cnv_34839870-1018-4621-90ea-344b3d30efca
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_34839870-1018-4621-90ea-344b3d30efca","subject":"Error contract","status":"open","region":"eu","participants":["qa-bb75caff918d","qa-0a47192ff665"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.300913150Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_34839870-1018-4621-90ea-344b3d30efca/close
correlation: qa-31c8331b-b84d-4a5b-95a9-ab5e1bfbdf5b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: c819d6a1-b9ea-4a45-b879-71249523d42b
X-Correlation-Id: qa-31c8331b-b84d-4a5b-95a9-ab5e1bfbdf5b
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31c8331b-b84d-4a5b-95a9-ab5e1bfbdf5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_34839870-1018-4621-90ea-344b3d30efca/close","correlationId":"qa-31c8331b-b84d-4a5b-95a9-ab5e1bfbdf5b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4de42479-beec-4a9c-bc2b-72f896c115df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4de42479-beec-4a9c-bc2b-72f896c115df
Content-Type: application/json

--- request body ---
{"handle":"qa-0a47192ff665","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4de42479-beec-4a9c-bc2b-72f896c115df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_59d625f6-c5cd-4a63-9dec-c4ad10e2bd96"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bd64cfd4-c109-4631-97fd-b1727311afba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd64cfd4-c109-4631-97fd-b1727311afba
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bd64cfd4-c109-4631-97fd-b1727311afba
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
correlation: qa-d7361899-f340-4de1-bede-fdf54a23ff29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7361899-f340-4de1-bede-fdf54a23ff29
Content-Type: application/json

--- request body ---
{"handle":"qa-0a47192ff665","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7361899-f340-4de1-bede-fdf54a23ff29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7361899-f340-4de1-bede-fdf54a23ff29"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a530ed60-ba41-46c1-bdb3-364a35f09f7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a530ed60-ba41-46c1-bdb3-364a35f09f7d
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a530ed60-ba41-46c1-bdb3-364a35f09f7d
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
correlation: qa-ad87fab4-2cc8-40c9-a225-91db07fa9024

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad87fab4-2cc8-40c9-a225-91db07fa9024
Content-Type: application/json

--- request body ---
{"handle":"qa-bb75caff918d","password":"****"}

--- response: 401 in 25 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad87fab4-2cc8-40c9-a225-91db07fa9024
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad87fab4-2cc8-40c9-a225-91db07fa9024"}
```
