# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-7d1d9ccf-3063-4525-9523-12153081f3f9` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-daf80877-204f-4c3d-b610-f0d258afec10` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-2a74b292-bd0d-4fcd-96e6-21f1a99f4bee` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-bcb5cc78-a19f-420d-bbde-51bb6ff53d2d` |
| 5 | `POST /v1/auth/token` | 422 | 64 | `qa-c3f256c4-5750-4963-aa2c-0496d60816d2` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-ea95665c-3d3d-48be-9217-fd7c9c743c44` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-aa6cb093-25a2-4776-bb61-4b770c748815` |
| 8 | `POST /v1/auth/token` | 401 | 41 | `qa-e87f18e9-08aa-4f81-85a8-097403ea4e77` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-2867c457-3984-4a60-999f-ec9b40ba0df3` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-9e2b9354-4b60-49c4-8b38-926c83ae2fe2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7d1d9ccf-3063-4525-9523-12153081f3f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d1d9ccf-3063-4525-9523-12153081f3f9
Content-Type: application/json

--- request body ---
{"handle":"qa-fb0c3a0ffae4","displayName":"QA fb0c3a0ffae4","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d1d9ccf-3063-4525-9523-12153081f3f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-fb0c3a0ffae4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c5f3fbb1-376a-4c7b-86b8-868b5f28b264","handle":"qa-fb0c3a0ffae4","displayName":"QA fb0c3a0ffae4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.592984927Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-daf80877-204f-4c3d-b610-f0d258afec10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daf80877-204f-4c3d-b610-f0d258afec10
Content-Type: application/json

--- request body ---
{"handle":"qa-21c9b7c32f64","displayName":"QA 21c9b7c32f64","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-daf80877-204f-4c3d-b610-f0d258afec10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Location: /v1/accounts/qa-21c9b7c32f64
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68672ccd-bc92-4501-8b55-a8810d9fe0f1","handle":"qa-21c9b7c32f64","displayName":"QA 21c9b7c32f64","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.636990863Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2a74b292-bd0d-4fcd-96e6-21f1a99f4bee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a74b292-bd0d-4fcd-96e6-21f1a99f4bee
Content-Type: application/json

--- request body ---
{"handle":"qa-fb0c3a0ffae4","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a74b292-bd0d-4fcd-96e6-21f1a99f4bee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c5f3fbb1-376a-4c7b-86b8-868b5f28b264"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bcb5cc78-a19f-420d-bbde-51bb6ff53d2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcb5cc78-a19f-420d-bbde-51bb6ff53d2d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-21c9b7c32f64","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcb5cc78-a19f-420d-bbde-51bb6ff53d2d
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
Location: /v1/conversations/cnv_3a1fc615-a70d-4266-8bfb-074f4e40833d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3a1fc615-a70d-4266-8bfb-074f4e40833d","subject":"Error contract","status":"open","region":"eu","participants":["qa-fb0c3a0ffae4","qa-21c9b7c32f64"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.701756942Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c3f256c4-5750-4963-aa2c-0496d60816d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3f256c4-5750-4963-aa2c-0496d60816d2
Content-Type: application/json

--- request body ---
{"handle":"qa-fb0c3a0ffae4","password":"****","ttlSeconds":0}

--- response: 422 in 64 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3f256c4-5750-4963-aa2c-0496d60816d2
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
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-c3f256c4-5750-4963-aa2c-0496d60816d2","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ea95665c-3d3d-48be-9217-fd7c9c743c44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea95665c-3d3d-48be-9217-fd7c9c743c44
Content-Type: application/json

--- request body ---
{"handle":"qa-21c9b7c32f64","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea95665c-3d3d-48be-9217-fd7c9c743c44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68672ccd-bc92-4501-8b55-a8810d9fe0f1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa6cb093-25a2-4776-bb61-4b770c748815

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa6cb093-25a2-4776-bb61-4b770c748815
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa6cb093-25a2-4776-bb61-4b770c748815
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
correlation: qa-e87f18e9-08aa-4f81-85a8-097403ea4e77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e87f18e9-08aa-4f81-85a8-097403ea4e77
Content-Type: application/json

--- request body ---
{"handle":"qa-21c9b7c32f64","password":"****"}

--- response: 401 in 41 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e87f18e9-08aa-4f81-85a8-097403ea4e77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e87f18e9-08aa-4f81-85a8-097403ea4e77"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2867c457-3984-4a60-999f-ec9b40ba0df3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2867c457-3984-4a60-999f-ec9b40ba0df3
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2867c457-3984-4a60-999f-ec9b40ba0df3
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
correlation: qa-9e2b9354-4b60-49c4-8b38-926c83ae2fe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e2b9354-4b60-49c4-8b38-926c83ae2fe2
Content-Type: application/json

--- request body ---
{"handle":"qa-fb0c3a0ffae4","password":"****"}

--- response: 401 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e2b9354-4b60-49c4-8b38-926c83ae2fe2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e2b9354-4b60-49c4-8b38-926c83ae2fe2"}
```
