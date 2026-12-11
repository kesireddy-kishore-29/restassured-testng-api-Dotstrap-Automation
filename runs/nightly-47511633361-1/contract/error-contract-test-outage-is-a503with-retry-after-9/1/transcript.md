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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-6e0a2c32-d21b-4c0e-ad71-b8f0d1ef76dd` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-5494b419-9c1d-4308-89f1-d4fb550d2157` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-91868911-5569-48f6-85fa-69485f88ed89` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-b2d2ae43-fddf-4096-90db-462474307166` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 13 | `qa-49eb6d6d-812f-43d4-939e-7d152eac5f2c` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-afbb59a4-6b9e-44da-92da-031e50a52ca1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-7d945b40-635a-4eed-8a49-055337d4e972` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-87ee60d2-2727-4c86-a99f-125145b85fb2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-996bdacc-4be8-4a3d-9c45-a94aad435829` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-e6f06eee-421a-42ec-b2cc-85eed1cfbeb1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6e0a2c32-d21b-4c0e-ad71-b8f0d1ef76dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e0a2c32-d21b-4c0e-ad71-b8f0d1ef76dd
Content-Type: application/json

--- request body ---
{"handle":"qa-ab0889624bd3","displayName":"QA ab0889624bd3","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e0a2c32-d21b-4c0e-ad71-b8f0d1ef76dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-ab0889624bd3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_158d7176-43c1-419c-8f59-34fcb38df148","handle":"qa-ab0889624bd3","displayName":"QA ab0889624bd3","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.998900601Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5494b419-9c1d-4308-89f1-d4fb550d2157

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5494b419-9c1d-4308-89f1-d4fb550d2157
Content-Type: application/json

--- request body ---
{"handle":"qa-e35484b19007","displayName":"QA e35484b19007","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5494b419-9c1d-4308-89f1-d4fb550d2157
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
Location: /v1/accounts/qa-e35484b19007
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c6226c2-3e25-4810-bb4f-eedd98e6becc","handle":"qa-e35484b19007","displayName":"QA e35484b19007","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.031803223Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-91868911-5569-48f6-85fa-69485f88ed89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91868911-5569-48f6-85fa-69485f88ed89
Content-Type: application/json

--- request body ---
{"handle":"qa-ab0889624bd3","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-91868911-5569-48f6-85fa-69485f88ed89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_158d7176-43c1-419c-8f59-34fcb38df148"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b2d2ae43-fddf-4096-90db-462474307166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d2ae43-fddf-4096-90db-462474307166
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e35484b19007","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2d2ae43-fddf-4096-90db-462474307166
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
Location: /v1/conversations/cnv_9ed14169-7098-4a48-ab16-9c740cf0a360
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9ed14169-7098-4a48-ab16-9c740cf0a360","subject":"Error contract","status":"open","region":"eu","participants":["qa-ab0889624bd3","qa-e35484b19007"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.081652659Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_9ed14169-7098-4a48-ab16-9c740cf0a360/messages
correlation: qa-49eb6d6d-812f-43d4-939e-7d152eac5f2c

--- request headers ---
Accept: application/json
X-Fault-Key: f7b3e57d-7037-45cc-8ff9-2526ac2f88c2
X-Fault: unavailable-once
X-Correlation-Id: qa-49eb6d6d-812f-43d4-939e-7d152eac5f2c
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49eb6d6d-812f-43d4-939e-7d152eac5f2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9ed14169-7098-4a48-ab16-9c740cf0a360/messages","correlationId":"qa-49eb6d6d-812f-43d4-939e-7d152eac5f2c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-afbb59a4-6b9e-44da-92da-031e50a52ca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afbb59a4-6b9e-44da-92da-031e50a52ca1
Content-Type: application/json

--- request body ---
{"handle":"qa-e35484b19007","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-afbb59a4-6b9e-44da-92da-031e50a52ca1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c6226c2-3e25-4810-bb4f-eedd98e6becc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7d945b40-635a-4eed-8a49-055337d4e972

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d945b40-635a-4eed-8a49-055337d4e972
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7d945b40-635a-4eed-8a49-055337d4e972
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
correlation: qa-87ee60d2-2727-4c86-a99f-125145b85fb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87ee60d2-2727-4c86-a99f-125145b85fb2
Content-Type: application/json

--- request body ---
{"handle":"qa-e35484b19007","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87ee60d2-2727-4c86-a99f-125145b85fb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87ee60d2-2727-4c86-a99f-125145b85fb2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-996bdacc-4be8-4a3d-9c45-a94aad435829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-996bdacc-4be8-4a3d-9c45-a94aad435829
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-996bdacc-4be8-4a3d-9c45-a94aad435829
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
correlation: qa-e6f06eee-421a-42ec-b2cc-85eed1cfbeb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6f06eee-421a-42ec-b2cc-85eed1cfbeb1
Content-Type: application/json

--- request body ---
{"handle":"qa-ab0889624bd3","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e6f06eee-421a-42ec-b2cc-85eed1cfbeb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e6f06eee-421a-42ec-b2cc-85eed1cfbeb1"}
```
