# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-7b1096ae-b8fc-4c93-84c1-28d232069c34` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-4ad72aa8-b377-468d-839a-8a85e9a43c3d` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-3b3bda8b-2709-4749-8f5a-4b1afbc59ef4` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-3f9545b9-822b-44af-803c-792e0efce16c` |
| 5 | `POST /v1/conversations` | 422 | 33 | `qa-c90ac023-3699-49a3-afb6-cb950a5a3100` |
| 6 | `POST /v1/auth/token` | 200 | 94 | `qa-bbdd4d3e-c308-47ad-984d-40323548d3fa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-39eab2b2-c564-4b54-8849-45ea8b54543a` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-34ae6f69-b8e9-4c4d-89d8-2e15fa4bf3fc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-80b869b0-58d8-483b-b3b3-55d788bd802a` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-62b611ca-96c4-4cea-9403-c1fedd667164` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7b1096ae-b8fc-4c93-84c1-28d232069c34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b1096ae-b8fc-4c93-84c1-28d232069c34
Content-Type: application/json

--- request body ---
{"handle":"qa-ee763b40beaf","displayName":"QA ee763b40beaf","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b1096ae-b8fc-4c93-84c1-28d232069c34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-ee763b40beaf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_366a9123-a5d0-408f-ac0e-e56d351116ba","handle":"qa-ee763b40beaf","displayName":"QA ee763b40beaf","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.270036618Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4ad72aa8-b377-468d-839a-8a85e9a43c3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ad72aa8-b377-468d-839a-8a85e9a43c3d
Content-Type: application/json

--- request body ---
{"handle":"qa-2e15784bb910","displayName":"QA 2e15784bb910","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ad72aa8-b377-468d-839a-8a85e9a43c3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Location: /v1/accounts/qa-2e15784bb910
X-Served-Region: eu
Content-Length: 181

{"id":"acc_411e9f0f-bdef-45f9-b9ae-d25424ac3ed0","handle":"qa-2e15784bb910","displayName":"QA 2e15784bb910","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.322644679Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3b3bda8b-2709-4749-8f5a-4b1afbc59ef4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b3bda8b-2709-4749-8f5a-4b1afbc59ef4
Content-Type: application/json

--- request body ---
{"handle":"qa-ee763b40beaf","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b3bda8b-2709-4749-8f5a-4b1afbc59ef4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_366a9123-a5d0-408f-ac0e-e56d351116ba"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3f9545b9-822b-44af-803c-792e0efce16c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f9545b9-822b-44af-803c-792e0efce16c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2e15784bb910","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f9545b9-822b-44af-803c-792e0efce16c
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
Location: /v1/conversations/cnv_064d2c37-54db-4463-aa7d-b1659f70e709
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_064d2c37-54db-4463-aa7d-b1659f70e709","subject":"Error contract","status":"open","region":"eu","participants":["qa-ee763b40beaf","qa-2e15784bb910"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.434313056Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c90ac023-3699-49a3-afb6-cb950a5a3100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c90ac023-3699-49a3-afb6-cb950a5a3100
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2e15784bb910","subject":" ","message":"Hi"}

--- response: 422 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c90ac023-3699-49a3-afb6-cb950a5a3100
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-c90ac023-3699-49a3-afb6-cb950a5a3100","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bbdd4d3e-c308-47ad-984d-40323548d3fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbdd4d3e-c308-47ad-984d-40323548d3fa
Content-Type: application/json

--- request body ---
{"handle":"qa-2e15784bb910","password":"****"}

--- response: 200 in 94 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbdd4d3e-c308-47ad-984d-40323548d3fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_411e9f0f-bdef-45f9-b9ae-d25424ac3ed0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-39eab2b2-c564-4b54-8849-45ea8b54543a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39eab2b2-c564-4b54-8849-45ea8b54543a
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-39eab2b2-c564-4b54-8849-45ea8b54543a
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
correlation: qa-34ae6f69-b8e9-4c4d-89d8-2e15fa4bf3fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34ae6f69-b8e9-4c4d-89d8-2e15fa4bf3fc
Content-Type: application/json

--- request body ---
{"handle":"qa-2e15784bb910","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34ae6f69-b8e9-4c4d-89d8-2e15fa4bf3fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34ae6f69-b8e9-4c4d-89d8-2e15fa4bf3fc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-80b869b0-58d8-483b-b3b3-55d788bd802a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80b869b0-58d8-483b-b3b3-55d788bd802a
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-80b869b0-58d8-483b-b3b3-55d788bd802a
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
correlation: qa-62b611ca-96c4-4cea-9403-c1fedd667164

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62b611ca-96c4-4cea-9403-c1fedd667164
Content-Type: application/json

--- request body ---
{"handle":"qa-ee763b40beaf","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62b611ca-96c4-4cea-9403-c1fedd667164
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-62b611ca-96c4-4cea-9403-c1fedd667164"}
```
