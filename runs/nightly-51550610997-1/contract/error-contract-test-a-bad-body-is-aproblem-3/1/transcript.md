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
| 1 | `POST /v1/accounts` | 201 | 501 | `qa-8333a09a-c0be-46fc-84fc-20b350372170` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-08a73b45-37d2-41ea-9a98-27a7681d7107` |
| 3 | `POST /v1/auth/token` | 200 | 83 | `qa-8996642b-98f8-4536-ab4e-895463e8bb0b` |
| 4 | `POST /v1/conversations` | 201 | 84 | `qa-947e8645-6f84-42d0-a8f9-a94929ca8692` |
| 5 | `POST /v1/accounts` | 400 | 35 | `qa-f954a406-be7c-4786-826d-188e9c0ff43b` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-3e4243d0-117e-4c83-921d-33d7c35877b9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f64a3aef-db70-4b0c-adff-893894e10e75` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-085be5c2-d0e0-4d82-8d32-e7a25ddb6bba` |
| 9 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-d67aa3be-30dd-4e9f-98d4-db03699c6e70` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-a888d9e4-4b5e-4d6c-9711-4af4c95ff697` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8333a09a-c0be-46fc-84fc-20b350372170

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8333a09a-c0be-46fc-84fc-20b350372170
Content-Type: application/json

--- request body ---
{"handle":"qa-fcc5662ce5d5","displayName":"QA fcc5662ce5d5","password":"****","region":"eu"}

--- response: 201 in 501 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8333a09a-c0be-46fc-84fc-20b350372170
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-fcc5662ce5d5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6abd5233-9719-4074-bd0f-ef7c9a7296b4","handle":"qa-fcc5662ce5d5","displayName":"QA fcc5662ce5d5","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.454913864Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-08a73b45-37d2-41ea-9a98-27a7681d7107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08a73b45-37d2-41ea-9a98-27a7681d7107
Content-Type: application/json

--- request body ---
{"handle":"qa-8216d7853a0b","displayName":"QA 8216d7853a0b","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-08a73b45-37d2-41ea-9a98-27a7681d7107
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-8216d7853a0b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1ae7fb1-ef44-4e9d-af75-7334c2d92ad1","handle":"qa-8216d7853a0b","displayName":"QA 8216d7853a0b","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.858212836Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8996642b-98f8-4536-ab4e-895463e8bb0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8996642b-98f8-4536-ab4e-895463e8bb0b
Content-Type: application/json

--- request body ---
{"handle":"qa-fcc5662ce5d5","password":"****"}

--- response: 200 in 83 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8996642b-98f8-4536-ab4e-895463e8bb0b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6abd5233-9719-4074-bd0f-ef7c9a7296b4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-947e8645-6f84-42d0-a8f9-a94929ca8692

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-947e8645-6f84-42d0-a8f9-a94929ca8692
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8216d7853a0b","subject":"Error contract","message":"Hi"}

--- response: 201 in 84 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-947e8645-6f84-42d0-a8f9-a94929ca8692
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
Location: /v1/conversations/cnv_95c72b68-e695-4c5c-b03c-939067c3704d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_95c72b68-e695-4c5c-b03c-939067c3704d","subject":"Error contract","status":"open","region":"eu","participants":["qa-fcc5662ce5d5","qa-8216d7853a0b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.093745877Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-f954a406-be7c-4786-826d-188e9c0ff43b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f954a406-be7c-4786-826d-188e9c0ff43b
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 35 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f954a406-be7c-4786-826d-188e9c0ff43b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-f954a406-be7c-4786-826d-188e9c0ff43b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3e4243d0-117e-4c83-921d-33d7c35877b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e4243d0-117e-4c83-921d-33d7c35877b9
Content-Type: application/json

--- request body ---
{"handle":"qa-8216d7853a0b","password":"****"}

--- response: 200 in 65 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e4243d0-117e-4c83-921d-33d7c35877b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1ae7fb1-ef44-4e9d-af75-7334c2d92ad1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f64a3aef-db70-4b0c-adff-893894e10e75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f64a3aef-db70-4b0c-adff-893894e10e75
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f64a3aef-db70-4b0c-adff-893894e10e75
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
correlation: qa-085be5c2-d0e0-4d82-8d32-e7a25ddb6bba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-085be5c2-d0e0-4d82-8d32-e7a25ddb6bba
Content-Type: application/json

--- request body ---
{"handle":"qa-8216d7853a0b","password":"****"}

--- response: 401 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-085be5c2-d0e0-4d82-8d32-e7a25ddb6bba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-085be5c2-d0e0-4d82-8d32-e7a25ddb6bba"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d67aa3be-30dd-4e9f-98d4-db03699c6e70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d67aa3be-30dd-4e9f-98d4-db03699c6e70
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d67aa3be-30dd-4e9f-98d4-db03699c6e70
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
correlation: qa-a888d9e4-4b5e-4d6c-9711-4af4c95ff697

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a888d9e4-4b5e-4d6c-9711-4af4c95ff697
Content-Type: application/json

--- request body ---
{"handle":"qa-fcc5662ce5d5","password":"****"}

--- response: 401 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a888d9e4-4b5e-4d6c-9711-4af4c95ff697
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a888d9e4-4b5e-4d6c-9711-4af4c95ff697"}
```
