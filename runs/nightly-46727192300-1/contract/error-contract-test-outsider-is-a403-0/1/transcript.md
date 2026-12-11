# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-c8cb12ba-ec49-45fe-ac70-16a0d525fb54` |
| 2 | `POST /v1/accounts` | 201 | 68 | `qa-1660cbf7-3bc7-4a5a-96ae-5e88c1b25374` |
| 3 | `POST /v1/accounts` | 201 | 39 | `qa-30511e71-f9f6-4e76-bfb0-809e859327ae` |
| 4 | `POST /v1/auth/token` | 200 | 38 | `qa-81a23a1c-bb2c-4acb-9f61-9f403d07dc49` |
| 5 | `POST /v1/conversations` | 201 | 17 | `qa-ac6bdaac-f746-4834-b4ee-91d5221db27c` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-b07a8e57-7ac5-439e-89b4-8c210a9d900e` |
| 7 | `GET /v1/conversations/{id}` | 403 | 16 | `qa-30259349-85ee-4fd5-83c1-3d461b5ff228` |
| 8 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-1ed5d5d5-f5ee-4ca2-b85f-68701c463244` |
| 9 | `POST /v1/auth/token` | 401 | 35 | `qa-e9a379c0-5ffc-42f8-91a5-1b11194131ba` |
| 10 | `POST /v1/auth/token` | 200 | 37 | `qa-2382dc41-1941-4ef3-abc4-861bb30be9d1` |
| 11 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-de38e43b-bc9c-4352-b2a3-a6b22589d1d9` |
| 12 | `POST /v1/auth/token` | 401 | 28 | `qa-938fc384-9c09-4b4b-b4c6-f8b2ff6856bb` |
| 13 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-c1fe8c73-951e-41d3-b4ce-95ba63f87fb3` |
| 14 | `POST /v1/auth/token` | 401 | 23 | `qa-3203e337-5206-478e-a502-b476a680bb8d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c8cb12ba-ec49-45fe-ac70-16a0d525fb54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8cb12ba-ec49-45fe-ac70-16a0d525fb54
Content-Type: application/json

--- request body ---
{"handle":"qa-a71d7d8be023","displayName":"QA a71d7d8be023","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8cb12ba-ec49-45fe-ac70-16a0d525fb54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Location: /v1/accounts/qa-a71d7d8be023
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce0b844a-8ea9-4d11-8c55-b923db6f665d","handle":"qa-a71d7d8be023","displayName":"QA a71d7d8be023","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.152554148Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1660cbf7-3bc7-4a5a-96ae-5e88c1b25374

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1660cbf7-3bc7-4a5a-96ae-5e88c1b25374
Content-Type: application/json

--- request body ---
{"handle":"qa-652d2c51970a","displayName":"QA 652d2c51970a","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1660cbf7-3bc7-4a5a-96ae-5e88c1b25374
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Location: /v1/accounts/qa-652d2c51970a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d242922b-2eb9-45b6-aaa9-a6819e83c41f","handle":"qa-652d2c51970a","displayName":"QA 652d2c51970a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.253195344Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-30511e71-f9f6-4e76-bfb0-809e859327ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30511e71-f9f6-4e76-bfb0-809e859327ae
Content-Type: application/json

--- request body ---
{"handle":"qa-effb54e53f76","displayName":"QA effb54e53f76","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-30511e71-f9f6-4e76-bfb0-809e859327ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Location: /v1/accounts/qa-effb54e53f76
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7cb189bf-12ea-43d6-a87e-2c51db784065","handle":"qa-effb54e53f76","displayName":"QA effb54e53f76","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.333392678Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-81a23a1c-bb2c-4acb-9f61-9f403d07dc49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81a23a1c-bb2c-4acb-9f61-9f403d07dc49
Content-Type: application/json

--- request body ---
{"handle":"qa-a71d7d8be023","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-81a23a1c-bb2c-4acb-9f61-9f403d07dc49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce0b844a-8ea9-4d11-8c55-b923db6f665d"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ac6bdaac-f746-4834-b4ee-91d5221db27c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac6bdaac-f746-4834-b4ee-91d5221db27c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-652d2c51970a","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac6bdaac-f746-4834-b4ee-91d5221db27c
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
Location: /v1/conversations/cnv_c24e0a20-2ee2-463f-bd23-375377f87216
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c24e0a20-2ee2-463f-bd23-375377f87216","subject":"Error contract","status":"open","region":"eu","participants":["qa-a71d7d8be023","qa-652d2c51970a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.432276683Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b07a8e57-7ac5-439e-89b4-8c210a9d900e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b07a8e57-7ac5-439e-89b4-8c210a9d900e
Content-Type: application/json

--- request body ---
{"handle":"qa-effb54e53f76","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b07a8e57-7ac5-439e-89b4-8c210a9d900e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7cb189bf-12ea-43d6-a87e-2c51db784065"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_c24e0a20-2ee2-463f-bd23-375377f87216
correlation: qa-30259349-85ee-4fd5-83c1-3d461b5ff228

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30259349-85ee-4fd5-83c1-3d461b5ff228
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30259349-85ee-4fd5-83c1-3d461b5ff228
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c24e0a20-2ee2-463f-bd23-375377f87216","correlationId":"qa-30259349-85ee-4fd5-83c1-3d461b5ff228"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ed5d5d5-f5ee-4ca2-b85f-68701c463244

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ed5d5d5-f5ee-4ca2-b85f-68701c463244
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ed5d5d5-f5ee-4ca2-b85f-68701c463244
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
correlation: qa-e9a379c0-5ffc-42f8-91a5-1b11194131ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9a379c0-5ffc-42f8-91a5-1b11194131ba
Content-Type: application/json

--- request body ---
{"handle":"qa-effb54e53f76","password":"****"}

--- response: 401 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9a379c0-5ffc-42f8-91a5-1b11194131ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e9a379c0-5ffc-42f8-91a5-1b11194131ba"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2382dc41-1941-4ef3-abc4-861bb30be9d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2382dc41-1941-4ef3-abc4-861bb30be9d1
Content-Type: application/json

--- request body ---
{"handle":"qa-652d2c51970a","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2382dc41-1941-4ef3-abc4-861bb30be9d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d242922b-2eb9-45b6-aaa9-a6819e83c41f"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-de38e43b-bc9c-4352-b2a3-a6b22589d1d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de38e43b-bc9c-4352-b2a3-a6b22589d1d9
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-de38e43b-bc9c-4352-b2a3-a6b22589d1d9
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
correlation: qa-938fc384-9c09-4b4b-b4c6-f8b2ff6856bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-938fc384-9c09-4b4b-b4c6-f8b2ff6856bb
Content-Type: application/json

--- request body ---
{"handle":"qa-652d2c51970a","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-938fc384-9c09-4b4b-b4c6-f8b2ff6856bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-938fc384-9c09-4b4b-b4c6-f8b2ff6856bb"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1fe8c73-951e-41d3-b4ce-95ba63f87fb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1fe8c73-951e-41d3-b4ce-95ba63f87fb3
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1fe8c73-951e-41d3-b4ce-95ba63f87fb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-3203e337-5206-478e-a502-b476a680bb8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3203e337-5206-478e-a502-b476a680bb8d
Content-Type: application/json

--- request body ---
{"handle":"qa-a71d7d8be023","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3203e337-5206-478e-a502-b476a680bb8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3203e337-5206-478e-a502-b476a680bb8d"}
```
