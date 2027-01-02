# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 61 | `qa-2e28a77c-0327-4ca5-b4e3-5e875cd90505` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-80c6010f-e47a-4164-9400-9cc89b7b129c` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-a13716e5-b49b-4983-b35c-b2cebcd2de75` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-d5174538-b5c1-4dcf-b80b-6ba98c55b9f9` |
| 5 | `POST /v1/accounts` | 422 | 22 | `qa-65b25694-facc-44e8-aaae-3abdc6eddc71` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-7079e209-f97c-4297-8fe3-e821f6df1c1a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-e37133cd-62b3-4d0c-a7e2-e4cd8ab75249` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-0511915c-82cc-4bc3-ad92-b9c9cb575219` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-d1c90854-8293-4067-8419-fc6e1e53dcfa` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-60b4daae-0189-48ac-83e8-f1fe0b433939` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2e28a77c-0327-4ca5-b4e3-5e875cd90505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e28a77c-0327-4ca5-b4e3-5e875cd90505
Content-Type: application/json

--- request body ---
{"handle":"qa-f52ba8bdfc19","displayName":"QA f52ba8bdfc19","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e28a77c-0327-4ca5-b4e3-5e875cd90505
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
Location: /v1/accounts/qa-f52ba8bdfc19
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e60593f7-c9e5-42db-bb8f-3ff1756b3570","handle":"qa-f52ba8bdfc19","displayName":"QA f52ba8bdfc19","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.592091334Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-80c6010f-e47a-4164-9400-9cc89b7b129c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80c6010f-e47a-4164-9400-9cc89b7b129c
Content-Type: application/json

--- request body ---
{"handle":"qa-f07db7840fce","displayName":"QA f07db7840fce","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-80c6010f-e47a-4164-9400-9cc89b7b129c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Location: /v1/accounts/qa-f07db7840fce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3516304-e232-405b-8583-1d555591c35f","handle":"qa-f07db7840fce","displayName":"QA f07db7840fce","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.654584987Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a13716e5-b49b-4983-b35c-b2cebcd2de75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a13716e5-b49b-4983-b35c-b2cebcd2de75
Content-Type: application/json

--- request body ---
{"handle":"qa-f52ba8bdfc19","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a13716e5-b49b-4983-b35c-b2cebcd2de75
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e60593f7-c9e5-42db-bb8f-3ff1756b3570"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d5174538-b5c1-4dcf-b80b-6ba98c55b9f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5174538-b5c1-4dcf-b80b-6ba98c55b9f9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f07db7840fce","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5174538-b5c1-4dcf-b80b-6ba98c55b9f9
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
Location: /v1/conversations/cnv_2aaeac7a-c241-4745-bfde-50f066bf6c66
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2aaeac7a-c241-4745-bfde-50f066bf6c66","subject":"Error contract","status":"open","region":"eu","participants":["qa-f52ba8bdfc19","qa-f07db7840fce"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.746025470Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-65b25694-facc-44e8-aaae-3abdc6eddc71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65b25694-facc-44e8-aaae-3abdc6eddc71
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65b25694-facc-44e8-aaae-3abdc6eddc71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-65b25694-facc-44e8-aaae-3abdc6eddc71","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7079e209-f97c-4297-8fe3-e821f6df1c1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7079e209-f97c-4297-8fe3-e821f6df1c1a
Content-Type: application/json

--- request body ---
{"handle":"qa-f07db7840fce","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7079e209-f97c-4297-8fe3-e821f6df1c1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3516304-e232-405b-8583-1d555591c35f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e37133cd-62b3-4d0c-a7e2-e4cd8ab75249

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e37133cd-62b3-4d0c-a7e2-e4cd8ab75249
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e37133cd-62b3-4d0c-a7e2-e4cd8ab75249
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
correlation: qa-0511915c-82cc-4bc3-ad92-b9c9cb575219

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0511915c-82cc-4bc3-ad92-b9c9cb575219
Content-Type: application/json

--- request body ---
{"handle":"qa-f07db7840fce","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0511915c-82cc-4bc3-ad92-b9c9cb575219
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0511915c-82cc-4bc3-ad92-b9c9cb575219"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1c90854-8293-4067-8419-fc6e1e53dcfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1c90854-8293-4067-8419-fc6e1e53dcfa
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1c90854-8293-4067-8419-fc6e1e53dcfa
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
correlation: qa-60b4daae-0189-48ac-83e8-f1fe0b433939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60b4daae-0189-48ac-83e8-f1fe0b433939
Content-Type: application/json

--- request body ---
{"handle":"qa-f52ba8bdfc19","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60b4daae-0189-48ac-83e8-f1fe0b433939
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-60b4daae-0189-48ac-83e8-f1fe0b433939"}
```
