# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-edcd0516-bc79-46e6-ac4c-a4dda6635a03` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-359f0377-a74e-46c3-9fce-6fcddc5ba714` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-0be36868-93a0-4ea6-b35a-b46078227f4d` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-5ede824f-c2a0-44a0-bc8c-8b707d0abf8e` |
| 5 | `POST /v1/credits/purchases` | 415 | 6 | `qa-8212a09c-9a27-4b1d-8893-52f20e941346` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-8ff4b8d0-4b2b-4068-b20e-e838a59bdf73` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-d71dbcf9-8ce6-4b29-b549-979e028be374` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-bade6d34-dd00-4a87-bc62-5a87b0849d5c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-dfd1b943-9a13-4617-8bb2-252588b9b431` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-ef44cb31-7550-4f41-932b-f155a08c56f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-edcd0516-bc79-46e6-ac4c-a4dda6635a03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edcd0516-bc79-46e6-ac4c-a4dda6635a03
Content-Type: application/json

--- request body ---
{"handle":"qa-6452af311c88","displayName":"QA 6452af311c88","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-edcd0516-bc79-46e6-ac4c-a4dda6635a03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Location: /v1/accounts/qa-6452af311c88
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eac50132-4462-4f9b-89fc-dbee3e97dfc5","handle":"qa-6452af311c88","displayName":"QA 6452af311c88","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.644250189Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-359f0377-a74e-46c3-9fce-6fcddc5ba714

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-359f0377-a74e-46c3-9fce-6fcddc5ba714
Content-Type: application/json

--- request body ---
{"handle":"qa-ef66c12a42e4","displayName":"QA ef66c12a42e4","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-359f0377-a74e-46c3-9fce-6fcddc5ba714
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Location: /v1/accounts/qa-ef66c12a42e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_288ebb05-dac3-4830-8a61-a6a7f3a09364","handle":"qa-ef66c12a42e4","displayName":"QA ef66c12a42e4","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.692083206Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0be36868-93a0-4ea6-b35a-b46078227f4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0be36868-93a0-4ea6-b35a-b46078227f4d
Content-Type: application/json

--- request body ---
{"handle":"qa-6452af311c88","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0be36868-93a0-4ea6-b35a-b46078227f4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eac50132-4462-4f9b-89fc-dbee3e97dfc5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5ede824f-c2a0-44a0-bc8c-8b707d0abf8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ede824f-c2a0-44a0-bc8c-8b707d0abf8e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ef66c12a42e4","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ede824f-c2a0-44a0-bc8c-8b707d0abf8e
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
Location: /v1/conversations/cnv_9d2a73c2-387c-4f87-8baf-8addec162f2d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9d2a73c2-387c-4f87-8baf-8addec162f2d","subject":"Error contract","status":"open","region":"eu","participants":["qa-6452af311c88","qa-ef66c12a42e4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.750765482Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8212a09c-9a27-4b1d-8893-52f20e941346

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b5307230423e4eceba4f5851ec751250
X-Correlation-Id: qa-8212a09c-9a27-4b1d-8893-52f20e941346
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8212a09c-9a27-4b1d-8893-52f20e941346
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-8212a09c-9a27-4b1d-8893-52f20e941346"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8ff4b8d0-4b2b-4068-b20e-e838a59bdf73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ff4b8d0-4b2b-4068-b20e-e838a59bdf73
Content-Type: application/json

--- request body ---
{"handle":"qa-ef66c12a42e4","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ff4b8d0-4b2b-4068-b20e-e838a59bdf73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_288ebb05-dac3-4830-8a61-a6a7f3a09364"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d71dbcf9-8ce6-4b29-b549-979e028be374

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d71dbcf9-8ce6-4b29-b549-979e028be374
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d71dbcf9-8ce6-4b29-b549-979e028be374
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
correlation: qa-bade6d34-dd00-4a87-bc62-5a87b0849d5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bade6d34-dd00-4a87-bc62-5a87b0849d5c
Content-Type: application/json

--- request body ---
{"handle":"qa-ef66c12a42e4","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bade6d34-dd00-4a87-bc62-5a87b0849d5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bade6d34-dd00-4a87-bc62-5a87b0849d5c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dfd1b943-9a13-4617-8bb2-252588b9b431

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfd1b943-9a13-4617-8bb2-252588b9b431
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dfd1b943-9a13-4617-8bb2-252588b9b431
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
correlation: qa-ef44cb31-7550-4f41-932b-f155a08c56f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef44cb31-7550-4f41-932b-f155a08c56f9
Content-Type: application/json

--- request body ---
{"handle":"qa-6452af311c88","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef44cb31-7550-4f41-932b-f155a08c56f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef44cb31-7550-4f41-932b-f155a08c56f9"}
```
