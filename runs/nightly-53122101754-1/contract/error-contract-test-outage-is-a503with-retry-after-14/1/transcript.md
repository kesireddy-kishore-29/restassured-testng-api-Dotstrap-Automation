# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-acb07317-ec26-491b-842f-51a46120878f` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-bb44add1-dcea-49ea-9b06-b1277d34abbd` |
| 3 | `POST /v1/auth/token` | 200 | 78 | `qa-9179c560-9989-4331-a889-ecca4a0fdd7c` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-642eab5b-6a75-4716-ad1a-533aa3065100` |
| 5 | `GET /v1/credits/ledger` | 503 | 12 | `qa-e37d6dfd-be2b-493d-b7d7-54c88c2acf82` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-a427da80-c737-458a-a1e9-66a24095b1e1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-1e27a200-c6df-4e6f-a2e1-542c173bc860` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-4767c8d3-db08-4feb-a6ab-14b7475bb879` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-773cd0df-e1df-48c9-8a8f-155d11c72add` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-63df76a6-dfcb-44db-b6bb-5f7dd9d2b8f5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-acb07317-ec26-491b-842f-51a46120878f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acb07317-ec26-491b-842f-51a46120878f
Content-Type: application/json

--- request body ---
{"handle":"qa-7c2a85bc7a39","displayName":"QA 7c2a85bc7a39","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-acb07317-ec26-491b-842f-51a46120878f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Location: /v1/accounts/qa-7c2a85bc7a39
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40da0b2f-0446-404f-94a0-cf314c1dac89","handle":"qa-7c2a85bc7a39","displayName":"QA 7c2a85bc7a39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.173697375Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bb44add1-dcea-49ea-9b06-b1277d34abbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb44add1-dcea-49ea-9b06-b1277d34abbd
Content-Type: application/json

--- request body ---
{"handle":"qa-f2d66465e810","displayName":"QA f2d66465e810","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb44add1-dcea-49ea-9b06-b1277d34abbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 6
Location: /v1/accounts/qa-f2d66465e810
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fc5782c4-82cd-4686-be62-7f1e9275afb2","handle":"qa-f2d66465e810","displayName":"QA f2d66465e810","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.231124226Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9179c560-9989-4331-a889-ecca4a0fdd7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9179c560-9989-4331-a889-ecca4a0fdd7c
Content-Type: application/json

--- request body ---
{"handle":"qa-7c2a85bc7a39","password":"****"}

--- response: 200 in 78 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-9179c560-9989-4331-a889-ecca4a0fdd7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40da0b2f-0446-404f-94a0-cf314c1dac89"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-642eab5b-6a75-4716-ad1a-533aa3065100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-642eab5b-6a75-4716-ad1a-533aa3065100
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f2d66465e810","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-642eab5b-6a75-4716-ad1a-533aa3065100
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
Location: /v1/conversations/cnv_3c723fff-6040-434c-b630-c64598f4d700
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3c723fff-6040-434c-b630-c64598f4d700","subject":"Error contract","status":"open","region":"eu","participants":["qa-7c2a85bc7a39","qa-f2d66465e810"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.370537359Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-e37d6dfd-be2b-493d-b7d7-54c88c2acf82

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 3cb67732-b7f5-47a8-81ce-f870649bc8b4
X-Correlation-Id: qa-e37d6dfd-be2b-493d-b7d7-54c88c2acf82
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e37d6dfd-be2b-493d-b7d7-54c88c2acf82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-e37d6dfd-be2b-493d-b7d7-54c88c2acf82"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a427da80-c737-458a-a1e9-66a24095b1e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a427da80-c737-458a-a1e9-66a24095b1e1
Content-Type: application/json

--- request body ---
{"handle":"qa-f2d66465e810","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a427da80-c737-458a-a1e9-66a24095b1e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc5782c4-82cd-4686-be62-7f1e9275afb2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e27a200-c6df-4e6f-a2e1-542c173bc860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e27a200-c6df-4e6f-a2e1-542c173bc860
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e27a200-c6df-4e6f-a2e1-542c173bc860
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
correlation: qa-4767c8d3-db08-4feb-a6ab-14b7475bb879

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4767c8d3-db08-4feb-a6ab-14b7475bb879
Content-Type: application/json

--- request body ---
{"handle":"qa-f2d66465e810","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4767c8d3-db08-4feb-a6ab-14b7475bb879
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4767c8d3-db08-4feb-a6ab-14b7475bb879"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-773cd0df-e1df-48c9-8a8f-155d11c72add

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-773cd0df-e1df-48c9-8a8f-155d11c72add
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-773cd0df-e1df-48c9-8a8f-155d11c72add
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
correlation: qa-63df76a6-dfcb-44db-b6bb-5f7dd9d2b8f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63df76a6-dfcb-44db-b6bb-5f7dd9d2b8f5
Content-Type: application/json

--- request body ---
{"handle":"qa-7c2a85bc7a39","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63df76a6-dfcb-44db-b6bb-5f7dd9d2b8f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-63df76a6-dfcb-44db-b6bb-5f7dd9d2b8f5"}
```
