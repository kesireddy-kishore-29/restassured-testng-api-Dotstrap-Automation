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
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-f04f941e-0471-4551-aed1-386397afda57` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-2fbac1b9-7026-4001-97a4-52f0913eb38e` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-3dc05afb-3ed0-4276-8188-af640d5edc1b` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-fce13134-510a-4392-9323-7c75f67765b9` |
| 5 | `POST /v1/auth/token` | 422 | 35 | `qa-89a791fe-a9c3-4f04-89c3-b42de79c2610` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-6e70b5cf-b9d7-4c6e-b13b-e0e172bb27ee` |
| 7 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-972a942c-459b-42e3-a484-190eb4332ad0` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-3b5516d2-b25c-4c1d-81e2-f1a595e12124` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-fed15868-3314-4f8a-b364-8ac822d96d31` |
| 10 | `POST /v1/auth/token` | 401 | 39 | `qa-95794c15-c48a-4c5d-89b6-6a95cfb51636` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f04f941e-0471-4551-aed1-386397afda57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f04f941e-0471-4551-aed1-386397afda57
Content-Type: application/json

--- request body ---
{"handle":"qa-0850bcfe6dd3","displayName":"QA 0850bcfe6dd3","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f04f941e-0471-4551-aed1-386397afda57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-0850bcfe6dd3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e4de5c1e-39c2-4ea4-9ee6-3f2129ccc1f1","handle":"qa-0850bcfe6dd3","displayName":"QA 0850bcfe6dd3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.708243158Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2fbac1b9-7026-4001-97a4-52f0913eb38e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fbac1b9-7026-4001-97a4-52f0913eb38e
Content-Type: application/json

--- request body ---
{"handle":"qa-68d7cfae6374","displayName":"QA 68d7cfae6374","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fbac1b9-7026-4001-97a4-52f0913eb38e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-68d7cfae6374
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ff1db9d-0d9e-4dd7-96a1-2bee2842b9eb","handle":"qa-68d7cfae6374","displayName":"QA 68d7cfae6374","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.789904688Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3dc05afb-3ed0-4276-8188-af640d5edc1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dc05afb-3ed0-4276-8188-af640d5edc1b
Content-Type: application/json

--- request body ---
{"handle":"qa-0850bcfe6dd3","password":"****"}

--- response: 200 in 51 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3dc05afb-3ed0-4276-8188-af640d5edc1b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e4de5c1e-39c2-4ea4-9ee6-3f2129ccc1f1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fce13134-510a-4392-9323-7c75f67765b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fce13134-510a-4392-9323-7c75f67765b9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-68d7cfae6374","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fce13134-510a-4392-9323-7c75f67765b9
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
Location: /v1/conversations/cnv_f3e6ec31-5489-4a17-b73b-f0a2a4dd48fc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f3e6ec31-5489-4a17-b73b-f0a2a4dd48fc","subject":"Error contract","status":"open","region":"eu","participants":["qa-0850bcfe6dd3","qa-68d7cfae6374"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.913584358Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-89a791fe-a9c3-4f04-89c3-b42de79c2610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89a791fe-a9c3-4f04-89c3-b42de79c2610
Content-Type: application/json

--- request body ---
{"handle":"qa-0850bcfe6dd3","password":"****","ttlSeconds":0}

--- response: 422 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89a791fe-a9c3-4f04-89c3-b42de79c2610
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-89a791fe-a9c3-4f04-89c3-b42de79c2610","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6e70b5cf-b9d7-4c6e-b13b-e0e172bb27ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e70b5cf-b9d7-4c6e-b13b-e0e172bb27ee
Content-Type: application/json

--- request body ---
{"handle":"qa-68d7cfae6374","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e70b5cf-b9d7-4c6e-b13b-e0e172bb27ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ff1db9d-0d9e-4dd7-96a1-2bee2842b9eb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-972a942c-459b-42e3-a484-190eb4332ad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-972a942c-459b-42e3-a484-190eb4332ad0
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-972a942c-459b-42e3-a484-190eb4332ad0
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
correlation: qa-3b5516d2-b25c-4c1d-81e2-f1a595e12124

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b5516d2-b25c-4c1d-81e2-f1a595e12124
Content-Type: application/json

--- request body ---
{"handle":"qa-68d7cfae6374","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b5516d2-b25c-4c1d-81e2-f1a595e12124
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b5516d2-b25c-4c1d-81e2-f1a595e12124"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fed15868-3314-4f8a-b364-8ac822d96d31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fed15868-3314-4f8a-b364-8ac822d96d31
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fed15868-3314-4f8a-b364-8ac822d96d31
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-95794c15-c48a-4c5d-89b6-6a95cfb51636

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95794c15-c48a-4c5d-89b6-6a95cfb51636
Content-Type: application/json

--- request body ---
{"handle":"qa-0850bcfe6dd3","password":"****"}

--- response: 401 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95794c15-c48a-4c5d-89b6-6a95cfb51636
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-95794c15-c48a-4c5d-89b6-6a95cfb51636"}
```
