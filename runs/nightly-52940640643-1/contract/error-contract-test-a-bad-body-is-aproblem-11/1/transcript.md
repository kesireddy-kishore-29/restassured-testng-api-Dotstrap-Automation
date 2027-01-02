# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-500bb8d4-8514-45c7-9001-21407b71797f` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-b9954cd0-434c-489e-93c8-cde9f6ef3772` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-4f085c23-d2dd-4c3f-83a8-0cbdb56779ad` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-8af8e941-f393-4d13-b8ca-7ab14c54e808` |
| 5 | `POST /v1/conversations` | 422 | 24 | `qa-6a063de4-94b4-47cf-b5d2-e460c46e6fa9` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-4bb6c9fd-5fcd-48c0-b4ea-402b25797a9b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-c827793f-cbaf-4335-8f63-f0645b112fbd` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-bc4edc02-fa48-4237-a432-f9724b09f11f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-134966b6-de17-4edb-a319-ef7d97ec9b11` |
| 10 | `POST /v1/auth/token` | 401 | 32 | `qa-94a8367f-8e90-4ac0-b215-956fe73e76f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-500bb8d4-8514-45c7-9001-21407b71797f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-500bb8d4-8514-45c7-9001-21407b71797f
Content-Type: application/json

--- request body ---
{"handle":"qa-4fa2e363f1b0","displayName":"QA 4fa2e363f1b0","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-500bb8d4-8514-45c7-9001-21407b71797f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Location: /v1/accounts/qa-4fa2e363f1b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_12790c07-bfaf-45ab-8084-d3d063479e7f","handle":"qa-4fa2e363f1b0","displayName":"QA 4fa2e363f1b0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.586367634Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b9954cd0-434c-489e-93c8-cde9f6ef3772

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9954cd0-434c-489e-93c8-cde9f6ef3772
Content-Type: application/json

--- request body ---
{"handle":"qa-0d6e120684d8","displayName":"QA 0d6e120684d8","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9954cd0-434c-489e-93c8-cde9f6ef3772
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Location: /v1/accounts/qa-0d6e120684d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6314a624-2d46-4345-9489-7ac06a494e25","handle":"qa-0d6e120684d8","displayName":"QA 0d6e120684d8","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.645428341Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4f085c23-d2dd-4c3f-83a8-0cbdb56779ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f085c23-d2dd-4c3f-83a8-0cbdb56779ad
Content-Type: application/json

--- request body ---
{"handle":"qa-4fa2e363f1b0","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f085c23-d2dd-4c3f-83a8-0cbdb56779ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_12790c07-bfaf-45ab-8084-d3d063479e7f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8af8e941-f393-4d13-b8ca-7ab14c54e808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8af8e941-f393-4d13-b8ca-7ab14c54e808
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0d6e120684d8","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-8af8e941-f393-4d13-b8ca-7ab14c54e808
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
Location: /v1/conversations/cnv_f612f166-21d1-4489-8385-fdd8ede341cf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f612f166-21d1-4489-8385-fdd8ede341cf","subject":"Error contract","status":"open","region":"eu","participants":["qa-4fa2e363f1b0","qa-0d6e120684d8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.746969219Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-6a063de4-94b4-47cf-b5d2-e460c46e6fa9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a063de4-94b4-47cf-b5d2-e460c46e6fa9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0d6e120684d8","subject":" ","message":"Hi"}

--- response: 422 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a063de4-94b4-47cf-b5d2-e460c46e6fa9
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-6a063de4-94b4-47cf-b5d2-e460c46e6fa9","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4bb6c9fd-5fcd-48c0-b4ea-402b25797a9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bb6c9fd-5fcd-48c0-b4ea-402b25797a9b
Content-Type: application/json

--- request body ---
{"handle":"qa-0d6e120684d8","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bb6c9fd-5fcd-48c0-b4ea-402b25797a9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6314a624-2d46-4345-9489-7ac06a494e25"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c827793f-cbaf-4335-8f63-f0645b112fbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c827793f-cbaf-4335-8f63-f0645b112fbd
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c827793f-cbaf-4335-8f63-f0645b112fbd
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
correlation: qa-bc4edc02-fa48-4237-a432-f9724b09f11f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc4edc02-fa48-4237-a432-f9724b09f11f
Content-Type: application/json

--- request body ---
{"handle":"qa-0d6e120684d8","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc4edc02-fa48-4237-a432-f9724b09f11f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc4edc02-fa48-4237-a432-f9724b09f11f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-134966b6-de17-4edb-a319-ef7d97ec9b11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-134966b6-de17-4edb-a319-ef7d97ec9b11
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-134966b6-de17-4edb-a319-ef7d97ec9b11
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
correlation: qa-94a8367f-8e90-4ac0-b215-956fe73e76f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94a8367f-8e90-4ac0-b215-956fe73e76f9
Content-Type: application/json

--- request body ---
{"handle":"qa-4fa2e363f1b0","password":"****"}

--- response: 401 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94a8367f-8e90-4ac0-b215-956fe73e76f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94a8367f-8e90-4ac0-b215-956fe73e76f9"}
```
