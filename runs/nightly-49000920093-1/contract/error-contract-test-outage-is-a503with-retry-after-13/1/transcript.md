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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-220390e0-422a-4e1e-b1a0-b5ab9e1cff9b` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-938b07f2-2610-47ce-8098-f5278a102b88` |
| 3 | `POST /v1/auth/token` | 200 | 58 | `qa-6c62e4f2-6335-42c8-a251-e999580282b7` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-d03c0676-7968-4447-ad03-8e605d9481f7` |
| 5 | `GET /v1/credits/balance` | 503 | 14 | `qa-f1b7d545-0c2e-44f4-8354-4fb3ed6360f3` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-56749058-1e8f-4034-9612-005eac68f6df` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-c968776f-7c98-4c69-ad95-2a51075ac53d` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-0286a9aa-1cf8-4d3f-b07b-b7b5dabd550e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-912108e7-ce01-47da-b6f2-4a2c93dfeb0c` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-f10fcfa8-7712-4bc0-b183-afa10e5bacf4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-220390e0-422a-4e1e-b1a0-b5ab9e1cff9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-220390e0-422a-4e1e-b1a0-b5ab9e1cff9b
Content-Type: application/json

--- request body ---
{"handle":"qa-13a71a88252f","displayName":"QA 13a71a88252f","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-220390e0-422a-4e1e-b1a0-b5ab9e1cff9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Location: /v1/accounts/qa-13a71a88252f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b64df7ad-8614-480b-93a9-630b85ec846a","handle":"qa-13a71a88252f","displayName":"QA 13a71a88252f","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.824564472Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-938b07f2-2610-47ce-8098-f5278a102b88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-938b07f2-2610-47ce-8098-f5278a102b88
Content-Type: application/json

--- request body ---
{"handle":"qa-8964889982d0","displayName":"QA 8964889982d0","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-938b07f2-2610-47ce-8098-f5278a102b88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Location: /v1/accounts/qa-8964889982d0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_518a40b4-1aea-43bc-b0e0-260ca2ffbecb","handle":"qa-8964889982d0","displayName":"QA 8964889982d0","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.858076104Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6c62e4f2-6335-42c8-a251-e999580282b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c62e4f2-6335-42c8-a251-e999580282b7
Content-Type: application/json

--- request body ---
{"handle":"qa-13a71a88252f","password":"****"}

--- response: 200 in 58 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c62e4f2-6335-42c8-a251-e999580282b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b64df7ad-8614-480b-93a9-630b85ec846a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d03c0676-7968-4447-ad03-8e605d9481f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d03c0676-7968-4447-ad03-8e605d9481f7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8964889982d0","subject":"Error contract","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d03c0676-7968-4447-ad03-8e605d9481f7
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
Location: /v1/conversations/cnv_e8bf7a73-34a7-48e7-9759-47d82d0feaaa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e8bf7a73-34a7-48e7-9759-47d82d0feaaa","subject":"Error contract","status":"open","region":"eu","participants":["qa-13a71a88252f","qa-8964889982d0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.971158500Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f1b7d545-0c2e-44f4-8354-4fb3ed6360f3

--- request headers ---
Accept: application/json
X-Fault-Key: eb5c59ed-e169-4c71-9da8-cd5d164ecdaa
X-Fault: unavailable-once
X-Correlation-Id: qa-f1b7d545-0c2e-44f4-8354-4fb3ed6360f3
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1b7d545-0c2e-44f4-8354-4fb3ed6360f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-f1b7d545-0c2e-44f4-8354-4fb3ed6360f3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-56749058-1e8f-4034-9612-005eac68f6df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56749058-1e8f-4034-9612-005eac68f6df
Content-Type: application/json

--- request body ---
{"handle":"qa-8964889982d0","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-56749058-1e8f-4034-9612-005eac68f6df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_518a40b4-1aea-43bc-b0e0-260ca2ffbecb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c968776f-7c98-4c69-ad95-2a51075ac53d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c968776f-7c98-4c69-ad95-2a51075ac53d
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c968776f-7c98-4c69-ad95-2a51075ac53d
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
correlation: qa-0286a9aa-1cf8-4d3f-b07b-b7b5dabd550e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0286a9aa-1cf8-4d3f-b07b-b7b5dabd550e
Content-Type: application/json

--- request body ---
{"handle":"qa-8964889982d0","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0286a9aa-1cf8-4d3f-b07b-b7b5dabd550e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0286a9aa-1cf8-4d3f-b07b-b7b5dabd550e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-912108e7-ce01-47da-b6f2-4a2c93dfeb0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-912108e7-ce01-47da-b6f2-4a2c93dfeb0c
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-912108e7-ce01-47da-b6f2-4a2c93dfeb0c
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
correlation: qa-f10fcfa8-7712-4bc0-b183-afa10e5bacf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f10fcfa8-7712-4bc0-b183-afa10e5bacf4
Content-Type: application/json

--- request body ---
{"handle":"qa-13a71a88252f","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f10fcfa8-7712-4bc0-b183-afa10e5bacf4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f10fcfa8-7712-4bc0-b183-afa10e5bacf4"}
```
