# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-42fe9c0d-d10d-4d89-8761-ac158440d35a` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-4792721d-ffcb-44b4-b2ee-1c79861ce80b` |
| 3 | `POST /v1/auth/token` | 200 | 57 | `qa-eac08558-5377-4abe-9205-349b28e59809` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-56f54557-b359-4e36-8e58-492800fa4b99` |
| 5 | `PATCH /v1/accounts/me` | 422 | 24 | `qa-df32cf00-c91d-4e18-a4e1-d76547ea08f3` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-d88ef9e9-54ee-457f-accf-1097dbaa4caf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-453f3ae5-a3cc-42d4-b08a-306950bdd5e3` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-c3925ac0-eeb8-4c29-afc5-ab0be6f02990` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-5eb77473-8f34-416e-9d6c-c1e007c72685` |
| 10 | `POST /v1/auth/token` | 401 | 39 | `qa-41a7bef4-0967-4f49-8348-88f0b3e7491f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-42fe9c0d-d10d-4d89-8761-ac158440d35a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42fe9c0d-d10d-4d89-8761-ac158440d35a
Content-Type: application/json

--- request body ---
{"handle":"qa-5a0a14e81de2","displayName":"QA 5a0a14e81de2","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-42fe9c0d-d10d-4d89-8761-ac158440d35a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Location: /v1/accounts/qa-5a0a14e81de2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf14ef0a-a8ef-4d42-a2ad-b92666609a5e","handle":"qa-5a0a14e81de2","displayName":"QA 5a0a14e81de2","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.782081705Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4792721d-ffcb-44b4-b2ee-1c79861ce80b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4792721d-ffcb-44b4-b2ee-1c79861ce80b
Content-Type: application/json

--- request body ---
{"handle":"qa-020ebc526d44","displayName":"QA 020ebc526d44","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4792721d-ffcb-44b4-b2ee-1c79861ce80b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Location: /v1/accounts/qa-020ebc526d44
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b44ac847-a72b-45d3-bd62-d4ee5f7e7f4d","handle":"qa-020ebc526d44","displayName":"QA 020ebc526d44","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.830325256Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eac08558-5377-4abe-9205-349b28e59809

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eac08558-5377-4abe-9205-349b28e59809
Content-Type: application/json

--- request body ---
{"handle":"qa-5a0a14e81de2","password":"****"}

--- response: 200 in 57 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-eac08558-5377-4abe-9205-349b28e59809
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf14ef0a-a8ef-4d42-a2ad-b92666609a5e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-56f54557-b359-4e36-8e58-492800fa4b99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56f54557-b359-4e36-8e58-492800fa4b99
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-020ebc526d44","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-56f54557-b359-4e36-8e58-492800fa4b99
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
Location: /v1/conversations/cnv_402d80af-8aa3-4943-867b-b4b88470764c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_402d80af-8aa3-4943-867b-b4b88470764c","subject":"Error contract","status":"open","region":"eu","participants":["qa-5a0a14e81de2","qa-020ebc526d44"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.966086896Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-df32cf00-c91d-4e18-a4e1-d76547ea08f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df32cf00-c91d-4e18-a4e1-d76547ea08f3
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df32cf00-c91d-4e18-a4e1-d76547ea08f3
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-df32cf00-c91d-4e18-a4e1-d76547ea08f3","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d88ef9e9-54ee-457f-accf-1097dbaa4caf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d88ef9e9-54ee-457f-accf-1097dbaa4caf
Content-Type: application/json

--- request body ---
{"handle":"qa-020ebc526d44","password":"****"}

--- response: 200 in 50 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d88ef9e9-54ee-457f-accf-1097dbaa4caf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b44ac847-a72b-45d3-bd62-d4ee5f7e7f4d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-453f3ae5-a3cc-42d4-b08a-306950bdd5e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-453f3ae5-a3cc-42d4-b08a-306950bdd5e3
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-453f3ae5-a3cc-42d4-b08a-306950bdd5e3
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
correlation: qa-c3925ac0-eeb8-4c29-afc5-ab0be6f02990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3925ac0-eeb8-4c29-afc5-ab0be6f02990
Content-Type: application/json

--- request body ---
{"handle":"qa-020ebc526d44","password":"****"}

--- response: 401 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3925ac0-eeb8-4c29-afc5-ab0be6f02990
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c3925ac0-eeb8-4c29-afc5-ab0be6f02990"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5eb77473-8f34-416e-9d6c-c1e007c72685

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eb77473-8f34-416e-9d6c-c1e007c72685
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5eb77473-8f34-416e-9d6c-c1e007c72685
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
correlation: qa-41a7bef4-0967-4f49-8348-88f0b3e7491f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41a7bef4-0967-4f49-8348-88f0b3e7491f
Content-Type: application/json

--- request body ---
{"handle":"qa-5a0a14e81de2","password":"****"}

--- response: 401 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41a7bef4-0967-4f49-8348-88f0b3e7491f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-41a7bef4-0967-4f49-8348-88f0b3e7491f"}
```
