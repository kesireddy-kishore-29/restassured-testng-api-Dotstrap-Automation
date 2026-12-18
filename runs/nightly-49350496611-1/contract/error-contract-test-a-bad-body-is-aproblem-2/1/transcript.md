# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-279af36d-86a8-4968-8d62-a2427597b1ea` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-dabf5d0b-fc40-4bfb-8004-c64466dedd6a` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-9e859b37-120f-4029-acc3-eaac933fbeb6` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-f87f1918-b39c-435a-9d32-dc10ad2ad0b4` |
| 5 | `POST /v1/auth/token` | 422 | 97 | `qa-ca9978c2-4379-40aa-ab1e-3dd1e1cd3e51` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-08a0c4f2-3f75-4c0b-adbe-6986707a0990` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-b9f94f83-e81c-41e3-8d18-e477d507cae9` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-9c724a57-f8e7-449f-a54c-881c41207cee` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-350ce77c-722d-42cc-a6f6-f4f05ad247d5` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-ed96e477-5ed1-47f1-b927-de7d2b96f72d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-279af36d-86a8-4968-8d62-a2427597b1ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-279af36d-86a8-4968-8d62-a2427597b1ea
Content-Type: application/json

--- request body ---
{"handle":"qa-f28d26f51bca","displayName":"QA f28d26f51bca","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-279af36d-86a8-4968-8d62-a2427597b1ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Location: /v1/accounts/qa-f28d26f51bca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_155f6511-5598-429b-a3b6-3e61af33c8a1","handle":"qa-f28d26f51bca","displayName":"QA f28d26f51bca","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.947363672Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dabf5d0b-fc40-4bfb-8004-c64466dedd6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dabf5d0b-fc40-4bfb-8004-c64466dedd6a
Content-Type: application/json

--- request body ---
{"handle":"qa-5d125a1ac353","displayName":"QA 5d125a1ac353","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dabf5d0b-fc40-4bfb-8004-c64466dedd6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Location: /v1/accounts/qa-5d125a1ac353
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9b4c22ef-3d65-45fe-bddd-382bf208d4ed","handle":"qa-5d125a1ac353","displayName":"QA 5d125a1ac353","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.998085382Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9e859b37-120f-4029-acc3-eaac933fbeb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e859b37-120f-4029-acc3-eaac933fbeb6
Content-Type: application/json

--- request body ---
{"handle":"qa-f28d26f51bca","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e859b37-120f-4029-acc3-eaac933fbeb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_155f6511-5598-429b-a3b6-3e61af33c8a1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f87f1918-b39c-435a-9d32-dc10ad2ad0b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f87f1918-b39c-435a-9d32-dc10ad2ad0b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5d125a1ac353","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f87f1918-b39c-435a-9d32-dc10ad2ad0b4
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
Location: /v1/conversations/cnv_8f9819d2-c9ce-4a22-a8b3-1aebf68ac1af
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8f9819d2-c9ce-4a22-a8b3-1aebf68ac1af","subject":"Error contract","status":"open","region":"eu","participants":["qa-f28d26f51bca","qa-5d125a1ac353"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.058651060Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-ca9978c2-4379-40aa-ab1e-3dd1e1cd3e51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca9978c2-4379-40aa-ab1e-3dd1e1cd3e51
Content-Type: application/json

--- request body ---
{"handle":"qa-f28d26f51bca","password":"****","ttlSeconds":0}

--- response: 422 in 97 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca9978c2-4379-40aa-ab1e-3dd1e1cd3e51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-ca9978c2-4379-40aa-ab1e-3dd1e1cd3e51","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-08a0c4f2-3f75-4c0b-adbe-6986707a0990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08a0c4f2-3f75-4c0b-adbe-6986707a0990
Content-Type: application/json

--- request body ---
{"handle":"qa-5d125a1ac353","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-08a0c4f2-3f75-4c0b-adbe-6986707a0990
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9b4c22ef-3d65-45fe-bddd-382bf208d4ed"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9f94f83-e81c-41e3-8d18-e477d507cae9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9f94f83-e81c-41e3-8d18-e477d507cae9
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9f94f83-e81c-41e3-8d18-e477d507cae9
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
correlation: qa-9c724a57-f8e7-449f-a54c-881c41207cee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c724a57-f8e7-449f-a54c-881c41207cee
Content-Type: application/json

--- request body ---
{"handle":"qa-5d125a1ac353","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c724a57-f8e7-449f-a54c-881c41207cee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c724a57-f8e7-449f-a54c-881c41207cee"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-350ce77c-722d-42cc-a6f6-f4f05ad247d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-350ce77c-722d-42cc-a6f6-f4f05ad247d5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-350ce77c-722d-42cc-a6f6-f4f05ad247d5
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
correlation: qa-ed96e477-5ed1-47f1-b927-de7d2b96f72d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed96e477-5ed1-47f1-b927-de7d2b96f72d
Content-Type: application/json

--- request body ---
{"handle":"qa-f28d26f51bca","password":"****"}

--- response: 401 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed96e477-5ed1-47f1-b927-de7d2b96f72d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed96e477-5ed1-47f1-b927-de7d2b96f72d"}
```
