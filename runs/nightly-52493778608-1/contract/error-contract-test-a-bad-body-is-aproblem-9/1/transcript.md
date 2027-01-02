# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-2a595807-9143-4ecf-b9db-ad669d6c8491` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-87c7c133-f98d-4002-843b-1734fbd33763` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-46eb720d-8ed2-4416-b047-65f9a4c531e5` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-459abcd0-d3c8-4d3b-bf2a-0020f644aa2b` |
| 5 | `POST /v1/conversations` | 400 | 19 | `qa-7251536f-03a8-4b49-a261-14631cadcf93` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-44b12fe2-1a81-4ecb-bcf0-e32773403d86` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a884d1ba-c27d-4191-ade5-c5bff436e961` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-17b03256-2018-4400-9147-6b38e325b803` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-e6d9404e-601b-4858-95e9-008f5d143642` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-f4f163a9-ef8e-42e7-8873-171cb5f772db` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2a595807-9143-4ecf-b9db-ad669d6c8491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a595807-9143-4ecf-b9db-ad669d6c8491
Content-Type: application/json

--- request body ---
{"handle":"qa-d614b5a99cbf","displayName":"QA d614b5a99cbf","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a595807-9143-4ecf-b9db-ad669d6c8491
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Location: /v1/accounts/qa-d614b5a99cbf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1dd9fe9f-7529-4b51-ba13-b0c641b16c38","handle":"qa-d614b5a99cbf","displayName":"QA d614b5a99cbf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.813717348Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-87c7c133-f98d-4002-843b-1734fbd33763

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87c7c133-f98d-4002-843b-1734fbd33763
Content-Type: application/json

--- request body ---
{"handle":"qa-cb3c0178bc36","displayName":"QA cb3c0178bc36","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-87c7c133-f98d-4002-843b-1734fbd33763
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Location: /v1/accounts/qa-cb3c0178bc36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bda75887-98ed-4d4f-85ca-dd145243fcd2","handle":"qa-cb3c0178bc36","displayName":"QA cb3c0178bc36","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.847368896Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-46eb720d-8ed2-4416-b047-65f9a4c531e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46eb720d-8ed2-4416-b047-65f9a4c531e5
Content-Type: application/json

--- request body ---
{"handle":"qa-d614b5a99cbf","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-46eb720d-8ed2-4416-b047-65f9a4c531e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1dd9fe9f-7529-4b51-ba13-b0c641b16c38"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-459abcd0-d3c8-4d3b-bf2a-0020f644aa2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-459abcd0-d3c8-4d3b-bf2a-0020f644aa2b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cb3c0178bc36","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-459abcd0-d3c8-4d3b-bf2a-0020f644aa2b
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
Location: /v1/conversations/cnv_e0d7f5e0-d357-4b71-a7ab-cac08a08bd19
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e0d7f5e0-d357-4b71-a7ab-cac08a08bd19","subject":"Error contract","status":"open","region":"eu","participants":["qa-d614b5a99cbf","qa-cb3c0178bc36"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.928382758Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7251536f-03a8-4b49-a261-14631cadcf93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7251536f-03a8-4b49-a261-14631cadcf93
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7251536f-03a8-4b49-a261-14631cadcf93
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-7251536f-03a8-4b49-a261-14631cadcf93"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-44b12fe2-1a81-4ecb-bcf0-e32773403d86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44b12fe2-1a81-4ecb-bcf0-e32773403d86
Content-Type: application/json

--- request body ---
{"handle":"qa-cb3c0178bc36","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-44b12fe2-1a81-4ecb-bcf0-e32773403d86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bda75887-98ed-4d4f-85ca-dd145243fcd2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a884d1ba-c27d-4191-ade5-c5bff436e961

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a884d1ba-c27d-4191-ade5-c5bff436e961
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a884d1ba-c27d-4191-ade5-c5bff436e961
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
correlation: qa-17b03256-2018-4400-9147-6b38e325b803

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17b03256-2018-4400-9147-6b38e325b803
Content-Type: application/json

--- request body ---
{"handle":"qa-cb3c0178bc36","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17b03256-2018-4400-9147-6b38e325b803
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17b03256-2018-4400-9147-6b38e325b803"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e6d9404e-601b-4858-95e9-008f5d143642

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6d9404e-601b-4858-95e9-008f5d143642
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e6d9404e-601b-4858-95e9-008f5d143642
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
correlation: qa-f4f163a9-ef8e-42e7-8873-171cb5f772db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4f163a9-ef8e-42e7-8873-171cb5f772db
Content-Type: application/json

--- request body ---
{"handle":"qa-d614b5a99cbf","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4f163a9-ef8e-42e7-8873-171cb5f772db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4f163a9-ef8e-42e7-8873-171cb5f772db"}
```
