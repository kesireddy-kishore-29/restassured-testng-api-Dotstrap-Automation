# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-185d9b3e-365e-4ed3-86e6-f904a6ab4f82` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-7c16df21-7503-45af-bb73-8515bdcded95` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-1e2da5fa-f110-4783-940c-48ef6fd2ec9f` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-9bdee160-70fc-4c15-a0dc-4fac99983662` |
| 5 | `POST /v1/credits/purchases` | 422 | 14 | `qa-a804426c-56ec-41b6-973e-9295a1afabcf` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-1f1ef226-d087-49b7-a0e2-01d0d4c0e1cc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-12c1983e-035e-4ec3-bbd0-db38bec57e8f` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-0b414563-6436-4198-b0ff-7839949cb39b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-4a74a50e-5763-40ba-af38-0a3363ab0940` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-3af0c81d-5d31-4d0e-8995-94298bff9832` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-185d9b3e-365e-4ed3-86e6-f904a6ab4f82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-185d9b3e-365e-4ed3-86e6-f904a6ab4f82
Content-Type: application/json

--- request body ---
{"handle":"qa-a04989d9c74c","displayName":"QA a04989d9c74c","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-185d9b3e-365e-4ed3-86e6-f904a6ab4f82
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
Location: /v1/accounts/qa-a04989d9c74c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6a4b93c3-e091-401d-a544-b714d50518a2","handle":"qa-a04989d9c74c","displayName":"QA a04989d9c74c","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.790846125Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7c16df21-7503-45af-bb73-8515bdcded95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c16df21-7503-45af-bb73-8515bdcded95
Content-Type: application/json

--- request body ---
{"handle":"qa-9bdb9af6e2e5","displayName":"QA 9bdb9af6e2e5","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c16df21-7503-45af-bb73-8515bdcded95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Location: /v1/accounts/qa-9bdb9af6e2e5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54bf057c-c183-4903-aadb-e9393895b4be","handle":"qa-9bdb9af6e2e5","displayName":"QA 9bdb9af6e2e5","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.828115720Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1e2da5fa-f110-4783-940c-48ef6fd2ec9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e2da5fa-f110-4783-940c-48ef6fd2ec9f
Content-Type: application/json

--- request body ---
{"handle":"qa-a04989d9c74c","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e2da5fa-f110-4783-940c-48ef6fd2ec9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6a4b93c3-e091-401d-a544-b714d50518a2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9bdee160-70fc-4c15-a0dc-4fac99983662

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bdee160-70fc-4c15-a0dc-4fac99983662
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9bdb9af6e2e5","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bdee160-70fc-4c15-a0dc-4fac99983662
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
Location: /v1/conversations/cnv_eede820a-9027-4790-be9f-ab934253c12a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eede820a-9027-4790-be9f-ab934253c12a","subject":"Error contract","status":"open","region":"eu","participants":["qa-a04989d9c74c","qa-9bdb9af6e2e5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.909065342Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a804426c-56ec-41b6-973e-9295a1afabcf

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4d2fa7072fbd41bfbd447ac56bfd026a
X-Correlation-Id: qa-a804426c-56ec-41b6-973e-9295a1afabcf
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a804426c-56ec-41b6-973e-9295a1afabcf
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-a804426c-56ec-41b6-973e-9295a1afabcf","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1f1ef226-d087-49b7-a0e2-01d0d4c0e1cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f1ef226-d087-49b7-a0e2-01d0d4c0e1cc
Content-Type: application/json

--- request body ---
{"handle":"qa-9bdb9af6e2e5","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f1ef226-d087-49b7-a0e2-01d0d4c0e1cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54bf057c-c183-4903-aadb-e9393895b4be"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12c1983e-035e-4ec3-bbd0-db38bec57e8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12c1983e-035e-4ec3-bbd0-db38bec57e8f
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12c1983e-035e-4ec3-bbd0-db38bec57e8f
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
correlation: qa-0b414563-6436-4198-b0ff-7839949cb39b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b414563-6436-4198-b0ff-7839949cb39b
Content-Type: application/json

--- request body ---
{"handle":"qa-9bdb9af6e2e5","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b414563-6436-4198-b0ff-7839949cb39b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b414563-6436-4198-b0ff-7839949cb39b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4a74a50e-5763-40ba-af38-0a3363ab0940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a74a50e-5763-40ba-af38-0a3363ab0940
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4a74a50e-5763-40ba-af38-0a3363ab0940
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-3af0c81d-5d31-4d0e-8995-94298bff9832

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3af0c81d-5d31-4d0e-8995-94298bff9832
Content-Type: application/json

--- request body ---
{"handle":"qa-a04989d9c74c","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3af0c81d-5d31-4d0e-8995-94298bff9832
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3af0c81d-5d31-4d0e-8995-94298bff9832"}
```
