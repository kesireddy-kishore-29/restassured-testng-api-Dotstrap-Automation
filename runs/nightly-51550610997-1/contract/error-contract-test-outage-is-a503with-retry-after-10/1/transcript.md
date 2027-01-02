# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-14a6fa75-c48f-43ba-b2b4-907ea8b6afe4` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-283aacd4-9320-4ccd-9fdb-7b09dc7f9629` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-b87db35a-5fa8-4a8a-8f3b-8dea41606810` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-4350a13a-dafc-4744-a1ec-8460c09490ff` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 17 | `qa-5aa0d8ff-44b9-4584-88e6-bb1b888adf91` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-30ca08c6-75e6-419d-9d75-d566a85b152e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-5ac987a9-7f27-4a54-823e-ad0a42265191` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-f5206a28-853b-4f97-b597-191be343347a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-48728b98-3b8d-4f35-b7bd-901e87535b79` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-20e35e16-28f4-4842-b5c8-0c5e072a1d4d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-14a6fa75-c48f-43ba-b2b4-907ea8b6afe4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14a6fa75-c48f-43ba-b2b4-907ea8b6afe4
Content-Type: application/json

--- request body ---
{"handle":"qa-1a19f3983cb0","displayName":"QA 1a19f3983cb0","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-14a6fa75-c48f-43ba-b2b4-907ea8b6afe4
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
Location: /v1/accounts/qa-1a19f3983cb0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c833185-ab3b-4d65-8610-0017aa7e5341","handle":"qa-1a19f3983cb0","displayName":"QA 1a19f3983cb0","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.200628088Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-283aacd4-9320-4ccd-9fdb-7b09dc7f9629

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-283aacd4-9320-4ccd-9fdb-7b09dc7f9629
Content-Type: application/json

--- request body ---
{"handle":"qa-fc83b29864df","displayName":"QA fc83b29864df","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-283aacd4-9320-4ccd-9fdb-7b09dc7f9629
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Location: /v1/accounts/qa-fc83b29864df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e0d2d66-ebe2-45ad-bb8e-96539668d8bf","handle":"qa-fc83b29864df","displayName":"QA fc83b29864df","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.246919548Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b87db35a-5fa8-4a8a-8f3b-8dea41606810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b87db35a-5fa8-4a8a-8f3b-8dea41606810
Content-Type: application/json

--- request body ---
{"handle":"qa-1a19f3983cb0","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b87db35a-5fa8-4a8a-8f3b-8dea41606810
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c833185-ab3b-4d65-8610-0017aa7e5341"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4350a13a-dafc-4744-a1ec-8460c09490ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4350a13a-dafc-4744-a1ec-8460c09490ff
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fc83b29864df","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4350a13a-dafc-4744-a1ec-8460c09490ff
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
Location: /v1/conversations/cnv_cf7726b5-478d-477c-89f3-09ed6d1d4a91
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cf7726b5-478d-477c-89f3-09ed6d1d4a91","subject":"Error contract","status":"open","region":"eu","participants":["qa-1a19f3983cb0","qa-fc83b29864df"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.323726106Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_cf7726b5-478d-477c-89f3-09ed6d1d4a91/messages
correlation: qa-5aa0d8ff-44b9-4584-88e6-bb1b888adf91

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 22d49f1d-a7a0-4a95-aece-473105d2393e
X-Correlation-Id: qa-5aa0d8ff-44b9-4584-88e6-bb1b888adf91
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5aa0d8ff-44b9-4584-88e6-bb1b888adf91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_cf7726b5-478d-477c-89f3-09ed6d1d4a91/messages","correlationId":"qa-5aa0d8ff-44b9-4584-88e6-bb1b888adf91"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-30ca08c6-75e6-419d-9d75-d566a85b152e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30ca08c6-75e6-419d-9d75-d566a85b152e
Content-Type: application/json

--- request body ---
{"handle":"qa-fc83b29864df","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-30ca08c6-75e6-419d-9d75-d566a85b152e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e0d2d66-ebe2-45ad-bb8e-96539668d8bf"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ac987a9-7f27-4a54-823e-ad0a42265191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ac987a9-7f27-4a54-823e-ad0a42265191
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ac987a9-7f27-4a54-823e-ad0a42265191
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
correlation: qa-f5206a28-853b-4f97-b597-191be343347a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5206a28-853b-4f97-b597-191be343347a
Content-Type: application/json

--- request body ---
{"handle":"qa-fc83b29864df","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5206a28-853b-4f97-b597-191be343347a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f5206a28-853b-4f97-b597-191be343347a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48728b98-3b8d-4f35-b7bd-901e87535b79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48728b98-3b8d-4f35-b7bd-901e87535b79
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48728b98-3b8d-4f35-b7bd-901e87535b79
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
correlation: qa-20e35e16-28f4-4842-b5c8-0c5e072a1d4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20e35e16-28f4-4842-b5c8-0c5e072a1d4d
Content-Type: application/json

--- request body ---
{"handle":"qa-1a19f3983cb0","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20e35e16-28f4-4842-b5c8-0c5e072a1d4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20e35e16-28f4-4842-b5c8-0c5e072a1d4d"}
```
