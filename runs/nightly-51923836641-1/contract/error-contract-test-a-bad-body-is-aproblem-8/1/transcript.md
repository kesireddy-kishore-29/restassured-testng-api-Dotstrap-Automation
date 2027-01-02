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
| 1 | `POST /v1/accounts` | 201 | 68 | `qa-60f479b6-73b6-4f4f-8311-ce668c7e3bcd` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-8bf51781-83b9-4d7b-876a-caded1526ab5` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-22d1080c-40dc-4e36-b6c5-574b5c6537c6` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-d42b2d08-8959-40bf-9abc-c7e32cac8989` |
| 5 | `PATCH /v1/accounts/me` | 422 | 30 | `qa-666842cd-b316-4359-841a-33b4e013592a` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-c1336bcb-a9d0-4dd5-bc54-5a953798096b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-15b8547d-89e2-4088-8a39-e7ad55e9af62` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-0c8000e1-d12f-494e-9f33-ea99f64c3b4c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-90373e64-ded0-4c34-871d-7ca4b4e6d965` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-b48221eb-e630-4a5a-8759-f8e11cbcb227` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-60f479b6-73b6-4f4f-8311-ce668c7e3bcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60f479b6-73b6-4f4f-8311-ce668c7e3bcd
Content-Type: application/json

--- request body ---
{"handle":"qa-3733b4fedecd","displayName":"QA 3733b4fedecd","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-60f479b6-73b6-4f4f-8311-ce668c7e3bcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Location: /v1/accounts/qa-3733b4fedecd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b9a113a9-8c73-4d17-aae3-2713b8f4cf62","handle":"qa-3733b4fedecd","displayName":"QA 3733b4fedecd","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.383736582Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8bf51781-83b9-4d7b-876a-caded1526ab5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bf51781-83b9-4d7b-876a-caded1526ab5
Content-Type: application/json

--- request body ---
{"handle":"qa-ed144e30b498","displayName":"QA ed144e30b498","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bf51781-83b9-4d7b-876a-caded1526ab5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Location: /v1/accounts/qa-ed144e30b498
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba87bef0-28f4-4fdd-ae9e-69262fe0e69e","handle":"qa-ed144e30b498","displayName":"QA ed144e30b498","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.428300696Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-22d1080c-40dc-4e36-b6c5-574b5c6537c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22d1080c-40dc-4e36-b6c5-574b5c6537c6
Content-Type: application/json

--- request body ---
{"handle":"qa-3733b4fedecd","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-22d1080c-40dc-4e36-b6c5-574b5c6537c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b9a113a9-8c73-4d17-aae3-2713b8f4cf62"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d42b2d08-8959-40bf-9abc-c7e32cac8989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d42b2d08-8959-40bf-9abc-c7e32cac8989
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ed144e30b498","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d42b2d08-8959-40bf-9abc-c7e32cac8989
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
Location: /v1/conversations/cnv_093cc38a-751a-4358-badb-7653dd27c336
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_093cc38a-751a-4358-badb-7653dd27c336","subject":"Error contract","status":"open","region":"eu","participants":["qa-3733b4fedecd","qa-ed144e30b498"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.511380937Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-666842cd-b316-4359-841a-33b4e013592a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-666842cd-b316-4359-841a-33b4e013592a
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-666842cd-b316-4359-841a-33b4e013592a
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-666842cd-b316-4359-841a-33b4e013592a","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c1336bcb-a9d0-4dd5-bc54-5a953798096b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1336bcb-a9d0-4dd5-bc54-5a953798096b
Content-Type: application/json

--- request body ---
{"handle":"qa-ed144e30b498","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1336bcb-a9d0-4dd5-bc54-5a953798096b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba87bef0-28f4-4fdd-ae9e-69262fe0e69e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-15b8547d-89e2-4088-8a39-e7ad55e9af62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15b8547d-89e2-4088-8a39-e7ad55e9af62
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-15b8547d-89e2-4088-8a39-e7ad55e9af62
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
correlation: qa-0c8000e1-d12f-494e-9f33-ea99f64c3b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c8000e1-d12f-494e-9f33-ea99f64c3b4c
Content-Type: application/json

--- request body ---
{"handle":"qa-ed144e30b498","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c8000e1-d12f-494e-9f33-ea99f64c3b4c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c8000e1-d12f-494e-9f33-ea99f64c3b4c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90373e64-ded0-4c34-871d-7ca4b4e6d965

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90373e64-ded0-4c34-871d-7ca4b4e6d965
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90373e64-ded0-4c34-871d-7ca4b4e6d965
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
correlation: qa-b48221eb-e630-4a5a-8759-f8e11cbcb227

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b48221eb-e630-4a5a-8759-f8e11cbcb227
Content-Type: application/json

--- request body ---
{"handle":"qa-3733b4fedecd","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b48221eb-e630-4a5a-8759-f8e11cbcb227
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b48221eb-e630-4a5a-8759-f8e11cbcb227"}
```
