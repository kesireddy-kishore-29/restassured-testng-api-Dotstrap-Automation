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
| 1 | `POST /v1/accounts` | 201 | 467 | `qa-9e425c45-0019-4ff1-99b9-e6f0ecaba15f` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-ae18ab55-e15e-4ac5-876c-bed222027291` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-9d499748-3d12-41a2-a4c5-24c48e9e697d` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-6a0a1433-b091-45fc-853c-1f3aa10e71c5` |
| 5 | `PATCH /v1/accounts/me` | 503 | 9 | `qa-69c15f18-7ec3-44cd-bc99-53fd87d5dc47` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-d55bf825-2446-455c-acb3-7ec148e40cc1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b02a800d-f466-4223-bc67-5b16094a5948` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-4691749a-5a8f-4cc0-97a0-a08d6b16627b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-2bc0aefa-39c3-40eb-8e00-488f4fed392b` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-ce36dff8-ec26-4f35-be71-9867ef2b13a1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e425c45-0019-4ff1-99b9-e6f0ecaba15f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e425c45-0019-4ff1-99b9-e6f0ecaba15f
Content-Type: application/json

--- request body ---
{"handle":"qa-5c240810b1c8","displayName":"QA 5c240810b1c8","password":"****","region":"eu"}

--- response: 201 in 467 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e425c45-0019-4ff1-99b9-e6f0ecaba15f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-5c240810b1c8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3ba36ed-b4a8-422c-9c67-62e06fc06453","handle":"qa-5c240810b1c8","displayName":"QA 5c240810b1c8","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.020166343Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ae18ab55-e15e-4ac5-876c-bed222027291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae18ab55-e15e-4ac5-876c-bed222027291
Content-Type: application/json

--- request body ---
{"handle":"qa-2dc91b814da5","displayName":"QA 2dc91b814da5","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae18ab55-e15e-4ac5-876c-bed222027291
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-2dc91b814da5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f3994636-bb47-4213-b8e1-c596b5aed589","handle":"qa-2dc91b814da5","displayName":"QA 2dc91b814da5","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.429778853Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9d499748-3d12-41a2-a4c5-24c48e9e697d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d499748-3d12-41a2-a4c5-24c48e9e697d
Content-Type: application/json

--- request body ---
{"handle":"qa-5c240810b1c8","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d499748-3d12-41a2-a4c5-24c48e9e697d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3ba36ed-b4a8-422c-9c67-62e06fc06453"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6a0a1433-b091-45fc-853c-1f3aa10e71c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a0a1433-b091-45fc-853c-1f3aa10e71c5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2dc91b814da5","subject":"Error contract","message":"Hi"}

--- response: 201 in 59 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a0a1433-b091-45fc-853c-1f3aa10e71c5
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
Location: /v1/conversations/cnv_8f395342-b4a5-4ddc-a206-399fe2562a0d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8f395342-b4a5-4ddc-a206-399fe2562a0d","subject":"Error contract","status":"open","region":"eu","participants":["qa-5c240810b1c8","qa-2dc91b814da5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.549523782Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-69c15f18-7ec3-44cd-bc99-53fd87d5dc47

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 0738ee1f-b364-48e0-a024-f83d5e54c721
X-Correlation-Id: qa-69c15f18-7ec3-44cd-bc99-53fd87d5dc47
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69c15f18-7ec3-44cd-bc99-53fd87d5dc47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-69c15f18-7ec3-44cd-bc99-53fd87d5dc47"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d55bf825-2446-455c-acb3-7ec148e40cc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d55bf825-2446-455c-acb3-7ec148e40cc1
Content-Type: application/json

--- request body ---
{"handle":"qa-2dc91b814da5","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d55bf825-2446-455c-acb3-7ec148e40cc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f3994636-bb47-4213-b8e1-c596b5aed589"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b02a800d-f466-4223-bc67-5b16094a5948

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b02a800d-f466-4223-bc67-5b16094a5948
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b02a800d-f466-4223-bc67-5b16094a5948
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
correlation: qa-4691749a-5a8f-4cc0-97a0-a08d6b16627b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4691749a-5a8f-4cc0-97a0-a08d6b16627b
Content-Type: application/json

--- request body ---
{"handle":"qa-2dc91b814da5","password":"****"}

--- response: 401 in 34 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4691749a-5a8f-4cc0-97a0-a08d6b16627b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4691749a-5a8f-4cc0-97a0-a08d6b16627b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2bc0aefa-39c3-40eb-8e00-488f4fed392b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc0aefa-39c3-40eb-8e00-488f4fed392b
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2bc0aefa-39c3-40eb-8e00-488f4fed392b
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
correlation: qa-ce36dff8-ec26-4f35-be71-9867ef2b13a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce36dff8-ec26-4f35-be71-9867ef2b13a1
Content-Type: application/json

--- request body ---
{"handle":"qa-5c240810b1c8","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce36dff8-ec26-4f35-be71-9867ef2b13a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce36dff8-ec26-4f35-be71-9867ef2b13a1"}
```
