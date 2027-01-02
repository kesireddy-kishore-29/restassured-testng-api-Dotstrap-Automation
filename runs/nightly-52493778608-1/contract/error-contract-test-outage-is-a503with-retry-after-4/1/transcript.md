# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-aff66bcc-985a-4c36-82be-11dcb79b7e15` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-6201b8ff-4832-4616-9e1a-63cff2930f92` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-8b31eb72-0ea3-4413-bcab-f44061be4686` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-ac5266db-dfdc-41f7-bcb8-8a16deba6a35` |
| 5 | `DELETE /v1/accounts/me` | 503 | 29 | `qa-6d30af08-01a0-48e3-ab2f-be24fce2946e` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-b2243fd6-1da7-4376-b952-f7c31c87bed2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e72e0338-f65a-4c7c-b16d-b0a086e22b1e` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-5dd36b45-b560-49b2-9edd-6131f87ee140` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-c069ef52-ca1b-45e3-9fc1-266299389bad` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-35b577f8-0b47-4998-b57c-59594c580530` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aff66bcc-985a-4c36-82be-11dcb79b7e15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aff66bcc-985a-4c36-82be-11dcb79b7e15
Content-Type: application/json

--- request body ---
{"handle":"qa-a59eeaabc10c","displayName":"QA a59eeaabc10c","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-aff66bcc-985a-4c36-82be-11dcb79b7e15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Location: /v1/accounts/qa-a59eeaabc10c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3fcdd385-7099-436b-9c43-101a457b913a","handle":"qa-a59eeaabc10c","displayName":"QA a59eeaabc10c","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.172385915Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6201b8ff-4832-4616-9e1a-63cff2930f92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6201b8ff-4832-4616-9e1a-63cff2930f92
Content-Type: application/json

--- request body ---
{"handle":"qa-392784956a8a","displayName":"QA 392784956a8a","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6201b8ff-4832-4616-9e1a-63cff2930f92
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
Location: /v1/accounts/qa-392784956a8a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc80bbb0-0922-4b8e-867f-fcc67b8ec44e","handle":"qa-392784956a8a","displayName":"QA 392784956a8a","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.240324995Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8b31eb72-0ea3-4413-bcab-f44061be4686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b31eb72-0ea3-4413-bcab-f44061be4686
Content-Type: application/json

--- request body ---
{"handle":"qa-a59eeaabc10c","password":"****"}

--- response: 200 in 52 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b31eb72-0ea3-4413-bcab-f44061be4686
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3fcdd385-7099-436b-9c43-101a457b913a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ac5266db-dfdc-41f7-bcb8-8a16deba6a35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac5266db-dfdc-41f7-bcb8-8a16deba6a35
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-392784956a8a","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac5266db-dfdc-41f7-bcb8-8a16deba6a35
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
Location: /v1/conversations/cnv_a8f7dd07-9992-4da0-9d3d-c9b5e5b93cb2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a8f7dd07-9992-4da0-9d3d-c9b5e5b93cb2","subject":"Error contract","status":"open","region":"eu","participants":["qa-a59eeaabc10c","qa-392784956a8a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.377065019Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d30af08-01a0-48e3-ab2f-be24fce2946e

--- request headers ---
Accept: application/json
X-Fault-Key: 32de4c24-3243-4e1f-b932-9a2915714b47
X-Fault: unavailable-once
X-Correlation-Id: qa-6d30af08-01a0-48e3-ab2f-be24fce2946e
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d30af08-01a0-48e3-ab2f-be24fce2946e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-6d30af08-01a0-48e3-ab2f-be24fce2946e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b2243fd6-1da7-4376-b952-f7c31c87bed2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2243fd6-1da7-4376-b952-f7c31c87bed2
Content-Type: application/json

--- request body ---
{"handle":"qa-392784956a8a","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2243fd6-1da7-4376-b952-f7c31c87bed2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dc80bbb0-0922-4b8e-867f-fcc67b8ec44e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e72e0338-f65a-4c7c-b16d-b0a086e22b1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e72e0338-f65a-4c7c-b16d-b0a086e22b1e
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e72e0338-f65a-4c7c-b16d-b0a086e22b1e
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
correlation: qa-5dd36b45-b560-49b2-9edd-6131f87ee140

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dd36b45-b560-49b2-9edd-6131f87ee140
Content-Type: application/json

--- request body ---
{"handle":"qa-392784956a8a","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5dd36b45-b560-49b2-9edd-6131f87ee140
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5dd36b45-b560-49b2-9edd-6131f87ee140"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c069ef52-ca1b-45e3-9fc1-266299389bad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c069ef52-ca1b-45e3-9fc1-266299389bad
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c069ef52-ca1b-45e3-9fc1-266299389bad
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
correlation: qa-35b577f8-0b47-4998-b57c-59594c580530

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35b577f8-0b47-4998-b57c-59594c580530
Content-Type: application/json

--- request body ---
{"handle":"qa-a59eeaabc10c","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35b577f8-0b47-4998-b57c-59594c580530
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-35b577f8-0b47-4998-b57c-59594c580530"}
```
