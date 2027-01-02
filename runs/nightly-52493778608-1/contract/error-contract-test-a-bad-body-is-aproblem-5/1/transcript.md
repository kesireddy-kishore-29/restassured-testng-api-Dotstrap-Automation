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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-6575c382-d03a-4d27-846a-0cfb3fe688cb` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-11674364-8f9e-4f48-b5d8-e5aa3b90227c` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-4e643668-3434-4687-bf6d-35c71a212945` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-ea66f069-1fd9-4e21-a1c1-1a19a1cb3936` |
| 5 | `POST /v1/accounts` | 422 | 25 | `qa-bee4cdf3-734b-458e-9b71-c8d0195e0f9c` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-ac7193e4-dd14-4bad-b746-a8e9e46689f1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-31a1b0ab-7e63-4db5-815d-9e75e47832cf` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-d15ee90f-0672-4206-b756-8a8da14a20a0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-78a10b3a-e8fc-4ccd-92d5-50e6c5d1141a` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-f184a8f1-aaff-4c0a-928f-79b319e50f32` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6575c382-d03a-4d27-846a-0cfb3fe688cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6575c382-d03a-4d27-846a-0cfb3fe688cb
Content-Type: application/json

--- request body ---
{"handle":"qa-04077cdebcfd","displayName":"QA 04077cdebcfd","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6575c382-d03a-4d27-846a-0cfb3fe688cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Location: /v1/accounts/qa-04077cdebcfd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_047a6df3-d7db-4901-81b7-b24f5dd79bd8","handle":"qa-04077cdebcfd","displayName":"QA 04077cdebcfd","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.213258480Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-11674364-8f9e-4f48-b5d8-e5aa3b90227c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11674364-8f9e-4f48-b5d8-e5aa3b90227c
Content-Type: application/json

--- request body ---
{"handle":"qa-c16984c72d62","displayName":"QA c16984c72d62","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-11674364-8f9e-4f48-b5d8-e5aa3b90227c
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
Location: /v1/accounts/qa-c16984c72d62
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9bb1ab0-7f0b-4d3b-9e4b-cb912d5b8c18","handle":"qa-c16984c72d62","displayName":"QA c16984c72d62","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.278881285Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4e643668-3434-4687-bf6d-35c71a212945

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e643668-3434-4687-bf6d-35c71a212945
Content-Type: application/json

--- request body ---
{"handle":"qa-04077cdebcfd","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e643668-3434-4687-bf6d-35c71a212945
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_047a6df3-d7db-4901-81b7-b24f5dd79bd8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ea66f069-1fd9-4e21-a1c1-1a19a1cb3936

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea66f069-1fd9-4e21-a1c1-1a19a1cb3936
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c16984c72d62","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea66f069-1fd9-4e21-a1c1-1a19a1cb3936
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
Location: /v1/conversations/cnv_3a39b936-8ff0-47fc-9a87-0355b0866de8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3a39b936-8ff0-47fc-9a87-0355b0866de8","subject":"Error contract","status":"open","region":"eu","participants":["qa-04077cdebcfd","qa-c16984c72d62"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.403749106Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-bee4cdf3-734b-458e-9b71-c8d0195e0f9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bee4cdf3-734b-458e-9b71-c8d0195e0f9c
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bee4cdf3-734b-458e-9b71-c8d0195e0f9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-bee4cdf3-734b-458e-9b71-c8d0195e0f9c","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ac7193e4-dd14-4bad-b746-a8e9e46689f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac7193e4-dd14-4bad-b746-a8e9e46689f1
Content-Type: application/json

--- request body ---
{"handle":"qa-c16984c72d62","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac7193e4-dd14-4bad-b746-a8e9e46689f1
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9bb1ab0-7f0b-4d3b-9e4b-cb912d5b8c18"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-31a1b0ab-7e63-4db5-815d-9e75e47832cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31a1b0ab-7e63-4db5-815d-9e75e47832cf
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-31a1b0ab-7e63-4db5-815d-9e75e47832cf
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
correlation: qa-d15ee90f-0672-4206-b756-8a8da14a20a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d15ee90f-0672-4206-b756-8a8da14a20a0
Content-Type: application/json

--- request body ---
{"handle":"qa-c16984c72d62","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d15ee90f-0672-4206-b756-8a8da14a20a0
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d15ee90f-0672-4206-b756-8a8da14a20a0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78a10b3a-e8fc-4ccd-92d5-50e6c5d1141a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78a10b3a-e8fc-4ccd-92d5-50e6c5d1141a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78a10b3a-e8fc-4ccd-92d5-50e6c5d1141a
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
correlation: qa-f184a8f1-aaff-4c0a-928f-79b319e50f32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f184a8f1-aaff-4c0a-928f-79b319e50f32
Content-Type: application/json

--- request body ---
{"handle":"qa-04077cdebcfd","password":"****"}

--- response: 401 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f184a8f1-aaff-4c0a-928f-79b319e50f32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f184a8f1-aaff-4c0a-928f-79b319e50f32"}
```
