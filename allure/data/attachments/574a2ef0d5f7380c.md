# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 461 | `qa-5bfa944a-6b56-4642-977f-4b8372bd692b` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-d9349622-3693-4bd7-8255-809a5855fe6a` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-228077fe-2a63-4e51-b999-53273af2fb47` |
| 4 | `POST /v1/conversations` | 201 | 43 | `qa-1721d0b5-42a3-44f8-9599-69ce432a13fc` |
| 5 | `POST /v1/auth/token` | 503 | 32 | `qa-2646ed5e-74a4-4f5f-b9cd-197c4aa6a403` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-1637f118-f726-42f5-907b-f3b19d44526e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-a04c58df-4f64-43cc-a518-460696de0c3b` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-936f9dee-f9c9-4a1c-aa21-adaeed9bfcbb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-0ee23b6b-19d2-4d0a-bbaa-515b778a0cda` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-08cd67ef-99bd-4117-98b3-3b1a9b04106c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bfa944a-6b56-4642-977f-4b8372bd692b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bfa944a-6b56-4642-977f-4b8372bd692b
Content-Type: application/json

--- request body ---
{"handle":"qa-caeb46c91beb","displayName":"QA caeb46c91beb","password":"****","region":"eu"}

--- response: 201 in 461 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bfa944a-6b56-4642-977f-4b8372bd692b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-caeb46c91beb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a031ee4d-9204-4b08-b548-71b38a0fa201","handle":"qa-caeb46c91beb","displayName":"QA caeb46c91beb","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.041726587Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d9349622-3693-4bd7-8255-809a5855fe6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9349622-3693-4bd7-8255-809a5855fe6a
Content-Type: application/json

--- request body ---
{"handle":"qa-807c78341130","displayName":"QA 807c78341130","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9349622-3693-4bd7-8255-809a5855fe6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-807c78341130
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b30e9ac6-d5a1-4c56-af2c-f27b6ab4c4ea","handle":"qa-807c78341130","displayName":"QA 807c78341130","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.418138139Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-228077fe-2a63-4e51-b999-53273af2fb47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-228077fe-2a63-4e51-b999-53273af2fb47
Content-Type: application/json

--- request body ---
{"handle":"qa-caeb46c91beb","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-228077fe-2a63-4e51-b999-53273af2fb47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a031ee4d-9204-4b08-b548-71b38a0fa201"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1721d0b5-42a3-44f8-9599-69ce432a13fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1721d0b5-42a3-44f8-9599-69ce432a13fc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-807c78341130","subject":"Error contract","message":"Hi"}

--- response: 201 in 43 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1721d0b5-42a3-44f8-9599-69ce432a13fc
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
Location: /v1/conversations/cnv_435c16b6-e413-4510-96fd-ae8b377ba9b1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_435c16b6-e413-4510-96fd-ae8b377ba9b1","subject":"Error contract","status":"open","region":"eu","participants":["qa-caeb46c91beb","qa-807c78341130"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.560821226Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2646ed5e-74a4-4f5f-b9cd-197c4aa6a403

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 2a23a613-5947-4af0-a1bc-daa718524f29
X-Correlation-Id: qa-2646ed5e-74a4-4f5f-b9cd-197c4aa6a403
Content-Type: application/json

--- request body ---
{"handle":"qa-caeb46c91beb","password":"****"}

--- response: 503 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2646ed5e-74a4-4f5f-b9cd-197c4aa6a403
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-2646ed5e-74a4-4f5f-b9cd-197c4aa6a403"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1637f118-f726-42f5-907b-f3b19d44526e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1637f118-f726-42f5-907b-f3b19d44526e
Content-Type: application/json

--- request body ---
{"handle":"qa-807c78341130","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1637f118-f726-42f5-907b-f3b19d44526e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b30e9ac6-d5a1-4c56-af2c-f27b6ab4c4ea"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a04c58df-4f64-43cc-a518-460696de0c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a04c58df-4f64-43cc-a518-460696de0c3b
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a04c58df-4f64-43cc-a518-460696de0c3b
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
correlation: qa-936f9dee-f9c9-4a1c-aa21-adaeed9bfcbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-936f9dee-f9c9-4a1c-aa21-adaeed9bfcbb
Content-Type: application/json

--- request body ---
{"handle":"qa-807c78341130","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-936f9dee-f9c9-4a1c-aa21-adaeed9bfcbb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-936f9dee-f9c9-4a1c-aa21-adaeed9bfcbb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ee23b6b-19d2-4d0a-bbaa-515b778a0cda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ee23b6b-19d2-4d0a-bbaa-515b778a0cda
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ee23b6b-19d2-4d0a-bbaa-515b778a0cda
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
correlation: qa-08cd67ef-99bd-4117-98b3-3b1a9b04106c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08cd67ef-99bd-4117-98b3-3b1a9b04106c
Content-Type: application/json

--- request body ---
{"handle":"qa-caeb46c91beb","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08cd67ef-99bd-4117-98b3-3b1a9b04106c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-08cd67ef-99bd-4117-98b3-3b1a9b04106c"}
```
