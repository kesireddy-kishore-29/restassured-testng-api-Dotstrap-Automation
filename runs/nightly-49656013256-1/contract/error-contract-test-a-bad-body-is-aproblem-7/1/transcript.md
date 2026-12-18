# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-cf42aefc-a442-449c-97c1-4df78f49b872` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-17ba0cdb-ebb9-4969-b7d7-484d55c8aac6` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-fa188012-9a5c-49d4-ae18-e5659fcd9b65` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-6812f757-989c-4a1d-a0f8-d6239ac2d1fd` |
| 5 | `PATCH /v1/accounts/me` | 415 | 32 | `qa-26b40d90-2a82-469e-ba29-a22fc43ec6d0` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-743266fa-cbef-4040-b75e-19772b58dbef` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-5ad93b70-49fd-4434-9c51-f3fe71a0e10d` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-ff1e1241-5ca0-48f1-81ac-1c22808a6e2d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3e0fded7-07ac-4ea3-b31b-690333df5794` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-2356a199-0c98-4191-868a-411de6625a41` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cf42aefc-a442-449c-97c1-4df78f49b872

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf42aefc-a442-449c-97c1-4df78f49b872
Content-Type: application/json

--- request body ---
{"handle":"qa-677831bb61e7","displayName":"QA 677831bb61e7","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf42aefc-a442-449c-97c1-4df78f49b872
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Location: /v1/accounts/qa-677831bb61e7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab7525c3-b803-4b8b-8f43-eecfcf285b2d","handle":"qa-677831bb61e7","displayName":"QA 677831bb61e7","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.424691581Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-17ba0cdb-ebb9-4969-b7d7-484d55c8aac6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17ba0cdb-ebb9-4969-b7d7-484d55c8aac6
Content-Type: application/json

--- request body ---
{"handle":"qa-2f184c9450f5","displayName":"QA 2f184c9450f5","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-17ba0cdb-ebb9-4969-b7d7-484d55c8aac6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Location: /v1/accounts/qa-2f184c9450f5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b73928df-4223-4283-a95a-690688bf8a55","handle":"qa-2f184c9450f5","displayName":"QA 2f184c9450f5","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.490975692Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa188012-9a5c-49d4-ae18-e5659fcd9b65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa188012-9a5c-49d4-ae18-e5659fcd9b65
Content-Type: application/json

--- request body ---
{"handle":"qa-677831bb61e7","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa188012-9a5c-49d4-ae18-e5659fcd9b65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab7525c3-b803-4b8b-8f43-eecfcf285b2d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6812f757-989c-4a1d-a0f8-d6239ac2d1fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6812f757-989c-4a1d-a0f8-d6239ac2d1fd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2f184c9450f5","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6812f757-989c-4a1d-a0f8-d6239ac2d1fd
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
Location: /v1/conversations/cnv_47464ad7-a9f2-4982-8749-2217b3da5460
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_47464ad7-a9f2-4982-8749-2217b3da5460","subject":"Error contract","status":"open","region":"eu","participants":["qa-677831bb61e7","qa-2f184c9450f5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.592925853Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-26b40d90-2a82-469e-ba29-a22fc43ec6d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b40d90-2a82-469e-ba29-a22fc43ec6d0
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 32 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26b40d90-2a82-469e-ba29-a22fc43ec6d0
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-26b40d90-2a82-469e-ba29-a22fc43ec6d0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-743266fa-cbef-4040-b75e-19772b58dbef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-743266fa-cbef-4040-b75e-19772b58dbef
Content-Type: application/json

--- request body ---
{"handle":"qa-2f184c9450f5","password":"****"}

--- response: 200 in 46 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-743266fa-cbef-4040-b75e-19772b58dbef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b73928df-4223-4283-a95a-690688bf8a55"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ad93b70-49fd-4434-9c51-f3fe71a0e10d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad93b70-49fd-4434-9c51-f3fe71a0e10d
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ad93b70-49fd-4434-9c51-f3fe71a0e10d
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
correlation: qa-ff1e1241-5ca0-48f1-81ac-1c22808a6e2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff1e1241-5ca0-48f1-81ac-1c22808a6e2d
Content-Type: application/json

--- request body ---
{"handle":"qa-2f184c9450f5","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff1e1241-5ca0-48f1-81ac-1c22808a6e2d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff1e1241-5ca0-48f1-81ac-1c22808a6e2d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3e0fded7-07ac-4ea3-b31b-690333df5794

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e0fded7-07ac-4ea3-b31b-690333df5794
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3e0fded7-07ac-4ea3-b31b-690333df5794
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
correlation: qa-2356a199-0c98-4191-868a-411de6625a41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2356a199-0c98-4191-868a-411de6625a41
Content-Type: application/json

--- request body ---
{"handle":"qa-677831bb61e7","password":"****"}

--- response: 401 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2356a199-0c98-4191-868a-411de6625a41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2356a199-0c98-4191-868a-411de6625a41"}
```
