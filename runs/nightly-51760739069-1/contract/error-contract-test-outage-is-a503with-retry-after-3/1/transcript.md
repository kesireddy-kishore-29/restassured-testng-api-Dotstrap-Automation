# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 464 | `qa-2af33e4c-022d-456f-95d7-8d6aef59e9dc` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-672f70ff-8069-4d29-be7b-38c89ad8b8dd` |
| 3 | `POST /v1/auth/token` | 200 | 101 | `qa-aa0f0979-d60d-43c7-a92a-b84b02c59024` |
| 4 | `POST /v1/conversations` | 201 | 78 | `qa-46935745-72ce-4506-9fa0-a35a27f40d24` |
| 5 | `PATCH /v1/accounts/me` | 503 | 38 | `qa-5218ba08-fabb-4e7e-bac8-32da3ae37f12` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-8a7a9a9c-dbaa-4b00-9fd5-c568c04124c9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-09f97c10-a1cb-443d-a56f-848a039b9d5c` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-5bdf09b0-2b99-4535-abfc-a145af02a458` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-3c2056dd-f512-4e7c-b347-5ae380e30459` |
| 10 | `POST /v1/auth/token` | 401 | 48 | `qa-64681eed-8c22-40b5-8fc2-ee45e030d690` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2af33e4c-022d-456f-95d7-8d6aef59e9dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2af33e4c-022d-456f-95d7-8d6aef59e9dc
Content-Type: application/json

--- request body ---
{"handle":"qa-d240ded1631a","displayName":"QA d240ded1631a","password":"****","region":"eu"}

--- response: 201 in 464 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2af33e4c-022d-456f-95d7-8d6aef59e9dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-d240ded1631a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dfa1b7d2-7495-42e3-9f22-3a6330dc589d","handle":"qa-d240ded1631a","displayName":"QA d240ded1631a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.455354484Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-672f70ff-8069-4d29-be7b-38c89ad8b8dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-672f70ff-8069-4d29-be7b-38c89ad8b8dd
Content-Type: application/json

--- request body ---
{"handle":"qa-79dc1ae216c2","displayName":"QA 79dc1ae216c2","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-672f70ff-8069-4d29-be7b-38c89ad8b8dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-79dc1ae216c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_081b2743-ac12-4d70-84c5-9ca9573be5d8","handle":"qa-79dc1ae216c2","displayName":"QA 79dc1ae216c2","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.911048961Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-aa0f0979-d60d-43c7-a92a-b84b02c59024

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa0f0979-d60d-43c7-a92a-b84b02c59024
Content-Type: application/json

--- request body ---
{"handle":"qa-d240ded1631a","password":"****"}

--- response: 200 in 101 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa0f0979-d60d-43c7-a92a-b84b02c59024
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dfa1b7d2-7495-42e3-9f22-3a6330dc589d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-46935745-72ce-4506-9fa0-a35a27f40d24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46935745-72ce-4506-9fa0-a35a27f40d24
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-79dc1ae216c2","subject":"Error contract","message":"Hi"}

--- response: 201 in 78 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-46935745-72ce-4506-9fa0-a35a27f40d24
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
Location: /v1/conversations/cnv_f7e9c844-ebb1-4f32-94a3-185860d0250a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f7e9c844-ebb1-4f32-94a3-185860d0250a","subject":"Error contract","status":"open","region":"eu","participants":["qa-d240ded1631a","qa-79dc1ae216c2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.184032270Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-5218ba08-fabb-4e7e-bac8-32da3ae37f12

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 5b8e2bb2-f5b8-4966-ad15-6a2566dfc482
X-Correlation-Id: qa-5218ba08-fabb-4e7e-bac8-32da3ae37f12
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5218ba08-fabb-4e7e-bac8-32da3ae37f12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-5218ba08-fabb-4e7e-bac8-32da3ae37f12"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8a7a9a9c-dbaa-4b00-9fd5-c568c04124c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a7a9a9c-dbaa-4b00-9fd5-c568c04124c9
Content-Type: application/json

--- request body ---
{"handle":"qa-79dc1ae216c2","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a7a9a9c-dbaa-4b00-9fd5-c568c04124c9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_081b2743-ac12-4d70-84c5-9ca9573be5d8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09f97c10-a1cb-443d-a56f-848a039b9d5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09f97c10-a1cb-443d-a56f-848a039b9d5c
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09f97c10-a1cb-443d-a56f-848a039b9d5c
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
correlation: qa-5bdf09b0-2b99-4535-abfc-a145af02a458

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bdf09b0-2b99-4535-abfc-a145af02a458
Content-Type: application/json

--- request body ---
{"handle":"qa-79dc1ae216c2","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bdf09b0-2b99-4535-abfc-a145af02a458
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5bdf09b0-2b99-4535-abfc-a145af02a458"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c2056dd-f512-4e7c-b347-5ae380e30459

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c2056dd-f512-4e7c-b347-5ae380e30459
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c2056dd-f512-4e7c-b347-5ae380e30459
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
correlation: qa-64681eed-8c22-40b5-8fc2-ee45e030d690

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64681eed-8c22-40b5-8fc2-ee45e030d690
Content-Type: application/json

--- request body ---
{"handle":"qa-d240ded1631a","password":"****"}

--- response: 401 in 48 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64681eed-8c22-40b5-8fc2-ee45e030d690
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64681eed-8c22-40b5-8fc2-ee45e030d690"}
```
