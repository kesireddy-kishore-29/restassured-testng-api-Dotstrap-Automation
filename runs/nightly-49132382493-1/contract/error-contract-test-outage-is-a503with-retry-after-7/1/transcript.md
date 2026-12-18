# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 92 | `qa-b46ad1e4-7369-45d9-8116-c65f3dbe6950` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-6a941f1b-3d75-485a-8646-565b658be2a7` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-2db82434-8ace-4b2e-80da-900164742ea5` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-4b0d28c0-5332-4726-a50c-711da343ac82` |
| 5 | `GET /v1/conversations` | 503 | 31 | `qa-4333c5c1-3c9b-4357-93ad-76ad6e68a045` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-c32249a9-0e66-41da-8799-786df1757083` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-cbc8b7cb-8226-4c0d-96bf-e26c2690f933` |
| 8 | `POST /v1/auth/token` | 401 | 48 | `qa-477efeae-52f7-4084-8e83-77a3955b4653` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-fa066976-2446-46ee-9a91-ef1911fe4268` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-203e07f7-7858-4fd9-b332-b137ec705073` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b46ad1e4-7369-45d9-8116-c65f3dbe6950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b46ad1e4-7369-45d9-8116-c65f3dbe6950
Content-Type: application/json

--- request body ---
{"handle":"qa-3e2411102f30","displayName":"QA 3e2411102f30","password":"****","region":"eu"}

--- response: 201 in 92 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b46ad1e4-7369-45d9-8116-c65f3dbe6950
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 7
Location: /v1/accounts/qa-3e2411102f30
X-Served-Region: eu
Content-Length: 181

{"id":"acc_281c313f-3ac5-43b7-9706-e7b6744604dc","handle":"qa-3e2411102f30","displayName":"QA 3e2411102f30","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.170189931Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6a941f1b-3d75-485a-8646-565b658be2a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a941f1b-3d75-485a-8646-565b658be2a7
Content-Type: application/json

--- request body ---
{"handle":"qa-ee85f1d66e93","displayName":"QA ee85f1d66e93","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a941f1b-3d75-485a-8646-565b658be2a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 7
Location: /v1/accounts/qa-ee85f1d66e93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_24f8d3ec-e6fd-48a0-a267-ffb66b7b7a6a","handle":"qa-ee85f1d66e93","displayName":"QA ee85f1d66e93","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.234202208Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2db82434-8ace-4b2e-80da-900164742ea5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2db82434-8ace-4b2e-80da-900164742ea5
Content-Type: application/json

--- request body ---
{"handle":"qa-3e2411102f30","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2db82434-8ace-4b2e-80da-900164742ea5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_281c313f-3ac5-43b7-9706-e7b6744604dc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4b0d28c0-5332-4726-a50c-711da343ac82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b0d28c0-5332-4726-a50c-711da343ac82
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ee85f1d66e93","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b0d28c0-5332-4726-a50c-711da343ac82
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
Location: /v1/conversations/cnv_f1c425d3-3cdf-4248-95a7-a8f9401cb6ba
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f1c425d3-3cdf-4248-95a7-a8f9401cb6ba","subject":"Error contract","status":"open","region":"eu","participants":["qa-3e2411102f30","qa-ee85f1d66e93"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.340826737Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-4333c5c1-3c9b-4357-93ad-76ad6e68a045

--- request headers ---
Accept: application/json
X-Fault-Key: c4a9febe-5d02-4558-a3d8-92f061328f76
X-Fault: unavailable-once
X-Correlation-Id: qa-4333c5c1-3c9b-4357-93ad-76ad6e68a045
Content-Type: application/json

--- response: 503 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4333c5c1-3c9b-4357-93ad-76ad6e68a045
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-4333c5c1-3c9b-4357-93ad-76ad6e68a045"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c32249a9-0e66-41da-8799-786df1757083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c32249a9-0e66-41da-8799-786df1757083
Content-Type: application/json

--- request body ---
{"handle":"qa-ee85f1d66e93","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c32249a9-0e66-41da-8799-786df1757083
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_24f8d3ec-e6fd-48a0-a267-ffb66b7b7a6a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cbc8b7cb-8226-4c0d-96bf-e26c2690f933

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbc8b7cb-8226-4c0d-96bf-e26c2690f933
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cbc8b7cb-8226-4c0d-96bf-e26c2690f933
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
correlation: qa-477efeae-52f7-4084-8e83-77a3955b4653

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-477efeae-52f7-4084-8e83-77a3955b4653
Content-Type: application/json

--- request body ---
{"handle":"qa-ee85f1d66e93","password":"****"}

--- response: 401 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-477efeae-52f7-4084-8e83-77a3955b4653
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-477efeae-52f7-4084-8e83-77a3955b4653"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa066976-2446-46ee-9a91-ef1911fe4268

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa066976-2446-46ee-9a91-ef1911fe4268
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa066976-2446-46ee-9a91-ef1911fe4268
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
correlation: qa-203e07f7-7858-4fd9-b332-b137ec705073

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-203e07f7-7858-4fd9-b332-b137ec705073
Content-Type: application/json

--- request body ---
{"handle":"qa-3e2411102f30","password":"****"}

--- response: 401 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-203e07f7-7858-4fd9-b332-b137ec705073
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-203e07f7-7858-4fd9-b332-b137ec705073"}
```
