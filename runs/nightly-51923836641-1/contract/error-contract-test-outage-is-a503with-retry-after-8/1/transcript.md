# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-9f9e224a-9a38-49ee-9865-75b8ddb14e72` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-85e6ff0c-8029-49f8-a472-641e3ee69bfc` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-ad6dfca6-c4a8-4c44-a14f-2bdad42da85a` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-889794e2-b609-4178-a637-3448a60d4146` |
| 5 | `GET /v1/conversations/{id}` | 503 | 33 | `qa-b39a6dec-80dd-46df-a43c-310843c8b221` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-e0113982-461f-4d66-a262-97996fcdc6d8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-2f60aef1-61f8-462a-97c7-86df7c19f9da` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-7216b276-346a-447b-a609-eb1279b3f465` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-b4ede6d5-f9e7-4b03-8720-367833bf7f43` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-370eb8b4-ed34-4f6a-a3f4-a9571bbe94f8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9f9e224a-9a38-49ee-9865-75b8ddb14e72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f9e224a-9a38-49ee-9865-75b8ddb14e72
Content-Type: application/json

--- request body ---
{"handle":"qa-b2da3929a2d6","displayName":"QA b2da3929a2d6","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f9e224a-9a38-49ee-9865-75b8ddb14e72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Location: /v1/accounts/qa-b2da3929a2d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_69603cdb-6741-4996-9dec-8f14f51c4c60","handle":"qa-b2da3929a2d6","displayName":"QA b2da3929a2d6","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.407016759Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-85e6ff0c-8029-49f8-a472-641e3ee69bfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85e6ff0c-8029-49f8-a472-641e3ee69bfc
Content-Type: application/json

--- request body ---
{"handle":"qa-af16f74e9464","displayName":"QA af16f74e9464","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-85e6ff0c-8029-49f8-a472-641e3ee69bfc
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
Location: /v1/accounts/qa-af16f74e9464
X-Served-Region: eu
Content-Length: 181

{"id":"acc_92e32ac8-c5a6-4c81-9824-831a6901d053","handle":"qa-af16f74e9464","displayName":"QA af16f74e9464","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.461853955Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ad6dfca6-c4a8-4c44-a14f-2bdad42da85a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad6dfca6-c4a8-4c44-a14f-2bdad42da85a
Content-Type: application/json

--- request body ---
{"handle":"qa-b2da3929a2d6","password":"****"}

--- response: 200 in 43 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad6dfca6-c4a8-4c44-a14f-2bdad42da85a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_69603cdb-6741-4996-9dec-8f14f51c4c60"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-889794e2-b609-4178-a637-3448a60d4146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-889794e2-b609-4178-a637-3448a60d4146
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-af16f74e9464","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-889794e2-b609-4178-a637-3448a60d4146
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
Location: /v1/conversations/cnv_5d85e07c-bfa7-4bd2-a566-288388f10027
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5d85e07c-bfa7-4bd2-a566-288388f10027","subject":"Error contract","status":"open","region":"eu","participants":["qa-b2da3929a2d6","qa-af16f74e9464"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.562267176Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_5d85e07c-bfa7-4bd2-a566-288388f10027
correlation: qa-b39a6dec-80dd-46df-a43c-310843c8b221

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 0ceb7e47-4531-4179-96dd-3afba5483fa9
X-Correlation-Id: qa-b39a6dec-80dd-46df-a43c-310843c8b221
Content-Type: application/json

--- response: 503 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b39a6dec-80dd-46df-a43c-310843c8b221
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_5d85e07c-bfa7-4bd2-a566-288388f10027","correlationId":"qa-b39a6dec-80dd-46df-a43c-310843c8b221"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e0113982-461f-4d66-a262-97996fcdc6d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0113982-461f-4d66-a262-97996fcdc6d8
Content-Type: application/json

--- request body ---
{"handle":"qa-af16f74e9464","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0113982-461f-4d66-a262-97996fcdc6d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_92e32ac8-c5a6-4c81-9824-831a6901d053"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2f60aef1-61f8-462a-97c7-86df7c19f9da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f60aef1-61f8-462a-97c7-86df7c19f9da
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2f60aef1-61f8-462a-97c7-86df7c19f9da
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
correlation: qa-7216b276-346a-447b-a609-eb1279b3f465

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7216b276-346a-447b-a609-eb1279b3f465
Content-Type: application/json

--- request body ---
{"handle":"qa-af16f74e9464","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7216b276-346a-447b-a609-eb1279b3f465
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7216b276-346a-447b-a609-eb1279b3f465"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4ede6d5-f9e7-4b03-8720-367833bf7f43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ede6d5-f9e7-4b03-8720-367833bf7f43
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4ede6d5-f9e7-4b03-8720-367833bf7f43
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
correlation: qa-370eb8b4-ed34-4f6a-a3f4-a9571bbe94f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-370eb8b4-ed34-4f6a-a3f4-a9571bbe94f8
Content-Type: application/json

--- request body ---
{"handle":"qa-b2da3929a2d6","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-370eb8b4-ed34-4f6a-a3f4-a9571bbe94f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-370eb8b4-ed34-4f6a-a3f4-a9571bbe94f8"}
```
