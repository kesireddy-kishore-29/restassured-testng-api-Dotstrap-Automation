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
| 1 | `POST /v1/accounts` | 201 | 400 | `qa-caffe7a4-fe6d-466b-b534-0514bb4cdb6d` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-4f9ff5c8-5ab2-49d1-a118-a4d5016af3f5` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-82416480-8972-498d-acfb-ae78a07487a3` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-e318ec2d-e6f5-4e17-897c-d3d2619ccafb` |
| 5 | `POST /v1/accounts` | 400 | 22 | `qa-0a280ad1-707c-470f-9afd-a6a31874b2fd` |
| 6 | `POST /v1/auth/token` | 200 | 62 | `qa-9812f6b9-18f8-421a-9167-b7a8e5615387` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-d7e0ee03-2a8f-433f-8461-ba2190244c96` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-3eb14c16-5081-4094-ac8a-05f21e968046` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-9160dd7d-b6f3-4a6a-af12-2b09c1148f07` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-7a8eb6c4-3ea3-4874-a469-729fa8cd521a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-caffe7a4-fe6d-466b-b534-0514bb4cdb6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caffe7a4-fe6d-466b-b534-0514bb4cdb6d
Content-Type: application/json

--- request body ---
{"handle":"qa-348ed6adcbd9","displayName":"QA 348ed6adcbd9","password":"****","region":"eu"}

--- response: 201 in 400 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-caffe7a4-fe6d-466b-b534-0514bb4cdb6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-348ed6adcbd9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_229e920c-2c03-4d6b-9594-3207bcbf444b","handle":"qa-348ed6adcbd9","displayName":"QA 348ed6adcbd9","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.384675818Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4f9ff5c8-5ab2-49d1-a118-a4d5016af3f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f9ff5c8-5ab2-49d1-a118-a4d5016af3f5
Content-Type: application/json

--- request body ---
{"handle":"qa-2a2c79470bbd","displayName":"QA 2a2c79470bbd","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f9ff5c8-5ab2-49d1-a118-a4d5016af3f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-2a2c79470bbd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bb9a07b8-c4d1-46ce-b9f4-307021b27d1f","handle":"qa-2a2c79470bbd","displayName":"QA 2a2c79470bbd","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.795076476Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-82416480-8972-498d-acfb-ae78a07487a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82416480-8972-498d-acfb-ae78a07487a3
Content-Type: application/json

--- request body ---
{"handle":"qa-348ed6adcbd9","password":"****"}

--- response: 200 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-82416480-8972-498d-acfb-ae78a07487a3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_229e920c-2c03-4d6b-9594-3207bcbf444b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e318ec2d-e6f5-4e17-897c-d3d2619ccafb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e318ec2d-e6f5-4e17-897c-d3d2619ccafb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a2c79470bbd","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e318ec2d-e6f5-4e17-897c-d3d2619ccafb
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
Location: /v1/conversations/cnv_d349f76d-2440-4ed3-9e40-5b708f3725c6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d349f76d-2440-4ed3-9e40-5b708f3725c6","subject":"Error contract","status":"open","region":"eu","participants":["qa-348ed6adcbd9","qa-2a2c79470bbd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.015158270Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-0a280ad1-707c-470f-9afd-a6a31874b2fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a280ad1-707c-470f-9afd-a6a31874b2fd
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a280ad1-707c-470f-9afd-a6a31874b2fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-0a280ad1-707c-470f-9afd-a6a31874b2fd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9812f6b9-18f8-421a-9167-b7a8e5615387

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9812f6b9-18f8-421a-9167-b7a8e5615387
Content-Type: application/json

--- request body ---
{"handle":"qa-2a2c79470bbd","password":"****"}

--- response: 200 in 62 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9812f6b9-18f8-421a-9167-b7a8e5615387
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb9a07b8-c4d1-46ce-b9f4-307021b27d1f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d7e0ee03-2a8f-433f-8461-ba2190244c96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7e0ee03-2a8f-433f-8461-ba2190244c96
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d7e0ee03-2a8f-433f-8461-ba2190244c96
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
correlation: qa-3eb14c16-5081-4094-ac8a-05f21e968046

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eb14c16-5081-4094-ac8a-05f21e968046
Content-Type: application/json

--- request body ---
{"handle":"qa-2a2c79470bbd","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3eb14c16-5081-4094-ac8a-05f21e968046
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3eb14c16-5081-4094-ac8a-05f21e968046"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9160dd7d-b6f3-4a6a-af12-2b09c1148f07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9160dd7d-b6f3-4a6a-af12-2b09c1148f07
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9160dd7d-b6f3-4a6a-af12-2b09c1148f07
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
correlation: qa-7a8eb6c4-3ea3-4874-a469-729fa8cd521a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a8eb6c4-3ea3-4874-a469-729fa8cd521a
Content-Type: application/json

--- request body ---
{"handle":"qa-348ed6adcbd9","password":"****"}

--- response: 401 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a8eb6c4-3ea3-4874-a469-729fa8cd521a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a8eb6c4-3ea3-4874-a469-729fa8cd521a"}
```
