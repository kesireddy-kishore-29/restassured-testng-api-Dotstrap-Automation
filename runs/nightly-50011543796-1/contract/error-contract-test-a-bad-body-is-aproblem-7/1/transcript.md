# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-4dd0bf24-dd37-49cb-b046-02acffa20661` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-10d6cc5d-7238-4aec-8f42-d573a5985422` |
| 3 | `POST /v1/auth/token` | 200 | 60 | `qa-6f2b16f3-089b-4180-a60e-cb78356ca04a` |
| 4 | `POST /v1/conversations` | 201 | 31 | `qa-d30b882f-b8d4-41aa-bab8-ed495b788625` |
| 5 | `PATCH /v1/accounts/me` | 415 | 31 | `qa-b21b1246-d977-4e70-9cd1-357b364fa6e8` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-fb3f9a13-d16a-4d52-947e-b6ff72a1e4a7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-b454c4c0-7cd8-48b8-946c-451b30d10323` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-746bce86-ec96-4ac8-ac99-31471cca3fba` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-e3a535dc-2019-45b7-a260-aae290958154` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-032e8d95-7b23-42b2-8534-57dd2f1ff5c7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4dd0bf24-dd37-49cb-b046-02acffa20661

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dd0bf24-dd37-49cb-b046-02acffa20661
Content-Type: application/json

--- request body ---
{"handle":"qa-97c4d0021f4c","displayName":"QA 97c4d0021f4c","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dd0bf24-dd37-49cb-b046-02acffa20661
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Location: /v1/accounts/qa-97c4d0021f4c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_529f8883-7033-444f-80af-b4e30df002b0","handle":"qa-97c4d0021f4c","displayName":"QA 97c4d0021f4c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.584386550Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-10d6cc5d-7238-4aec-8f42-d573a5985422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d6cc5d-7238-4aec-8f42-d573a5985422
Content-Type: application/json

--- request body ---
{"handle":"qa-01631862ea94","displayName":"QA 01631862ea94","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-10d6cc5d-7238-4aec-8f42-d573a5985422
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Location: /v1/accounts/qa-01631862ea94
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ec97623-5b4a-4d7d-bdd5-888d64d6425a","handle":"qa-01631862ea94","displayName":"QA 01631862ea94","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.735418370Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6f2b16f3-089b-4180-a60e-cb78356ca04a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f2b16f3-089b-4180-a60e-cb78356ca04a
Content-Type: application/json

--- request body ---
{"handle":"qa-97c4d0021f4c","password":"****"}

--- response: 200 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f2b16f3-089b-4180-a60e-cb78356ca04a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_529f8883-7033-444f-80af-b4e30df002b0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d30b882f-b8d4-41aa-bab8-ed495b788625

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d30b882f-b8d4-41aa-bab8-ed495b788625
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-01631862ea94","subject":"Error contract","message":"Hi"}

--- response: 201 in 31 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-d30b882f-b8d4-41aa-bab8-ed495b788625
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
Location: /v1/conversations/cnv_e29412ee-3249-4105-a3bb-c91653a93051
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e29412ee-3249-4105-a3bb-c91653a93051","subject":"Error contract","status":"open","region":"eu","participants":["qa-97c4d0021f4c","qa-01631862ea94"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.930865818Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-b21b1246-d977-4e70-9cd1-357b364fa6e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b21b1246-d977-4e70-9cd1-357b364fa6e8
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 31 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b21b1246-d977-4e70-9cd1-357b364fa6e8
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-b21b1246-d977-4e70-9cd1-357b364fa6e8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fb3f9a13-d16a-4d52-947e-b6ff72a1e4a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb3f9a13-d16a-4d52-947e-b6ff72a1e4a7
Content-Type: application/json

--- request body ---
{"handle":"qa-01631862ea94","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb3f9a13-d16a-4d52-947e-b6ff72a1e4a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ec97623-5b4a-4d7d-bdd5-888d64d6425a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b454c4c0-7cd8-48b8-946c-451b30d10323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b454c4c0-7cd8-48b8-946c-451b30d10323
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b454c4c0-7cd8-48b8-946c-451b30d10323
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
correlation: qa-746bce86-ec96-4ac8-ac99-31471cca3fba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-746bce86-ec96-4ac8-ac99-31471cca3fba
Content-Type: application/json

--- request body ---
{"handle":"qa-01631862ea94","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-746bce86-ec96-4ac8-ac99-31471cca3fba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-746bce86-ec96-4ac8-ac99-31471cca3fba"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e3a535dc-2019-45b7-a260-aae290958154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3a535dc-2019-45b7-a260-aae290958154
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e3a535dc-2019-45b7-a260-aae290958154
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
correlation: qa-032e8d95-7b23-42b2-8534-57dd2f1ff5c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-032e8d95-7b23-42b2-8534-57dd2f1ff5c7
Content-Type: application/json

--- request body ---
{"handle":"qa-97c4d0021f4c","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-032e8d95-7b23-42b2-8534-57dd2f1ff5c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-032e8d95-7b23-42b2-8534-57dd2f1ff5c7"}
```
