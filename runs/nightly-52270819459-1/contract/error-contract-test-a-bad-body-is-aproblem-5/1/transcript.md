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
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-7a9c9335-699c-479c-ac5e-8c92537372e2` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-e0beab7e-92dc-4caa-b12a-54463d709f66` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-85b74ca0-154f-4b1a-a9a9-099564293130` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-c47521fb-e743-45dc-af72-11118a896bf4` |
| 5 | `POST /v1/accounts` | 422 | 14 | `qa-b99c213d-5fa5-476c-adda-5cabe29096e0` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-be9318de-8b98-41ae-acd6-10246739d408` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-02caa454-0896-441e-baeb-d7d613e4ab56` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-0ed7b5a2-b98a-401c-9fe4-963975fcfb44` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-8930f014-b2ba-4ffc-ab53-eb337a6dfe06` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-bce85726-76d3-48cd-8eb2-9472487acb39` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7a9c9335-699c-479c-ac5e-8c92537372e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a9c9335-699c-479c-ac5e-8c92537372e2
Content-Type: application/json

--- request body ---
{"handle":"qa-f94720e9ae4d","displayName":"QA f94720e9ae4d","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a9c9335-699c-479c-ac5e-8c92537372e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 9
Location: /v1/accounts/qa-f94720e9ae4d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_722e664c-da03-4451-9752-6e898bc6be7c","handle":"qa-f94720e9ae4d","displayName":"QA f94720e9ae4d","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.733872071Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e0beab7e-92dc-4caa-b12a-54463d709f66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0beab7e-92dc-4caa-b12a-54463d709f66
Content-Type: application/json

--- request body ---
{"handle":"qa-b1217955ffb2","displayName":"QA b1217955ffb2","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0beab7e-92dc-4caa-b12a-54463d709f66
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
Location: /v1/accounts/qa-b1217955ffb2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ebf337c7-92fa-4653-9873-4677e1403892","handle":"qa-b1217955ffb2","displayName":"QA b1217955ffb2","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.764192385Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-85b74ca0-154f-4b1a-a9a9-099564293130

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85b74ca0-154f-4b1a-a9a9-099564293130
Content-Type: application/json

--- request body ---
{"handle":"qa-f94720e9ae4d","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-85b74ca0-154f-4b1a-a9a9-099564293130
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_722e664c-da03-4451-9752-6e898bc6be7c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c47521fb-e743-45dc-af72-11118a896bf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c47521fb-e743-45dc-af72-11118a896bf4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b1217955ffb2","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c47521fb-e743-45dc-af72-11118a896bf4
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
Location: /v1/conversations/cnv_c4c41c6d-d199-4c4c-8e28-b7f657ee59b6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c4c41c6d-d199-4c4c-8e28-b7f657ee59b6","subject":"Error contract","status":"open","region":"eu","participants":["qa-f94720e9ae4d","qa-b1217955ffb2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:24.860211059Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-b99c213d-5fa5-476c-adda-5cabe29096e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b99c213d-5fa5-476c-adda-5cabe29096e0
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b99c213d-5fa5-476c-adda-5cabe29096e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-b99c213d-5fa5-476c-adda-5cabe29096e0","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-be9318de-8b98-41ae-acd6-10246739d408

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be9318de-8b98-41ae-acd6-10246739d408
Content-Type: application/json

--- request body ---
{"handle":"qa-b1217955ffb2","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-be9318de-8b98-41ae-acd6-10246739d408
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebf337c7-92fa-4653-9873-4677e1403892"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-02caa454-0896-441e-baeb-d7d613e4ab56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02caa454-0896-441e-baeb-d7d613e4ab56
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-02caa454-0896-441e-baeb-d7d613e4ab56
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
correlation: qa-0ed7b5a2-b98a-401c-9fe4-963975fcfb44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ed7b5a2-b98a-401c-9fe4-963975fcfb44
Content-Type: application/json

--- request body ---
{"handle":"qa-b1217955ffb2","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ed7b5a2-b98a-401c-9fe4-963975fcfb44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ed7b5a2-b98a-401c-9fe4-963975fcfb44"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8930f014-b2ba-4ffc-ab53-eb337a6dfe06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8930f014-b2ba-4ffc-ab53-eb337a6dfe06
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8930f014-b2ba-4ffc-ab53-eb337a6dfe06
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
correlation: qa-bce85726-76d3-48cd-8eb2-9472487acb39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bce85726-76d3-48cd-8eb2-9472487acb39
Content-Type: application/json

--- request body ---
{"handle":"qa-f94720e9ae4d","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bce85726-76d3-48cd-8eb2-9472487acb39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bce85726-76d3-48cd-8eb2-9472487acb39"}
```
