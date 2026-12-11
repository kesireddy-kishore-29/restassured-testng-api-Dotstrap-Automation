# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 62 | `qa-4fdadb52-977e-434d-910a-419f9ae915a1` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-d828b1ff-8543-4100-853e-2ca99e4df310` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-1973aef1-cc34-482a-bb0f-e09984ab81bf` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-ef175e8a-97ea-4460-8880-08678d3e243b` |
| 5 | `POST /v1/accounts` | 400 | 10 | `qa-993de712-f79d-4ece-8cd6-e2aa030a5549` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-b303b24b-ef3b-4b98-9322-c7585606ef46` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-00411d5e-5271-446f-b0a0-cc2eca725fce` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-c913ba1d-3929-40a6-b4db-cc31b4578bb6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-753d6a90-ae4b-40da-b6b0-a53828f70d23` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-1ac6e46c-165e-4d23-a73c-b4e00efcc4d5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4fdadb52-977e-434d-910a-419f9ae915a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fdadb52-977e-434d-910a-419f9ae915a1
Content-Type: application/json

--- request body ---
{"handle":"qa-b2b9a140967e","displayName":"QA b2b9a140967e","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fdadb52-977e-434d-910a-419f9ae915a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Location: /v1/accounts/qa-b2b9a140967e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f5f1c248-0eb5-4ee9-bfdd-a21b08eb59b4","handle":"qa-b2b9a140967e","displayName":"QA b2b9a140967e","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.921319119Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d828b1ff-8543-4100-853e-2ca99e4df310

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d828b1ff-8543-4100-853e-2ca99e4df310
Content-Type: application/json

--- request body ---
{"handle":"qa-ff496faff43b","displayName":"QA ff496faff43b","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-d828b1ff-8543-4100-853e-2ca99e4df310
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Location: /v1/accounts/qa-ff496faff43b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e5e8a52-9c17-4673-a533-b99eaf68bc04","handle":"qa-ff496faff43b","displayName":"QA ff496faff43b","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.981996851Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1973aef1-cc34-482a-bb0f-e09984ab81bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1973aef1-cc34-482a-bb0f-e09984ab81bf
Content-Type: application/json

--- request body ---
{"handle":"qa-b2b9a140967e","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1973aef1-cc34-482a-bb0f-e09984ab81bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f5f1c248-0eb5-4ee9-bfdd-a21b08eb59b4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ef175e8a-97ea-4460-8880-08678d3e243b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef175e8a-97ea-4460-8880-08678d3e243b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ff496faff43b","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef175e8a-97ea-4460-8880-08678d3e243b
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
Location: /v1/conversations/cnv_86189cc7-7e9e-4963-b878-75f876dc3ab2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_86189cc7-7e9e-4963-b878-75f876dc3ab2","subject":"Error contract","status":"open","region":"eu","participants":["qa-b2b9a140967e","qa-ff496faff43b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.060510063Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-993de712-f79d-4ece-8cd6-e2aa030a5549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-993de712-f79d-4ece-8cd6-e2aa030a5549
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-993de712-f79d-4ece-8cd6-e2aa030a5549
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-993de712-f79d-4ece-8cd6-e2aa030a5549"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b303b24b-ef3b-4b98-9322-c7585606ef46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b303b24b-ef3b-4b98-9322-c7585606ef46
Content-Type: application/json

--- request body ---
{"handle":"qa-ff496faff43b","password":"****"}

--- response: 200 in 52 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b303b24b-ef3b-4b98-9322-c7585606ef46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e5e8a52-9c17-4673-a533-b99eaf68bc04"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00411d5e-5271-446f-b0a0-cc2eca725fce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00411d5e-5271-446f-b0a0-cc2eca725fce
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00411d5e-5271-446f-b0a0-cc2eca725fce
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
correlation: qa-c913ba1d-3929-40a6-b4db-cc31b4578bb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c913ba1d-3929-40a6-b4db-cc31b4578bb6
Content-Type: application/json

--- request body ---
{"handle":"qa-ff496faff43b","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c913ba1d-3929-40a6-b4db-cc31b4578bb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c913ba1d-3929-40a6-b4db-cc31b4578bb6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-753d6a90-ae4b-40da-b6b0-a53828f70d23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-753d6a90-ae4b-40da-b6b0-a53828f70d23
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-753d6a90-ae4b-40da-b6b0-a53828f70d23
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
correlation: qa-1ac6e46c-165e-4d23-a73c-b4e00efcc4d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ac6e46c-165e-4d23-a73c-b4e00efcc4d5
Content-Type: application/json

--- request body ---
{"handle":"qa-b2b9a140967e","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ac6e46c-165e-4d23-a73c-b4e00efcc4d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1ac6e46c-165e-4d23-a73c-b4e00efcc4d5"}
```
