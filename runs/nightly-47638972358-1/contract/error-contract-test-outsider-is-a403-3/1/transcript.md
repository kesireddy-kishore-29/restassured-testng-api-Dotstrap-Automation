# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-7b32c43d-078f-4a08-8dfb-4f193df61353` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-de95cc61-08a0-4034-a7e5-4c630528f2c1` |
| 3 | `POST /v1/accounts` | 201 | 20 | `qa-bacd3d5e-5dbc-4260-bd7d-97f92f2b1415` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-98f4bb0f-dee9-4849-9765-1bbce0be82f6` |
| 5 | `POST /v1/conversations` | 201 | 9 | `qa-5de65c18-0951-4fb4-a1b2-9369dc5ed775` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-a084e693-9ebd-402c-8bd8-2d6f65c40742` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 6 | `qa-f1eae47c-8ad6-4c8b-9d6e-d9c216b52060` |
| 8 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-0a12aedb-bdf6-47c9-a606-f3c48f8994e1` |
| 9 | `POST /v1/auth/token` | 401 | 15 | `qa-f582f300-f8f6-44b2-bc02-7df5ebf83864` |
| 10 | `POST /v1/auth/token` | 200 | 48 | `qa-9ab443e3-2108-4c4f-85ab-4b9523d22c60` |
| 11 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-e7f92ae6-8cbe-40a6-95c4-631777607189` |
| 12 | `POST /v1/auth/token` | 401 | 18 | `qa-6a616881-5723-4e21-b14e-a04d998f0643` |
| 13 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-4e4472ed-8642-422a-aa45-16f5e06b3c92` |
| 14 | `POST /v1/auth/token` | 401 | 29 | `qa-48cdb4d0-611c-4fc5-b855-5dec8dba55f0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7b32c43d-078f-4a08-8dfb-4f193df61353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b32c43d-078f-4a08-8dfb-4f193df61353
Content-Type: application/json

--- request body ---
{"handle":"qa-60560cfc2531","displayName":"QA 60560cfc2531","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b32c43d-078f-4a08-8dfb-4f193df61353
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
Location: /v1/accounts/qa-60560cfc2531
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3fa58542-731b-42fb-a2af-a2445711cb57","handle":"qa-60560cfc2531","displayName":"QA 60560cfc2531","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.160413659Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-de95cc61-08a0-4034-a7e5-4c630528f2c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de95cc61-08a0-4034-a7e5-4c630528f2c1
Content-Type: application/json

--- request body ---
{"handle":"qa-7bdb5909e777","displayName":"QA 7bdb5909e777","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-de95cc61-08a0-4034-a7e5-4c630528f2c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-7bdb5909e777
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a336be81-7e1e-41cf-8c05-50bb2fff2c1f","handle":"qa-7bdb5909e777","displayName":"QA 7bdb5909e777","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.212379981Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-bacd3d5e-5dbc-4260-bd7d-97f92f2b1415

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bacd3d5e-5dbc-4260-bd7d-97f92f2b1415
Content-Type: application/json

--- request body ---
{"handle":"qa-936548810fa0","displayName":"QA 936548810fa0","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bacd3d5e-5dbc-4260-bd7d-97f92f2b1415
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Location: /v1/accounts/qa-936548810fa0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2408e862-a52e-4faa-b5af-eabdd76642d2","handle":"qa-936548810fa0","displayName":"QA 936548810fa0","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.255584275Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-98f4bb0f-dee9-4849-9765-1bbce0be82f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98f4bb0f-dee9-4849-9765-1bbce0be82f6
Content-Type: application/json

--- request body ---
{"handle":"qa-60560cfc2531","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-98f4bb0f-dee9-4849-9765-1bbce0be82f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3fa58542-731b-42fb-a2af-a2445711cb57"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5de65c18-0951-4fb4-a1b2-9369dc5ed775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5de65c18-0951-4fb4-a1b2-9369dc5ed775
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7bdb5909e777","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5de65c18-0951-4fb4-a1b2-9369dc5ed775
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
Location: /v1/conversations/cnv_f658abc8-6237-4b59-9ab3-2c64f13cd382
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f658abc8-6237-4b59-9ab3-2c64f13cd382","subject":"Error contract","status":"open","region":"eu","participants":["qa-60560cfc2531","qa-7bdb5909e777"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.294642214Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a084e693-9ebd-402c-8bd8-2d6f65c40742

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a084e693-9ebd-402c-8bd8-2d6f65c40742
Content-Type: application/json

--- request body ---
{"handle":"qa-936548810fa0","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a084e693-9ebd-402c-8bd8-2d6f65c40742
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2408e862-a52e-4faa-b5af-eabdd76642d2"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_f658abc8-6237-4b59-9ab3-2c64f13cd382/read
correlation: qa-f1eae47c-8ad6-4c8b-9d6e-d9c216b52060

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1eae47c-8ad6-4c8b-9d6e-d9c216b52060
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1eae47c-8ad6-4c8b-9d6e-d9c216b52060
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f658abc8-6237-4b59-9ab3-2c64f13cd382/read","correlationId":"qa-f1eae47c-8ad6-4c8b-9d6e-d9c216b52060"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a12aedb-bdf6-47c9-a606-f3c48f8994e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a12aedb-bdf6-47c9-a606-f3c48f8994e1
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a12aedb-bdf6-47c9-a606-f3c48f8994e1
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-f582f300-f8f6-44b2-bc02-7df5ebf83864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f582f300-f8f6-44b2-bc02-7df5ebf83864
Content-Type: application/json

--- request body ---
{"handle":"qa-936548810fa0","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f582f300-f8f6-44b2-bc02-7df5ebf83864
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f582f300-f8f6-44b2-bc02-7df5ebf83864"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9ab443e3-2108-4c4f-85ab-4b9523d22c60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ab443e3-2108-4c4f-85ab-4b9523d22c60
Content-Type: application/json

--- request body ---
{"handle":"qa-7bdb5909e777","password":"****"}

--- response: 200 in 48 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ab443e3-2108-4c4f-85ab-4b9523d22c60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a336be81-7e1e-41cf-8c05-50bb2fff2c1f"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7f92ae6-8cbe-40a6-95c4-631777607189

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7f92ae6-8cbe-40a6-95c4-631777607189
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7f92ae6-8cbe-40a6-95c4-631777607189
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-6a616881-5723-4e21-b14e-a04d998f0643

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a616881-5723-4e21-b14e-a04d998f0643
Content-Type: application/json

--- request body ---
{"handle":"qa-7bdb5909e777","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a616881-5723-4e21-b14e-a04d998f0643
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a616881-5723-4e21-b14e-a04d998f0643"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4e4472ed-8642-422a-aa45-16f5e06b3c92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e4472ed-8642-422a-aa45-16f5e06b3c92
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4e4472ed-8642-422a-aa45-16f5e06b3c92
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-48cdb4d0-611c-4fc5-b855-5dec8dba55f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48cdb4d0-611c-4fc5-b855-5dec8dba55f0
Content-Type: application/json

--- request body ---
{"handle":"qa-60560cfc2531","password":"****"}

--- response: 401 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48cdb4d0-611c-4fc5-b855-5dec8dba55f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-48cdb4d0-611c-4fc5-b855-5dec8dba55f0"}
```
