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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-091dcc17-d6f0-4bb7-bc2c-5d4dbf5f7c98` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-f430a7a1-d52d-4f0b-91e0-f8a8abf2ef3d` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-7544086d-a5c7-4acf-a2e7-68635a28477e` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-1748768d-e2f4-4f1b-8de1-fc1cea8fbc5a` |
| 5 | `POST /v1/conversations` | 400 | 30 | `qa-6c71d91a-c6fd-4512-b7aa-779fe6aa3d98` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-46264819-dfb2-4efd-8840-b4ed977705fa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-911d41a7-1a54-490b-935c-520a1623e6f8` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-0cc9b226-e855-493d-9291-594ebb7ff468` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-67c4724f-f80d-4b08-aa69-f266c5d0cdbf` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-1fd137f5-267f-4279-b7d3-113edd02aa70` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-091dcc17-d6f0-4bb7-bc2c-5d4dbf5f7c98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-091dcc17-d6f0-4bb7-bc2c-5d4dbf5f7c98
Content-Type: application/json

--- request body ---
{"handle":"qa-5b8868e231db","displayName":"QA 5b8868e231db","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-091dcc17-d6f0-4bb7-bc2c-5d4dbf5f7c98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Location: /v1/accounts/qa-5b8868e231db
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be622194-923a-4de7-aca9-b76650b56e9d","handle":"qa-5b8868e231db","displayName":"QA 5b8868e231db","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.499728349Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f430a7a1-d52d-4f0b-91e0-f8a8abf2ef3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f430a7a1-d52d-4f0b-91e0-f8a8abf2ef3d
Content-Type: application/json

--- request body ---
{"handle":"qa-386532e49ec2","displayName":"QA 386532e49ec2","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f430a7a1-d52d-4f0b-91e0-f8a8abf2ef3d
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
Location: /v1/accounts/qa-386532e49ec2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c96308c-ae3a-4c17-81d6-4c5a47ed0935","handle":"qa-386532e49ec2","displayName":"QA 386532e49ec2","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.558559121Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7544086d-a5c7-4acf-a2e7-68635a28477e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7544086d-a5c7-4acf-a2e7-68635a28477e
Content-Type: application/json

--- request body ---
{"handle":"qa-5b8868e231db","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-7544086d-a5c7-4acf-a2e7-68635a28477e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be622194-923a-4de7-aca9-b76650b56e9d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1748768d-e2f4-4f1b-8de1-fc1cea8fbc5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1748768d-e2f4-4f1b-8de1-fc1cea8fbc5a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-386532e49ec2","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1748768d-e2f4-4f1b-8de1-fc1cea8fbc5a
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
Location: /v1/conversations/cnv_5120a65e-2677-4c20-a6d5-a8f7743baae4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5120a65e-2677-4c20-a6d5-a8f7743baae4","subject":"Error contract","status":"open","region":"eu","participants":["qa-5b8868e231db","qa-386532e49ec2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.689705094Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-6c71d91a-c6fd-4512-b7aa-779fe6aa3d98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c71d91a-c6fd-4512-b7aa-779fe6aa3d98
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c71d91a-c6fd-4512-b7aa-779fe6aa3d98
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-6c71d91a-c6fd-4512-b7aa-779fe6aa3d98"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-46264819-dfb2-4efd-8840-b4ed977705fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46264819-dfb2-4efd-8840-b4ed977705fa
Content-Type: application/json

--- request body ---
{"handle":"qa-386532e49ec2","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-46264819-dfb2-4efd-8840-b4ed977705fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c96308c-ae3a-4c17-81d6-4c5a47ed0935"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-911d41a7-1a54-490b-935c-520a1623e6f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-911d41a7-1a54-490b-935c-520a1623e6f8
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-911d41a7-1a54-490b-935c-520a1623e6f8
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
correlation: qa-0cc9b226-e855-493d-9291-594ebb7ff468

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cc9b226-e855-493d-9291-594ebb7ff468
Content-Type: application/json

--- request body ---
{"handle":"qa-386532e49ec2","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0cc9b226-e855-493d-9291-594ebb7ff468
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0cc9b226-e855-493d-9291-594ebb7ff468"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67c4724f-f80d-4b08-aa69-f266c5d0cdbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67c4724f-f80d-4b08-aa69-f266c5d0cdbf
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-67c4724f-f80d-4b08-aa69-f266c5d0cdbf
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
correlation: qa-1fd137f5-267f-4279-b7d3-113edd02aa70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fd137f5-267f-4279-b7d3-113edd02aa70
Content-Type: application/json

--- request body ---
{"handle":"qa-5b8868e231db","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1fd137f5-267f-4279-b7d3-113edd02aa70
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1fd137f5-267f-4279-b7d3-113edd02aa70"}
```
