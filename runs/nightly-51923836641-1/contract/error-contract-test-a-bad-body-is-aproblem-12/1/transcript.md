# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-edc99422-e76e-42d8-b9f5-46176f796057` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-d621abba-a8f5-4716-babb-94e09365770a` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-9c251c1d-de86-4415-aba8-9cb664411c82` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-d34b4ee1-5a83-480a-aa75-3b6c332f01fd` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 11 | `qa-b40deda7-6c51-4393-980a-6afebfaaf862` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-2b4f4f4b-0382-4c60-956e-6c302c3b457f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-87d9dc9e-2c07-49e7-9a37-081d0825be81` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-4e125927-0614-47e5-8a86-900abf8f0112` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-a170c32d-d837-412a-bf1d-9babec813a8d` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-aab6bffb-615e-45a8-bb5f-e6ffacfe2d0a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-edc99422-e76e-42d8-b9f5-46176f796057

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edc99422-e76e-42d8-b9f5-46176f796057
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0b8ffe7083","displayName":"QA 5f0b8ffe7083","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-edc99422-e76e-42d8-b9f5-46176f796057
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
Location: /v1/accounts/qa-5f0b8ffe7083
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c9a2144-b03d-4094-9600-8e895981c771","handle":"qa-5f0b8ffe7083","displayName":"QA 5f0b8ffe7083","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.870330045Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d621abba-a8f5-4716-babb-94e09365770a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d621abba-a8f5-4716-babb-94e09365770a
Content-Type: application/json

--- request body ---
{"handle":"qa-9d66fceb3601","displayName":"QA 9d66fceb3601","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d621abba-a8f5-4716-babb-94e09365770a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Location: /v1/accounts/qa-9d66fceb3601
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a9cf362-88f8-4664-9cbc-0e8c19a0ed0e","handle":"qa-9d66fceb3601","displayName":"QA 9d66fceb3601","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.906811806Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9c251c1d-de86-4415-aba8-9cb664411c82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c251c1d-de86-4415-aba8-9cb664411c82
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0b8ffe7083","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c251c1d-de86-4415-aba8-9cb664411c82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c9a2144-b03d-4094-9600-8e895981c771"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d34b4ee1-5a83-480a-aa75-3b6c332f01fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d34b4ee1-5a83-480a-aa75-3b6c332f01fd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9d66fceb3601","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d34b4ee1-5a83-480a-aa75-3b6c332f01fd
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
Location: /v1/conversations/cnv_fe8774ea-25bf-415b-bcd0-a791198c2fe2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fe8774ea-25bf-415b-bcd0-a791198c2fe2","subject":"Error contract","status":"open","region":"eu","participants":["qa-5f0b8ffe7083","qa-9d66fceb3601"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.969818008Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_fe8774ea-25bf-415b-bcd0-a791198c2fe2/messages
correlation: qa-b40deda7-6c51-4393-980a-6afebfaaf862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b40deda7-6c51-4393-980a-6afebfaaf862
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b40deda7-6c51-4393-980a-6afebfaaf862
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_fe8774ea-25bf-415b-bcd0-a791198c2fe2/messages","correlationId":"qa-b40deda7-6c51-4393-980a-6afebfaaf862"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2b4f4f4b-0382-4c60-956e-6c302c3b457f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b4f4f4b-0382-4c60-956e-6c302c3b457f
Content-Type: application/json

--- request body ---
{"handle":"qa-9d66fceb3601","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b4f4f4b-0382-4c60-956e-6c302c3b457f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a9cf362-88f8-4664-9cbc-0e8c19a0ed0e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87d9dc9e-2c07-49e7-9a37-081d0825be81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87d9dc9e-2c07-49e7-9a37-081d0825be81
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87d9dc9e-2c07-49e7-9a37-081d0825be81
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
correlation: qa-4e125927-0614-47e5-8a86-900abf8f0112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e125927-0614-47e5-8a86-900abf8f0112
Content-Type: application/json

--- request body ---
{"handle":"qa-9d66fceb3601","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e125927-0614-47e5-8a86-900abf8f0112
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e125927-0614-47e5-8a86-900abf8f0112"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a170c32d-d837-412a-bf1d-9babec813a8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a170c32d-d837-412a-bf1d-9babec813a8d
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a170c32d-d837-412a-bf1d-9babec813a8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-aab6bffb-615e-45a8-bb5f-e6ffacfe2d0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aab6bffb-615e-45a8-bb5f-e6ffacfe2d0a
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0b8ffe7083","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aab6bffb-615e-45a8-bb5f-e6ffacfe2d0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aab6bffb-615e-45a8-bb5f-e6ffacfe2d0a"}
```
