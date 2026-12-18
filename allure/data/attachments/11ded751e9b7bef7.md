# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 471 | `qa-d6add27e-d629-4e9a-9725-fed931e6ab4f` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-c12a2dbc-aa78-47ec-bea9-c8faa7372aa8` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-f7e4e086-4f0e-4102-b5b4-d4fd5bf0bb71` |
| 4 | `POST /v1/conversations` | 201 | 55 | `qa-001dcf54-6b49-416a-aa81-01bd39c75155` |
| 5 | `GET /v1/accounts/me` | 503 | 22 | `qa-641d1923-f0a4-415a-8ef8-96e1363f00c7` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-e9d0c5df-f888-4b28-9e13-93c0177ce80f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-f3598fee-c52a-4a03-ade7-0e67a24ce00d` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-8ac6f41b-301a-412c-93f8-e3f6bbdf430c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-57e370c9-5b5a-4d4f-8512-6750ff0d73ec` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-5e151500-d35a-4ad9-ae83-f9229d642799` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d6add27e-d629-4e9a-9725-fed931e6ab4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6add27e-d629-4e9a-9725-fed931e6ab4f
Content-Type: application/json

--- request body ---
{"handle":"qa-be86d765773e","displayName":"QA be86d765773e","password":"****","region":"eu"}

--- response: 201 in 471 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6add27e-d629-4e9a-9725-fed931e6ab4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-be86d765773e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd4e2263-8779-41bc-a712-51a865db1da1","handle":"qa-be86d765773e","displayName":"QA be86d765773e","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.025697044Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c12a2dbc-aa78-47ec-bea9-c8faa7372aa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c12a2dbc-aa78-47ec-bea9-c8faa7372aa8
Content-Type: application/json

--- request body ---
{"handle":"qa-34bce57de89b","displayName":"QA 34bce57de89b","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c12a2dbc-aa78-47ec-bea9-c8faa7372aa8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-34bce57de89b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a3653b96-5a4f-47ae-8696-99818b61261e","handle":"qa-34bce57de89b","displayName":"QA 34bce57de89b","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.413762173Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f7e4e086-4f0e-4102-b5b4-d4fd5bf0bb71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7e4e086-4f0e-4102-b5b4-d4fd5bf0bb71
Content-Type: application/json

--- request body ---
{"handle":"qa-be86d765773e","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7e4e086-4f0e-4102-b5b4-d4fd5bf0bb71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd4e2263-8779-41bc-a712-51a865db1da1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-001dcf54-6b49-416a-aa81-01bd39c75155

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-001dcf54-6b49-416a-aa81-01bd39c75155
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-34bce57de89b","subject":"Error contract","message":"Hi"}

--- response: 201 in 55 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-001dcf54-6b49-416a-aa81-01bd39c75155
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
Location: /v1/conversations/cnv_56b64711-e495-4001-8ce6-fe4afecc23ab
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_56b64711-e495-4001-8ce6-fe4afecc23ab","subject":"Error contract","status":"open","region":"eu","participants":["qa-be86d765773e","qa-34bce57de89b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.548077819Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-641d1923-f0a4-415a-8ef8-96e1363f00c7

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: fa0e0025-381a-48ee-b753-c4b507237d25
X-Correlation-Id: qa-641d1923-f0a4-415a-8ef8-96e1363f00c7
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-641d1923-f0a4-415a-8ef8-96e1363f00c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-641d1923-f0a4-415a-8ef8-96e1363f00c7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e9d0c5df-f888-4b28-9e13-93c0177ce80f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9d0c5df-f888-4b28-9e13-93c0177ce80f
Content-Type: application/json

--- request body ---
{"handle":"qa-34bce57de89b","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9d0c5df-f888-4b28-9e13-93c0177ce80f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a3653b96-5a4f-47ae-8696-99818b61261e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3598fee-c52a-4a03-ade7-0e67a24ce00d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3598fee-c52a-4a03-ade7-0e67a24ce00d
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3598fee-c52a-4a03-ade7-0e67a24ce00d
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
correlation: qa-8ac6f41b-301a-412c-93f8-e3f6bbdf430c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ac6f41b-301a-412c-93f8-e3f6bbdf430c
Content-Type: application/json

--- request body ---
{"handle":"qa-34bce57de89b","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ac6f41b-301a-412c-93f8-e3f6bbdf430c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ac6f41b-301a-412c-93f8-e3f6bbdf430c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-57e370c9-5b5a-4d4f-8512-6750ff0d73ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57e370c9-5b5a-4d4f-8512-6750ff0d73ec
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-57e370c9-5b5a-4d4f-8512-6750ff0d73ec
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
correlation: qa-5e151500-d35a-4ad9-ae83-f9229d642799

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e151500-d35a-4ad9-ae83-f9229d642799
Content-Type: application/json

--- request body ---
{"handle":"qa-be86d765773e","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e151500-d35a-4ad9-ae83-f9229d642799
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e151500-d35a-4ad9-ae83-f9229d642799"}
```
