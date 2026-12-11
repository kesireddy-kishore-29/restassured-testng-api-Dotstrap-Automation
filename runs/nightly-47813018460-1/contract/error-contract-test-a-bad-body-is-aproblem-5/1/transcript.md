# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-ed2e4baa-15df-4d44-b425-857f866c19f1` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-9ab91228-d546-4c28-bbb8-46d0fd6eb7a4` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-bf4693b3-56f3-4527-893a-6ad1a2b06426` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-fb97d863-2481-464e-8b34-adae9cee1e5b` |
| 5 | `POST /v1/accounts` | 422 | 37 | `qa-7ea9ac8e-846a-4030-81b0-4891692d217f` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-27d4e0b2-04a9-4a7b-8578-7493870af8d3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-bdfae539-7f34-4f6f-a915-020d1612cdc8` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-236e4da8-ecee-4731-85fd-7a70f296292f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-00aad2b3-e047-4d8b-90d6-68f0046fa3c6` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-d4f32662-8d11-40cc-adce-9cd94f2252c1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ed2e4baa-15df-4d44-b425-857f866c19f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed2e4baa-15df-4d44-b425-857f866c19f1
Content-Type: application/json

--- request body ---
{"handle":"qa-aedc77df094b","displayName":"QA aedc77df094b","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed2e4baa-15df-4d44-b425-857f866c19f1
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
Location: /v1/accounts/qa-aedc77df094b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c8d9044b-ee06-4fe5-9bf2-dc3f6061d539","handle":"qa-aedc77df094b","displayName":"QA aedc77df094b","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.001757715Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9ab91228-d546-4c28-bbb8-46d0fd6eb7a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ab91228-d546-4c28-bbb8-46d0fd6eb7a4
Content-Type: application/json

--- request body ---
{"handle":"qa-1b81d2b9d16a","displayName":"QA 1b81d2b9d16a","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ab91228-d546-4c28-bbb8-46d0fd6eb7a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Location: /v1/accounts/qa-1b81d2b9d16a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e76b95b9-18bc-4a5b-bbcd-f4abe88cd7c0","handle":"qa-1b81d2b9d16a","displayName":"QA 1b81d2b9d16a","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.084823911Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bf4693b3-56f3-4527-893a-6ad1a2b06426

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf4693b3-56f3-4527-893a-6ad1a2b06426
Content-Type: application/json

--- request body ---
{"handle":"qa-aedc77df094b","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf4693b3-56f3-4527-893a-6ad1a2b06426
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c8d9044b-ee06-4fe5-9bf2-dc3f6061d539"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fb97d863-2481-464e-8b34-adae9cee1e5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb97d863-2481-464e-8b34-adae9cee1e5b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1b81d2b9d16a","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb97d863-2481-464e-8b34-adae9cee1e5b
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
Location: /v1/conversations/cnv_c31d5657-3d1e-48ea-93e3-c1f5cc96a130
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c31d5657-3d1e-48ea-93e3-c1f5cc96a130","subject":"Error contract","status":"open","region":"eu","participants":["qa-aedc77df094b","qa-1b81d2b9d16a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.200582635Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-7ea9ac8e-846a-4030-81b0-4891692d217f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ea9ac8e-846a-4030-81b0-4891692d217f
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 37 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ea9ac8e-846a-4030-81b0-4891692d217f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-7ea9ac8e-846a-4030-81b0-4891692d217f","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-27d4e0b2-04a9-4a7b-8578-7493870af8d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27d4e0b2-04a9-4a7b-8578-7493870af8d3
Content-Type: application/json

--- request body ---
{"handle":"qa-1b81d2b9d16a","password":"****"}

--- response: 200 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-27d4e0b2-04a9-4a7b-8578-7493870af8d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e76b95b9-18bc-4a5b-bbcd-f4abe88cd7c0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bdfae539-7f34-4f6f-a915-020d1612cdc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdfae539-7f34-4f6f-a915-020d1612cdc8
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bdfae539-7f34-4f6f-a915-020d1612cdc8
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
correlation: qa-236e4da8-ecee-4731-85fd-7a70f296292f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-236e4da8-ecee-4731-85fd-7a70f296292f
Content-Type: application/json

--- request body ---
{"handle":"qa-1b81d2b9d16a","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-236e4da8-ecee-4731-85fd-7a70f296292f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-236e4da8-ecee-4731-85fd-7a70f296292f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00aad2b3-e047-4d8b-90d6-68f0046fa3c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00aad2b3-e047-4d8b-90d6-68f0046fa3c6
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00aad2b3-e047-4d8b-90d6-68f0046fa3c6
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
correlation: qa-d4f32662-8d11-40cc-adce-9cd94f2252c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4f32662-8d11-40cc-adce-9cd94f2252c1
Content-Type: application/json

--- request body ---
{"handle":"qa-aedc77df094b","password":"****"}

--- response: 401 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4f32662-8d11-40cc-adce-9cd94f2252c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4f32662-8d11-40cc-adce-9cd94f2252c1"}
```
