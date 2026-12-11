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
| 1 | `POST /v1/accounts` | 201 | 58 | `qa-6c0f9f52-473c-467b-9a43-7d3b4333dfc1` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-de2b52f8-ce4f-4f63-94a9-d180b8518412` |
| 3 | `POST /v1/auth/token` | 200 | 59 | `qa-950904fd-4f85-4153-b3da-d7aaef851a1f` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-183d8f95-7448-47ab-aaf4-2777d039bc3f` |
| 5 | `POST /v1/accounts` | 400 | 23 | `qa-c57011d1-1e56-43c7-afc7-f2724bbc3ab2` |
| 6 | `POST /v1/auth/token` | 200 | 73 | `qa-ba3bbe5d-76f4-40ae-ae14-66e49663bab7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-dac7505f-6560-4555-a34c-f90a534b0729` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-1c7e81e9-58ec-4638-bf58-63a6b5691191` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-40159915-a64e-4dc7-b59b-85cde56c4bea` |
| 10 | `POST /v1/auth/token` | 401 | 31 | `qa-44b4c792-2588-449c-9692-d568c2f533d8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6c0f9f52-473c-467b-9a43-7d3b4333dfc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c0f9f52-473c-467b-9a43-7d3b4333dfc1
Content-Type: application/json

--- request body ---
{"handle":"qa-3a3df7c2500d","displayName":"QA 3a3df7c2500d","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c0f9f52-473c-467b-9a43-7d3b4333dfc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-3a3df7c2500d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c98e858e-e6b5-4165-afea-ebffe530254a","handle":"qa-3a3df7c2500d","displayName":"QA 3a3df7c2500d","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.739602352Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-de2b52f8-ce4f-4f63-94a9-d180b8518412

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de2b52f8-ce4f-4f63-94a9-d180b8518412
Content-Type: application/json

--- request body ---
{"handle":"qa-61addc0b33c8","displayName":"QA 61addc0b33c8","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-de2b52f8-ce4f-4f63-94a9-d180b8518412
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Location: /v1/accounts/qa-61addc0b33c8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b2abc08e-014a-4ec1-8e53-dc776eb8f087","handle":"qa-61addc0b33c8","displayName":"QA 61addc0b33c8","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.825341128Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-950904fd-4f85-4153-b3da-d7aaef851a1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-950904fd-4f85-4153-b3da-d7aaef851a1f
Content-Type: application/json

--- request body ---
{"handle":"qa-3a3df7c2500d","password":"****"}

--- response: 200 in 59 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-950904fd-4f85-4153-b3da-d7aaef851a1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c98e858e-e6b5-4165-afea-ebffe530254a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-183d8f95-7448-47ab-aaf4-2777d039bc3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-183d8f95-7448-47ab-aaf4-2777d039bc3f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-61addc0b33c8","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-183d8f95-7448-47ab-aaf4-2777d039bc3f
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
Location: /v1/conversations/cnv_a4130008-f684-4e56-b83f-a75d83a20ecd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a4130008-f684-4e56-b83f-a75d83a20ecd","subject":"Error contract","status":"open","region":"eu","participants":["qa-3a3df7c2500d","qa-61addc0b33c8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.987732664Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-c57011d1-1e56-43c7-afc7-f2724bbc3ab2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c57011d1-1e56-43c7-afc7-f2724bbc3ab2
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c57011d1-1e56-43c7-afc7-f2724bbc3ab2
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
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-c57011d1-1e56-43c7-afc7-f2724bbc3ab2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ba3bbe5d-76f4-40ae-ae14-66e49663bab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba3bbe5d-76f4-40ae-ae14-66e49663bab7
Content-Type: application/json

--- request body ---
{"handle":"qa-61addc0b33c8","password":"****"}

--- response: 200 in 73 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba3bbe5d-76f4-40ae-ae14-66e49663bab7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b2abc08e-014a-4ec1-8e53-dc776eb8f087"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dac7505f-6560-4555-a34c-f90a534b0729

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dac7505f-6560-4555-a34c-f90a534b0729
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dac7505f-6560-4555-a34c-f90a534b0729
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
correlation: qa-1c7e81e9-58ec-4638-bf58-63a6b5691191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c7e81e9-58ec-4638-bf58-63a6b5691191
Content-Type: application/json

--- request body ---
{"handle":"qa-61addc0b33c8","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c7e81e9-58ec-4638-bf58-63a6b5691191
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c7e81e9-58ec-4638-bf58-63a6b5691191"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-40159915-a64e-4dc7-b59b-85cde56c4bea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40159915-a64e-4dc7-b59b-85cde56c4bea
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-40159915-a64e-4dc7-b59b-85cde56c4bea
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
correlation: qa-44b4c792-2588-449c-9692-d568c2f533d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44b4c792-2588-449c-9692-d568c2f533d8
Content-Type: application/json

--- request body ---
{"handle":"qa-3a3df7c2500d","password":"****"}

--- response: 401 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44b4c792-2588-449c-9692-d568c2f533d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-44b4c792-2588-449c-9692-d568c2f533d8"}
```
