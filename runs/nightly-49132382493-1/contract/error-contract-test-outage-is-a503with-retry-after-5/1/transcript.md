# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 61 | `qa-e32c0c82-40a9-4551-81b6-68e4694a2976` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-a670bb45-3e0c-46d3-8ff0-a1d3e2413b27` |
| 3 | `POST /v1/auth/token` | 200 | 60 | `qa-7c6e2464-8efa-4349-8fdf-3a8c0102e29d` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-cfa66123-76b7-41ac-a105-3a1e9d5ce9b2` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 39 | `qa-f220b2cb-8e72-48a0-8879-df67d8068696` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-126cc1a6-d615-404a-a0d6-4c17abcbae02` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-426c4b03-b68b-44d8-81fe-5457bc906262` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-6938b7b1-1b59-4cba-9b19-ef9fa1340d5a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-23a1c67e-5829-44d7-b913-adaeffe13ecf` |
| 10 | `POST /v1/auth/token` | 401 | 41 | `qa-2dd6d505-949a-4ee2-86bf-2145a4e671e7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e32c0c82-40a9-4551-81b6-68e4694a2976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e32c0c82-40a9-4551-81b6-68e4694a2976
Content-Type: application/json

--- request body ---
{"handle":"qa-cc7c3666e222","displayName":"QA cc7c3666e222","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-e32c0c82-40a9-4551-81b6-68e4694a2976
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Location: /v1/accounts/qa-cc7c3666e222
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a1e4db5-f63c-4877-a75b-c469eed1f53b","handle":"qa-cc7c3666e222","displayName":"QA cc7c3666e222","region":"eu","role":"user","createdAt":"2026-12-13T16:11:39.991192639Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a670bb45-3e0c-46d3-8ff0-a1d3e2413b27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a670bb45-3e0c-46d3-8ff0-a1d3e2413b27
Content-Type: application/json

--- request body ---
{"handle":"qa-c11d81555328","displayName":"QA c11d81555328","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a670bb45-3e0c-46d3-8ff0-a1d3e2413b27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 7
Location: /v1/accounts/qa-c11d81555328
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dda6446d-dd48-4521-899d-622c8617a778","handle":"qa-c11d81555328","displayName":"QA c11d81555328","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.069208483Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7c6e2464-8efa-4349-8fdf-3a8c0102e29d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c6e2464-8efa-4349-8fdf-3a8c0102e29d
Content-Type: application/json

--- request body ---
{"handle":"qa-cc7c3666e222","password":"****"}

--- response: 200 in 60 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c6e2464-8efa-4349-8fdf-3a8c0102e29d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a1e4db5-f63c-4877-a75b-c469eed1f53b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cfa66123-76b7-41ac-a105-3a1e9d5ce9b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfa66123-76b7-41ac-a105-3a1e9d5ce9b2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c11d81555328","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfa66123-76b7-41ac-a105-3a1e9d5ce9b2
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
Location: /v1/conversations/cnv_19eddf8c-648b-4849-9a61-281451f834a6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_19eddf8c-648b-4849-9a61-281451f834a6","subject":"Error contract","status":"open","region":"eu","participants":["qa-cc7c3666e222","qa-c11d81555328"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.249882864Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-cc7c3666e222
correlation: qa-f220b2cb-8e72-48a0-8879-df67d8068696

--- request headers ---
Accept: application/json
X-Fault-Key: 5928a2f2-c8c8-47e9-80ca-ba3e9af9f7f2
X-Fault: unavailable-once
X-Correlation-Id: qa-f220b2cb-8e72-48a0-8879-df67d8068696
Content-Type: application/json

--- response: 503 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f220b2cb-8e72-48a0-8879-df67d8068696
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-cc7c3666e222","correlationId":"qa-f220b2cb-8e72-48a0-8879-df67d8068696"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-126cc1a6-d615-404a-a0d6-4c17abcbae02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-126cc1a6-d615-404a-a0d6-4c17abcbae02
Content-Type: application/json

--- request body ---
{"handle":"qa-c11d81555328","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-126cc1a6-d615-404a-a0d6-4c17abcbae02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dda6446d-dd48-4521-899d-622c8617a778"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-426c4b03-b68b-44d8-81fe-5457bc906262

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426c4b03-b68b-44d8-81fe-5457bc906262
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-426c4b03-b68b-44d8-81fe-5457bc906262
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
correlation: qa-6938b7b1-1b59-4cba-9b19-ef9fa1340d5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6938b7b1-1b59-4cba-9b19-ef9fa1340d5a
Content-Type: application/json

--- request body ---
{"handle":"qa-c11d81555328","password":"****"}

--- response: 401 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6938b7b1-1b59-4cba-9b19-ef9fa1340d5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6938b7b1-1b59-4cba-9b19-ef9fa1340d5a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23a1c67e-5829-44d7-b913-adaeffe13ecf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23a1c67e-5829-44d7-b913-adaeffe13ecf
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23a1c67e-5829-44d7-b913-adaeffe13ecf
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
correlation: qa-2dd6d505-949a-4ee2-86bf-2145a4e671e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dd6d505-949a-4ee2-86bf-2145a4e671e7
Content-Type: application/json

--- request body ---
{"handle":"qa-cc7c3666e222","password":"****"}

--- response: 401 in 41 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2dd6d505-949a-4ee2-86bf-2145a4e671e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2dd6d505-949a-4ee2-86bf-2145a4e671e7"}
```
