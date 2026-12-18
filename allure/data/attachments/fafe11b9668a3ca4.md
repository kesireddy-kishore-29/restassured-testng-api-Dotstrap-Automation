# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-cb351ef3-b100-4a64-affe-3e37478be45f` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-bfa1dc2e-d44a-4876-8454-de6048c18641` |
| 3 | `POST /v1/auth/token` | 200 | 60 | `qa-a21fba86-b955-4089-b625-b9386d1011fa` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-f1005562-ff89-4d99-88b2-a5a32c4f57ba` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 17 | `qa-75a50684-9849-4f64-96a9-fab902c6081c` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-a1a62be0-233e-471f-bc01-e778cc0bd8dd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-01e2047e-78b2-4754-94b0-ef327b12edab` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-864f2e0a-11c5-47f1-a2a0-e77517b80d6b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-1b1367bc-b62c-4fc4-9470-e7462ce86389` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-c7a0fe65-bc5c-4e3c-87c8-60dfa6eb2be7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cb351ef3-b100-4a64-affe-3e37478be45f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb351ef3-b100-4a64-affe-3e37478be45f
Content-Type: application/json

--- request body ---
{"handle":"qa-78646ca56ea2","displayName":"QA 78646ca56ea2","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb351ef3-b100-4a64-affe-3e37478be45f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Location: /v1/accounts/qa-78646ca56ea2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c9e47910-6932-4fbb-a95e-31384be4ff3b","handle":"qa-78646ca56ea2","displayName":"QA 78646ca56ea2","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.084864595Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bfa1dc2e-d44a-4876-8454-de6048c18641

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfa1dc2e-d44a-4876-8454-de6048c18641
Content-Type: application/json

--- request body ---
{"handle":"qa-e33d6f03975a","displayName":"QA e33d6f03975a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfa1dc2e-d44a-4876-8454-de6048c18641
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Location: /v1/accounts/qa-e33d6f03975a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cdeb94a3-d467-4b47-bcbe-f315ffa933d3","handle":"qa-e33d6f03975a","displayName":"QA e33d6f03975a","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.122095308Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a21fba86-b955-4089-b625-b9386d1011fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a21fba86-b955-4089-b625-b9386d1011fa
Content-Type: application/json

--- request body ---
{"handle":"qa-78646ca56ea2","password":"****"}

--- response: 200 in 60 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a21fba86-b955-4089-b625-b9386d1011fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c9e47910-6932-4fbb-a95e-31384be4ff3b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f1005562-ff89-4d99-88b2-a5a32c4f57ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1005562-ff89-4d99-88b2-a5a32c4f57ba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e33d6f03975a","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1005562-ff89-4d99-88b2-a5a32c4f57ba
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
Location: /v1/conversations/cnv_f9f6d95b-c779-42b9-b7e5-001d9d4a2c34
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f9f6d95b-c779-42b9-b7e5-001d9d4a2c34","subject":"Error contract","status":"open","region":"eu","participants":["qa-78646ca56ea2","qa-e33d6f03975a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.236332557Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_f9f6d95b-c779-42b9-b7e5-001d9d4a2c34/messages
correlation: qa-75a50684-9849-4f64-96a9-fab902c6081c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 9de66b49-47b4-4c0d-8e96-a51ae3cf3575
X-Correlation-Id: qa-75a50684-9849-4f64-96a9-fab902c6081c
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75a50684-9849-4f64-96a9-fab902c6081c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_f9f6d95b-c779-42b9-b7e5-001d9d4a2c34/messages","correlationId":"qa-75a50684-9849-4f64-96a9-fab902c6081c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a1a62be0-233e-471f-bc01-e778cc0bd8dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1a62be0-233e-471f-bc01-e778cc0bd8dd
Content-Type: application/json

--- request body ---
{"handle":"qa-e33d6f03975a","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1a62be0-233e-471f-bc01-e778cc0bd8dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cdeb94a3-d467-4b47-bcbe-f315ffa933d3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01e2047e-78b2-4754-94b0-ef327b12edab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01e2047e-78b2-4754-94b0-ef327b12edab
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01e2047e-78b2-4754-94b0-ef327b12edab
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
correlation: qa-864f2e0a-11c5-47f1-a2a0-e77517b80d6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-864f2e0a-11c5-47f1-a2a0-e77517b80d6b
Content-Type: application/json

--- request body ---
{"handle":"qa-e33d6f03975a","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-864f2e0a-11c5-47f1-a2a0-e77517b80d6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-864f2e0a-11c5-47f1-a2a0-e77517b80d6b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1b1367bc-b62c-4fc4-9470-e7462ce86389

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b1367bc-b62c-4fc4-9470-e7462ce86389
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1b1367bc-b62c-4fc4-9470-e7462ce86389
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
correlation: qa-c7a0fe65-bc5c-4e3c-87c8-60dfa6eb2be7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7a0fe65-bc5c-4e3c-87c8-60dfa6eb2be7
Content-Type: application/json

--- request body ---
{"handle":"qa-78646ca56ea2","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7a0fe65-bc5c-4e3c-87c8-60dfa6eb2be7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c7a0fe65-bc5c-4e3c-87c8-60dfa6eb2be7"}
```
