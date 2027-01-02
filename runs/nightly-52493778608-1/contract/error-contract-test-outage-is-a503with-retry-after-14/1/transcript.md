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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-e463c3ab-872d-4f1f-b33c-80fb0024ff05` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-aedd312c-36d6-410a-9382-70d5ad986098` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-c9636046-51e9-474b-b5ad-acd1ca3dd417` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-e4b56fc9-0d6d-413d-9154-a05254ffa355` |
| 5 | `GET /v1/credits/ledger` | 503 | 17 | `qa-8a70424f-5a61-47d0-b52a-6a1fc71adf7a` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-b3e8aa34-ff52-4dc1-aa9c-b6d2137c0668` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-0a6eb99c-b4ff-4011-8443-c2ff9bd0e308` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-7ee5ca03-97db-4f51-9079-ee802dc359d5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-938831c4-edb8-47af-9244-d24e67ea39a1` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-99521069-d13c-4d02-a7c9-d4163f418973` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e463c3ab-872d-4f1f-b33c-80fb0024ff05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e463c3ab-872d-4f1f-b33c-80fb0024ff05
Content-Type: application/json

--- request body ---
{"handle":"qa-5a4a78874e1d","displayName":"QA 5a4a78874e1d","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e463c3ab-872d-4f1f-b33c-80fb0024ff05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Location: /v1/accounts/qa-5a4a78874e1d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_317da722-ab7d-4709-88fa-a3980dd02765","handle":"qa-5a4a78874e1d","displayName":"QA 5a4a78874e1d","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.231692537Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-aedd312c-36d6-410a-9382-70d5ad986098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aedd312c-36d6-410a-9382-70d5ad986098
Content-Type: application/json

--- request body ---
{"handle":"qa-b8359740f0ff","displayName":"QA b8359740f0ff","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-aedd312c-36d6-410a-9382-70d5ad986098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Location: /v1/accounts/qa-b8359740f0ff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_028b12a2-57ad-452b-acd3-ae94a91888f3","handle":"qa-b8359740f0ff","displayName":"QA b8359740f0ff","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.280259455Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c9636046-51e9-474b-b5ad-acd1ca3dd417

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9636046-51e9-474b-b5ad-acd1ca3dd417
Content-Type: application/json

--- request body ---
{"handle":"qa-5a4a78874e1d","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9636046-51e9-474b-b5ad-acd1ca3dd417
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_317da722-ab7d-4709-88fa-a3980dd02765"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e4b56fc9-0d6d-413d-9154-a05254ffa355

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4b56fc9-0d6d-413d-9154-a05254ffa355
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b8359740f0ff","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4b56fc9-0d6d-413d-9154-a05254ffa355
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
Location: /v1/conversations/cnv_c3be5924-f41c-47ec-9959-a58ad0cee48a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c3be5924-f41c-47ec-9959-a58ad0cee48a","subject":"Error contract","status":"open","region":"eu","participants":["qa-5a4a78874e1d","qa-b8359740f0ff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.340148338Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8a70424f-5a61-47d0-b52a-6a1fc71adf7a

--- request headers ---
Accept: application/json
X-Fault-Key: 80d5d4c7-e1a9-4d58-9331-0347285602c2
X-Fault: unavailable-once
X-Correlation-Id: qa-8a70424f-5a61-47d0-b52a-6a1fc71adf7a
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a70424f-5a61-47d0-b52a-6a1fc71adf7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-8a70424f-5a61-47d0-b52a-6a1fc71adf7a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b3e8aa34-ff52-4dc1-aa9c-b6d2137c0668

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3e8aa34-ff52-4dc1-aa9c-b6d2137c0668
Content-Type: application/json

--- request body ---
{"handle":"qa-b8359740f0ff","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3e8aa34-ff52-4dc1-aa9c-b6d2137c0668
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_028b12a2-57ad-452b-acd3-ae94a91888f3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a6eb99c-b4ff-4011-8443-c2ff9bd0e308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a6eb99c-b4ff-4011-8443-c2ff9bd0e308
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a6eb99c-b4ff-4011-8443-c2ff9bd0e308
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
correlation: qa-7ee5ca03-97db-4f51-9079-ee802dc359d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ee5ca03-97db-4f51-9079-ee802dc359d5
Content-Type: application/json

--- request body ---
{"handle":"qa-b8359740f0ff","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ee5ca03-97db-4f51-9079-ee802dc359d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ee5ca03-97db-4f51-9079-ee802dc359d5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-938831c4-edb8-47af-9244-d24e67ea39a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-938831c4-edb8-47af-9244-d24e67ea39a1
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-938831c4-edb8-47af-9244-d24e67ea39a1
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
correlation: qa-99521069-d13c-4d02-a7c9-d4163f418973

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99521069-d13c-4d02-a7c9-d4163f418973
Content-Type: application/json

--- request body ---
{"handle":"qa-5a4a78874e1d","password":"****"}

--- response: 401 in 37 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99521069-d13c-4d02-a7c9-d4163f418973
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99521069-d13c-4d02-a7c9-d4163f418973"}
```
