# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-b520bf18-4295-4ee8-ad79-f985782b203d` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-1b00faab-ac46-4a5c-a5bc-6f21cd18c27e` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-cbb0c59c-6575-4d9f-bff4-03f3200f0cfe` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-1eae1b6b-c61e-40cc-bfe1-6613fc33ffb7` |
| 5 | `POST /v1/accounts` | 415 | 25 | `qa-b24323d1-6151-402d-9d12-e886dfd50d20` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-fe140ca4-ec63-4b52-9603-b3066af234e3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-c8533828-44bb-415c-ae5a-926ceefc0433` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-1251b000-b6ca-4ca8-abb1-e1de14005e48` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-60bda1f6-28b1-4ab3-b6cc-cd596ed5142b` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-99b308b3-7b1f-47e4-bd34-2e3144d0e0c9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b520bf18-4295-4ee8-ad79-f985782b203d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b520bf18-4295-4ee8-ad79-f985782b203d
Content-Type: application/json

--- request body ---
{"handle":"qa-67284978ec71","displayName":"QA 67284978ec71","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b520bf18-4295-4ee8-ad79-f985782b203d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 9
Location: /v1/accounts/qa-67284978ec71
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0799ec6e-fd45-4f9a-8aef-86bc976a2873","handle":"qa-67284978ec71","displayName":"QA 67284978ec71","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.632970494Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1b00faab-ac46-4a5c-a5bc-6f21cd18c27e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b00faab-ac46-4a5c-a5bc-6f21cd18c27e
Content-Type: application/json

--- request body ---
{"handle":"qa-9d3fc6086f87","displayName":"QA 9d3fc6086f87","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b00faab-ac46-4a5c-a5bc-6f21cd18c27e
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
Location: /v1/accounts/qa-9d3fc6086f87
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9368e72d-304a-4052-b620-848d7273d826","handle":"qa-9d3fc6086f87","displayName":"QA 9d3fc6086f87","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.693424256Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cbb0c59c-6575-4d9f-bff4-03f3200f0cfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbb0c59c-6575-4d9f-bff4-03f3200f0cfe
Content-Type: application/json

--- request body ---
{"handle":"qa-67284978ec71","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbb0c59c-6575-4d9f-bff4-03f3200f0cfe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0799ec6e-fd45-4f9a-8aef-86bc976a2873"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1eae1b6b-c61e-40cc-bfe1-6613fc33ffb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1eae1b6b-c61e-40cc-bfe1-6613fc33ffb7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9d3fc6086f87","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1eae1b6b-c61e-40cc-bfe1-6613fc33ffb7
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
Location: /v1/conversations/cnv_64ef6dd6-367c-4e16-bd82-751c09722dc2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_64ef6dd6-367c-4e16-bd82-751c09722dc2","subject":"Error contract","status":"open","region":"eu","participants":["qa-67284978ec71","qa-9d3fc6086f87"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.753127075Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-b24323d1-6151-402d-9d12-e886dfd50d20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b24323d1-6151-402d-9d12-e886dfd50d20
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b24323d1-6151-402d-9d12-e886dfd50d20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 9
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-b24323d1-6151-402d-9d12-e886dfd50d20"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fe140ca4-ec63-4b52-9603-b3066af234e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe140ca4-ec63-4b52-9603-b3066af234e3
Content-Type: application/json

--- request body ---
{"handle":"qa-9d3fc6086f87","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe140ca4-ec63-4b52-9603-b3066af234e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9368e72d-304a-4052-b620-848d7273d826"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8533828-44bb-415c-ae5a-926ceefc0433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8533828-44bb-415c-ae5a-926ceefc0433
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8533828-44bb-415c-ae5a-926ceefc0433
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
correlation: qa-1251b000-b6ca-4ca8-abb1-e1de14005e48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1251b000-b6ca-4ca8-abb1-e1de14005e48
Content-Type: application/json

--- request body ---
{"handle":"qa-9d3fc6086f87","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1251b000-b6ca-4ca8-abb1-e1de14005e48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1251b000-b6ca-4ca8-abb1-e1de14005e48"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-60bda1f6-28b1-4ab3-b6cc-cd596ed5142b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60bda1f6-28b1-4ab3-b6cc-cd596ed5142b
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-60bda1f6-28b1-4ab3-b6cc-cd596ed5142b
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
correlation: qa-99b308b3-7b1f-47e4-bd34-2e3144d0e0c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99b308b3-7b1f-47e4-bd34-2e3144d0e0c9
Content-Type: application/json

--- request body ---
{"handle":"qa-67284978ec71","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99b308b3-7b1f-47e4-bd34-2e3144d0e0c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99b308b3-7b1f-47e4-bd34-2e3144d0e0c9"}
```
