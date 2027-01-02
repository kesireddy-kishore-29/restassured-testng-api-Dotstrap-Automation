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
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-b6320bf2-b33b-4e82-bcde-95a03c4a9d2b` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-efe4691e-56a6-4427-b2b3-0b30572b1704` |
| 3 | `POST /v1/auth/token` | 200 | 61 | `qa-d48737a5-f0b3-4848-be6a-d1ab6458cbc9` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-98bfde2f-a5ae-4b44-992c-4fa8bc3a0c35` |
| 5 | `DELETE /v1/accounts/me` | 503 | 32 | `qa-d606fccb-72df-43ed-9685-132797acf9b2` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-62501ec5-b18f-4466-8199-1adfdd0ce8bd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-040edcb0-b6a6-42f3-adb5-a4c633f8b6ec` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-21b4c8a7-ed2e-4a2e-bc50-9c5381497cac` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-270b463f-10f8-4c94-b406-98b1eacd136a` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-98126741-3114-411e-bb63-0b6982c23942` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b6320bf2-b33b-4e82-bcde-95a03c4a9d2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6320bf2-b33b-4e82-bcde-95a03c4a9d2b
Content-Type: application/json

--- request body ---
{"handle":"qa-a77fd6b72242","displayName":"QA a77fd6b72242","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6320bf2-b33b-4e82-bcde-95a03c4a9d2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Location: /v1/accounts/qa-a77fd6b72242
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ddd70c0-5000-4ac8-8375-cc91feed4e32","handle":"qa-a77fd6b72242","displayName":"QA a77fd6b72242","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.511093319Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-efe4691e-56a6-4427-b2b3-0b30572b1704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efe4691e-56a6-4427-b2b3-0b30572b1704
Content-Type: application/json

--- request body ---
{"handle":"qa-879db310f747","displayName":"QA 879db310f747","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-efe4691e-56a6-4427-b2b3-0b30572b1704
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Location: /v1/accounts/qa-879db310f747
X-Served-Region: eu
Content-Length: 181

{"id":"acc_20d27b39-0aea-4509-98f2-cedd015e80e8","handle":"qa-879db310f747","displayName":"QA 879db310f747","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.567240076Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d48737a5-f0b3-4848-be6a-d1ab6458cbc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d48737a5-f0b3-4848-be6a-d1ab6458cbc9
Content-Type: application/json

--- request body ---
{"handle":"qa-a77fd6b72242","password":"****"}

--- response: 200 in 61 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d48737a5-f0b3-4848-be6a-d1ab6458cbc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ddd70c0-5000-4ac8-8375-cc91feed4e32"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-98bfde2f-a5ae-4b44-992c-4fa8bc3a0c35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98bfde2f-a5ae-4b44-992c-4fa8bc3a0c35
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-879db310f747","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-98bfde2f-a5ae-4b44-992c-4fa8bc3a0c35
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
Location: /v1/conversations/cnv_6653e2c9-f8ea-43ed-be15-25f97207542d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6653e2c9-f8ea-43ed-be15-25f97207542d","subject":"Error contract","status":"open","region":"eu","participants":["qa-a77fd6b72242","qa-879db310f747"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.709455137Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d606fccb-72df-43ed-9685-132797acf9b2

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 8fda27fa-4e40-43e1-9e56-57be4a9f840a
X-Correlation-Id: qa-d606fccb-72df-43ed-9685-132797acf9b2
Content-Type: application/json

--- response: 503 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d606fccb-72df-43ed-9685-132797acf9b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-d606fccb-72df-43ed-9685-132797acf9b2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-62501ec5-b18f-4466-8199-1adfdd0ce8bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62501ec5-b18f-4466-8199-1adfdd0ce8bd
Content-Type: application/json

--- request body ---
{"handle":"qa-879db310f747","password":"****"}

--- response: 200 in 47 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-62501ec5-b18f-4466-8199-1adfdd0ce8bd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_20d27b39-0aea-4509-98f2-cedd015e80e8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-040edcb0-b6a6-42f3-adb5-a4c633f8b6ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-040edcb0-b6a6-42f3-adb5-a4c633f8b6ec
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-040edcb0-b6a6-42f3-adb5-a4c633f8b6ec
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
correlation: qa-21b4c8a7-ed2e-4a2e-bc50-9c5381497cac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21b4c8a7-ed2e-4a2e-bc50-9c5381497cac
Content-Type: application/json

--- request body ---
{"handle":"qa-879db310f747","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21b4c8a7-ed2e-4a2e-bc50-9c5381497cac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21b4c8a7-ed2e-4a2e-bc50-9c5381497cac"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-270b463f-10f8-4c94-b406-98b1eacd136a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-270b463f-10f8-4c94-b406-98b1eacd136a
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-270b463f-10f8-4c94-b406-98b1eacd136a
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
correlation: qa-98126741-3114-411e-bb63-0b6982c23942

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98126741-3114-411e-bb63-0b6982c23942
Content-Type: application/json

--- request body ---
{"handle":"qa-a77fd6b72242","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-98126741-3114-411e-bb63-0b6982c23942
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-98126741-3114-411e-bb63-0b6982c23942"}
```
