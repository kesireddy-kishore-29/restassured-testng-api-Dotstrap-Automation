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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-4acd637b-8d6d-458b-8cde-c63b2c576a96` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-1b46680b-e109-4b21-baca-804717d25463` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-44bae3f3-87da-4deb-935c-f1e80bd9fad6` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-c2d9fadc-c579-4dfc-a9cc-6fd0ac872264` |
| 5 | `POST /v1/credits/purchases` | 503 | 7 | `qa-628d3f61-57e7-40c9-afe3-e97d49996125` |
| 6 | `POST /v1/auth/token` | 200 | 67 | `qa-6f951444-c5b1-4ab8-bf4a-3f528af8e470` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-1ad9269f-366b-4246-92e3-cfe2cad6f77f` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-2995b118-2fcb-4a93-b74d-620694a8acdd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-ca3c3581-f598-4ef4-912a-84ccb2ac15e8` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-3f140361-dbfb-4e4d-b648-547ca57acb52` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4acd637b-8d6d-458b-8cde-c63b2c576a96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4acd637b-8d6d-458b-8cde-c63b2c576a96
Content-Type: application/json

--- request body ---
{"handle":"qa-0296684343a1","displayName":"QA 0296684343a1","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4acd637b-8d6d-458b-8cde-c63b2c576a96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Location: /v1/accounts/qa-0296684343a1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_00954499-a5e9-4ffa-9842-cf1534a8581d","handle":"qa-0296684343a1","displayName":"QA 0296684343a1","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.418939499Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1b46680b-e109-4b21-baca-804717d25463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b46680b-e109-4b21-baca-804717d25463
Content-Type: application/json

--- request body ---
{"handle":"qa-20244a83b855","displayName":"QA 20244a83b855","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b46680b-e109-4b21-baca-804717d25463
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Location: /v1/accounts/qa-20244a83b855
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9d99dc03-1c9f-47f8-94b4-27cfe4f0f201","handle":"qa-20244a83b855","displayName":"QA 20244a83b855","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.451562158Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-44bae3f3-87da-4deb-935c-f1e80bd9fad6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44bae3f3-87da-4deb-935c-f1e80bd9fad6
Content-Type: application/json

--- request body ---
{"handle":"qa-0296684343a1","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-44bae3f3-87da-4deb-935c-f1e80bd9fad6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_00954499-a5e9-4ffa-9842-cf1534a8581d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c2d9fadc-c579-4dfc-a9cc-6fd0ac872264

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2d9fadc-c579-4dfc-a9cc-6fd0ac872264
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-20244a83b855","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2d9fadc-c579-4dfc-a9cc-6fd0ac872264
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
Location: /v1/conversations/cnv_42b9cbe0-7693-45a5-8424-f622370142c2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_42b9cbe0-7693-45a5-8424-f622370142c2","subject":"Error contract","status":"open","region":"eu","participants":["qa-0296684343a1","qa-20244a83b855"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.557419409Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-628d3f61-57e7-40c9-afe3-e97d49996125

--- request headers ---
Accept: application/json
X-Fault-Key: 22521e34-5df4-409f-a62d-23d37a34f239
X-Fault: unavailable-once
Idempotency-Key: qa-8101532340da4c80b58cafb569b81af6
X-Correlation-Id: qa-628d3f61-57e7-40c9-afe3-e97d49996125
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-628d3f61-57e7-40c9-afe3-e97d49996125
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-628d3f61-57e7-40c9-afe3-e97d49996125"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6f951444-c5b1-4ab8-bf4a-3f528af8e470

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f951444-c5b1-4ab8-bf4a-3f528af8e470
Content-Type: application/json

--- request body ---
{"handle":"qa-20244a83b855","password":"****"}

--- response: 200 in 67 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f951444-c5b1-4ab8-bf4a-3f528af8e470
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9d99dc03-1c9f-47f8-94b4-27cfe4f0f201"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ad9269f-366b-4246-92e3-cfe2cad6f77f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ad9269f-366b-4246-92e3-cfe2cad6f77f
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ad9269f-366b-4246-92e3-cfe2cad6f77f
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
correlation: qa-2995b118-2fcb-4a93-b74d-620694a8acdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2995b118-2fcb-4a93-b74d-620694a8acdd
Content-Type: application/json

--- request body ---
{"handle":"qa-20244a83b855","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2995b118-2fcb-4a93-b74d-620694a8acdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2995b118-2fcb-4a93-b74d-620694a8acdd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca3c3581-f598-4ef4-912a-84ccb2ac15e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca3c3581-f598-4ef4-912a-84ccb2ac15e8
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca3c3581-f598-4ef4-912a-84ccb2ac15e8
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
correlation: qa-3f140361-dbfb-4e4d-b648-547ca57acb52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f140361-dbfb-4e4d-b648-547ca57acb52
Content-Type: application/json

--- request body ---
{"handle":"qa-0296684343a1","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f140361-dbfb-4e4d-b648-547ca57acb52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3f140361-dbfb-4e4d-b648-547ca57acb52"}
```
