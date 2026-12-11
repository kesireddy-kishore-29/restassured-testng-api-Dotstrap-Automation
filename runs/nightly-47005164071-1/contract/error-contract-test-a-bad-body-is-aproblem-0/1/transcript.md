# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-7c3550ca-b49c-4b7c-b3ec-6c64dc0d59d3` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-696d4721-4adc-407b-ad29-df569c4ed76c` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-09af15bb-eef3-4449-84e6-c2c93b6de37e` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-abfaffec-1671-4ea9-ad38-eb96ca1bef45` |
| 5 | `POST /v1/auth/token` | 400 | 23 | `qa-1c5b5517-0ccd-43a8-a9de-c38260638cef` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-ff78f5c7-d517-456e-bc7f-7764395cd51f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-b5535625-7aaf-4eaf-b952-1c645bd8383e` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-bef3a3c3-61c3-4a6a-8bb6-2b37729f8fea` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-b7aa2b65-bbed-4146-a13a-d72cbb261058` |
| 10 | `POST /v1/auth/token` | 401 | 32 | `qa-e50c1c1c-29a4-44d1-9f9d-da7d97c574b9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7c3550ca-b49c-4b7c-b3ec-6c64dc0d59d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c3550ca-b49c-4b7c-b3ec-6c64dc0d59d3
Content-Type: application/json

--- request body ---
{"handle":"qa-990eb398c65d","displayName":"QA 990eb398c65d","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c3550ca-b49c-4b7c-b3ec-6c64dc0d59d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-990eb398c65d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_92fe6bb0-406d-4dcb-ad22-fb05846dd7ae","handle":"qa-990eb398c65d","displayName":"QA 990eb398c65d","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.908810416Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-696d4721-4adc-407b-ad29-df569c4ed76c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-696d4721-4adc-407b-ad29-df569c4ed76c
Content-Type: application/json

--- request body ---
{"handle":"qa-bca0e065e445","displayName":"QA bca0e065e445","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-696d4721-4adc-407b-ad29-df569c4ed76c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Location: /v1/accounts/qa-bca0e065e445
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d3108a3-3f12-4165-97a9-c0bd8131e481","handle":"qa-bca0e065e445","displayName":"QA bca0e065e445","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.956941779Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-09af15bb-eef3-4449-84e6-c2c93b6de37e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09af15bb-eef3-4449-84e6-c2c93b6de37e
Content-Type: application/json

--- request body ---
{"handle":"qa-990eb398c65d","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-09af15bb-eef3-4449-84e6-c2c93b6de37e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_92fe6bb0-406d-4dcb-ad22-fb05846dd7ae"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-abfaffec-1671-4ea9-ad38-eb96ca1bef45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abfaffec-1671-4ea9-ad38-eb96ca1bef45
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bca0e065e445","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-abfaffec-1671-4ea9-ad38-eb96ca1bef45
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
Location: /v1/conversations/cnv_f9509a5e-28c2-426a-a245-6c010f8317b6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f9509a5e-28c2-426a-a245-6c010f8317b6","subject":"Error contract","status":"open","region":"eu","participants":["qa-990eb398c65d","qa-bca0e065e445"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.036250880Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-1c5b5517-0ccd-43a8-a9de-c38260638cef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c5b5517-0ccd-43a8-a9de-c38260638cef
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c5b5517-0ccd-43a8-a9de-c38260638cef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-1c5b5517-0ccd-43a8-a9de-c38260638cef"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ff78f5c7-d517-456e-bc7f-7764395cd51f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff78f5c7-d517-456e-bc7f-7764395cd51f
Content-Type: application/json

--- request body ---
{"handle":"qa-bca0e065e445","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff78f5c7-d517-456e-bc7f-7764395cd51f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d3108a3-3f12-4165-97a9-c0bd8131e481"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b5535625-7aaf-4eaf-b952-1c645bd8383e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5535625-7aaf-4eaf-b952-1c645bd8383e
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b5535625-7aaf-4eaf-b952-1c645bd8383e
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
correlation: qa-bef3a3c3-61c3-4a6a-8bb6-2b37729f8fea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bef3a3c3-61c3-4a6a-8bb6-2b37729f8fea
Content-Type: application/json

--- request body ---
{"handle":"qa-bca0e065e445","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bef3a3c3-61c3-4a6a-8bb6-2b37729f8fea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bef3a3c3-61c3-4a6a-8bb6-2b37729f8fea"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b7aa2b65-bbed-4146-a13a-d72cbb261058

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7aa2b65-bbed-4146-a13a-d72cbb261058
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b7aa2b65-bbed-4146-a13a-d72cbb261058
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
correlation: qa-e50c1c1c-29a4-44d1-9f9d-da7d97c574b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e50c1c1c-29a4-44d1-9f9d-da7d97c574b9
Content-Type: application/json

--- request body ---
{"handle":"qa-990eb398c65d","password":"****"}

--- response: 401 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e50c1c1c-29a4-44d1-9f9d-da7d97c574b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e50c1c1c-29a4-44d1-9f9d-da7d97c574b9"}
```
