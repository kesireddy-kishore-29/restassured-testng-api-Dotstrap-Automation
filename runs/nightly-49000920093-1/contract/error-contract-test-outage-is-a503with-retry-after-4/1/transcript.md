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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-f30dbb40-9e23-4b59-b447-8a7f9b683481` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-adea30b2-d2a3-47cf-a95a-5d5ffa74cf02` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-76217b69-b955-4d07-98bc-1d9431cd93c5` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-dac811d3-51c5-45e8-9a6b-d63265571006` |
| 5 | `DELETE /v1/accounts/me` | 503 | 19 | `qa-38268848-9c2b-4e11-b841-c11bc336aff8` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-4a4f47a0-29cb-4ae2-8c7a-dcedcddd070f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-7b69f955-b3a9-47ee-941a-2ad1ffa1a1a5` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-984097ed-f4bf-4d0b-a6f2-bddf213ffa60` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-215b50ea-8034-4299-a35e-619730e29be5` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-b2a7430a-6a79-468d-8c2d-62416e485453` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f30dbb40-9e23-4b59-b447-8a7f9b683481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f30dbb40-9e23-4b59-b447-8a7f9b683481
Content-Type: application/json

--- request body ---
{"handle":"qa-bdb1a6c351a8","displayName":"QA bdb1a6c351a8","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-f30dbb40-9e23-4b59-b447-8a7f9b683481
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Location: /v1/accounts/qa-bdb1a6c351a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bdd0f388-08c4-441a-97bf-26aaf61d12b2","handle":"qa-bdb1a6c351a8","displayName":"QA bdb1a6c351a8","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.840385466Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-adea30b2-d2a3-47cf-a95a-5d5ffa74cf02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adea30b2-d2a3-47cf-a95a-5d5ffa74cf02
Content-Type: application/json

--- request body ---
{"handle":"qa-1429ae02f6e3","displayName":"QA 1429ae02f6e3","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-adea30b2-d2a3-47cf-a95a-5d5ffa74cf02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Location: /v1/accounts/qa-1429ae02f6e3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55fb14b9-d155-4210-b043-667d8da7aa09","handle":"qa-1429ae02f6e3","displayName":"QA 1429ae02f6e3","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.914351789Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-76217b69-b955-4d07-98bc-1d9431cd93c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76217b69-b955-4d07-98bc-1d9431cd93c5
Content-Type: application/json

--- request body ---
{"handle":"qa-bdb1a6c351a8","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-76217b69-b955-4d07-98bc-1d9431cd93c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bdd0f388-08c4-441a-97bf-26aaf61d12b2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dac811d3-51c5-45e8-9a6b-d63265571006

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dac811d3-51c5-45e8-9a6b-d63265571006
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1429ae02f6e3","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-dac811d3-51c5-45e8-9a6b-d63265571006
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
Location: /v1/conversations/cnv_a0406b1e-e0fc-4fcc-8a82-c42c28a5a6f8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a0406b1e-e0fc-4fcc-8a82-c42c28a5a6f8","subject":"Error contract","status":"open","region":"eu","participants":["qa-bdb1a6c351a8","qa-1429ae02f6e3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:09.991757829Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38268848-9c2b-4e11-b841-c11bc336aff8

--- request headers ---
Accept: application/json
X-Fault-Key: de2f15c0-a158-435b-99fd-159a55425a0b
X-Fault: unavailable-once
X-Correlation-Id: qa-38268848-9c2b-4e11-b841-c11bc336aff8
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38268848-9c2b-4e11-b841-c11bc336aff8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-38268848-9c2b-4e11-b841-c11bc336aff8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4a4f47a0-29cb-4ae2-8c7a-dcedcddd070f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a4f47a0-29cb-4ae2-8c7a-dcedcddd070f
Content-Type: application/json

--- request body ---
{"handle":"qa-1429ae02f6e3","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a4f47a0-29cb-4ae2-8c7a-dcedcddd070f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55fb14b9-d155-4210-b043-667d8da7aa09"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7b69f955-b3a9-47ee-941a-2ad1ffa1a1a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b69f955-b3a9-47ee-941a-2ad1ffa1a1a5
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7b69f955-b3a9-47ee-941a-2ad1ffa1a1a5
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
correlation: qa-984097ed-f4bf-4d0b-a6f2-bddf213ffa60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-984097ed-f4bf-4d0b-a6f2-bddf213ffa60
Content-Type: application/json

--- request body ---
{"handle":"qa-1429ae02f6e3","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-984097ed-f4bf-4d0b-a6f2-bddf213ffa60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-984097ed-f4bf-4d0b-a6f2-bddf213ffa60"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-215b50ea-8034-4299-a35e-619730e29be5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-215b50ea-8034-4299-a35e-619730e29be5
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-215b50ea-8034-4299-a35e-619730e29be5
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
correlation: qa-b2a7430a-6a79-468d-8c2d-62416e485453

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2a7430a-6a79-468d-8c2d-62416e485453
Content-Type: application/json

--- request body ---
{"handle":"qa-bdb1a6c351a8","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2a7430a-6a79-468d-8c2d-62416e485453
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2a7430a-6a79-468d-8c2d-62416e485453"}
```
