# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-a85214f2-d44c-49c3-80f3-81ea7acc50a1` |
| 2 | `POST /v1/accounts` | 201 | 68 | `qa-1a9eb0bc-2140-4391-a468-efc58b05c3da` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-b12c9054-91cf-45a6-8309-51995a5f50a6` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-804f22bf-9395-4a52-91af-a6da7c9a06e1` |
| 5 | `GET /v1/credits/balance` | 503 | 20 | `qa-0a41ab6e-04c4-44b9-b882-e6bb9113cbd9` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-5cc0535b-cc60-4c37-a481-77f7299e2635` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ef6dd91c-f92f-4c7d-bbb3-b2603232a223` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-0ff7e15b-a4e2-4beb-9270-6f6b7a17f4d6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c8fe37c4-f7f3-4d49-acd2-a65d2eea2808` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-5b307d7e-6796-4421-9d26-72f97ae196e4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a85214f2-d44c-49c3-80f3-81ea7acc50a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a85214f2-d44c-49c3-80f3-81ea7acc50a1
Content-Type: application/json

--- request body ---
{"handle":"qa-de74e06e8fca","displayName":"QA de74e06e8fca","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a85214f2-d44c-49c3-80f3-81ea7acc50a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Location: /v1/accounts/qa-de74e06e8fca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f3500d59-d679-4884-bc5f-cb3ca4583875","handle":"qa-de74e06e8fca","displayName":"QA de74e06e8fca","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.123876314Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1a9eb0bc-2140-4391-a468-efc58b05c3da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a9eb0bc-2140-4391-a468-efc58b05c3da
Content-Type: application/json

--- request body ---
{"handle":"qa-f1e354dabca6","displayName":"QA f1e354dabca6","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a9eb0bc-2140-4391-a468-efc58b05c3da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Location: /v1/accounts/qa-f1e354dabca6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_adec0a11-5a5d-4164-bb1d-a20aa3a0f2bb","handle":"qa-f1e354dabca6","displayName":"QA f1e354dabca6","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.200402961Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b12c9054-91cf-45a6-8309-51995a5f50a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b12c9054-91cf-45a6-8309-51995a5f50a6
Content-Type: application/json

--- request body ---
{"handle":"qa-de74e06e8fca","password":"****"}

--- response: 200 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-b12c9054-91cf-45a6-8309-51995a5f50a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f3500d59-d679-4884-bc5f-cb3ca4583875"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-804f22bf-9395-4a52-91af-a6da7c9a06e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-804f22bf-9395-4a52-91af-a6da7c9a06e1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f1e354dabca6","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-804f22bf-9395-4a52-91af-a6da7c9a06e1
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
Location: /v1/conversations/cnv_29e64bfb-9267-4ea7-ab93-7bd04904f900
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_29e64bfb-9267-4ea7-ab93-7bd04904f900","subject":"Error contract","status":"open","region":"eu","participants":["qa-de74e06e8fca","qa-f1e354dabca6"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.330598140Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-0a41ab6e-04c4-44b9-b882-e6bb9113cbd9

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 182ad389-89ec-4f70-b152-e3c49f1de731
X-Correlation-Id: qa-0a41ab6e-04c4-44b9-b882-e6bb9113cbd9
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a41ab6e-04c4-44b9-b882-e6bb9113cbd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-0a41ab6e-04c4-44b9-b882-e6bb9113cbd9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5cc0535b-cc60-4c37-a481-77f7299e2635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cc0535b-cc60-4c37-a481-77f7299e2635
Content-Type: application/json

--- request body ---
{"handle":"qa-f1e354dabca6","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cc0535b-cc60-4c37-a481-77f7299e2635
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_adec0a11-5a5d-4164-bb1d-a20aa3a0f2bb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ef6dd91c-f92f-4c7d-bbb3-b2603232a223

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef6dd91c-f92f-4c7d-bbb3-b2603232a223
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ef6dd91c-f92f-4c7d-bbb3-b2603232a223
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
correlation: qa-0ff7e15b-a4e2-4beb-9270-6f6b7a17f4d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ff7e15b-a4e2-4beb-9270-6f6b7a17f4d6
Content-Type: application/json

--- request body ---
{"handle":"qa-f1e354dabca6","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ff7e15b-a4e2-4beb-9270-6f6b7a17f4d6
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ff7e15b-a4e2-4beb-9270-6f6b7a17f4d6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8fe37c4-f7f3-4d49-acd2-a65d2eea2808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8fe37c4-f7f3-4d49-acd2-a65d2eea2808
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8fe37c4-f7f3-4d49-acd2-a65d2eea2808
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
correlation: qa-5b307d7e-6796-4421-9d26-72f97ae196e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b307d7e-6796-4421-9d26-72f97ae196e4
Content-Type: application/json

--- request body ---
{"handle":"qa-de74e06e8fca","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b307d7e-6796-4421-9d26-72f97ae196e4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5b307d7e-6796-4421-9d26-72f97ae196e4"}
```
