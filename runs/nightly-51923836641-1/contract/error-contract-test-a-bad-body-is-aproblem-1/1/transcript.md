# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 509 | `qa-57742e0f-7b54-40aa-a002-d8bbfff3626a` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-c541b7ca-7717-4ba3-8d6b-f4498772727d` |
| 3 | `POST /v1/auth/token` | 200 | 65 | `qa-ea5694c3-7216-4ad8-9f5c-b6ec59033070` |
| 4 | `POST /v1/conversations` | 201 | 70 | `qa-c148d118-a877-4e06-b3ca-b6a8a42d0f3c` |
| 5 | `POST /v1/auth/token` | 415 | 46 | `qa-a9143c8d-3812-4c76-a61c-ed2edba55b25` |
| 6 | `POST /v1/auth/token` | 200 | 62 | `qa-fb97bca6-90d3-4ee3-a5bb-6a2b744620a8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e9e0b146-d715-457c-9f75-b29a03968f0f` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-ecfa47ad-6567-4b28-a935-4db4d7584176` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ab164199-9097-43c1-a8f8-3e02c484ed30` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-80cd916d-9521-4409-a8a2-b23c639dd259` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-57742e0f-7b54-40aa-a002-d8bbfff3626a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57742e0f-7b54-40aa-a002-d8bbfff3626a
Content-Type: application/json

--- request body ---
{"handle":"qa-16c174d9217e","displayName":"QA 16c174d9217e","password":"****","region":"eu"}

--- response: 201 in 509 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-57742e0f-7b54-40aa-a002-d8bbfff3626a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-16c174d9217e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_faa120f1-4f89-4ed3-82d6-ec2a62f3f2dc","handle":"qa-16c174d9217e","displayName":"QA 16c174d9217e","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.712662630Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c541b7ca-7717-4ba3-8d6b-f4498772727d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c541b7ca-7717-4ba3-8d6b-f4498772727d
Content-Type: application/json

--- request body ---
{"handle":"qa-db370fcfffa9","displayName":"QA db370fcfffa9","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c541b7ca-7717-4ba3-8d6b-f4498772727d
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
Location: /v1/accounts/qa-db370fcfffa9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7c1c5cb-59b5-4998-a3c5-d4e72a280918","handle":"qa-db370fcfffa9","displayName":"QA db370fcfffa9","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.215485306Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ea5694c3-7216-4ad8-9f5c-b6ec59033070

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea5694c3-7216-4ad8-9f5c-b6ec59033070
Content-Type: application/json

--- request body ---
{"handle":"qa-16c174d9217e","password":"****"}

--- response: 200 in 65 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea5694c3-7216-4ad8-9f5c-b6ec59033070
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_faa120f1-4f89-4ed3-82d6-ec2a62f3f2dc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c148d118-a877-4e06-b3ca-b6a8a42d0f3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c148d118-a877-4e06-b3ca-b6a8a42d0f3c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-db370fcfffa9","subject":"Error contract","message":"Hi"}

--- response: 201 in 70 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c148d118-a877-4e06-b3ca-b6a8a42d0f3c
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
Location: /v1/conversations/cnv_46d92b52-0c99-4c56-bc28-19e056c92510
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_46d92b52-0c99-4c56-bc28-19e056c92510","subject":"Error contract","status":"open","region":"eu","participants":["qa-16c174d9217e","qa-db370fcfffa9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.474996108Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a9143c8d-3812-4c76-a61c-ed2edba55b25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9143c8d-3812-4c76-a61c-ed2edba55b25
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 46 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9143c8d-3812-4c76-a61c-ed2edba55b25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-a9143c8d-3812-4c76-a61c-ed2edba55b25"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fb97bca6-90d3-4ee3-a5bb-6a2b744620a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb97bca6-90d3-4ee3-a5bb-6a2b744620a8
Content-Type: application/json

--- request body ---
{"handle":"qa-db370fcfffa9","password":"****"}

--- response: 200 in 62 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb97bca6-90d3-4ee3-a5bb-6a2b744620a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7c1c5cb-59b5-4998-a3c5-d4e72a280918"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e9e0b146-d715-457c-9f75-b29a03968f0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9e0b146-d715-457c-9f75-b29a03968f0f
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e9e0b146-d715-457c-9f75-b29a03968f0f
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
correlation: qa-ecfa47ad-6567-4b28-a935-4db4d7584176

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecfa47ad-6567-4b28-a935-4db4d7584176
Content-Type: application/json

--- request body ---
{"handle":"qa-db370fcfffa9","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ecfa47ad-6567-4b28-a935-4db4d7584176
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ecfa47ad-6567-4b28-a935-4db4d7584176"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ab164199-9097-43c1-a8f8-3e02c484ed30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab164199-9097-43c1-a8f8-3e02c484ed30
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ab164199-9097-43c1-a8f8-3e02c484ed30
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
correlation: qa-80cd916d-9521-4409-a8a2-b23c639dd259

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80cd916d-9521-4409-a8a2-b23c639dd259
Content-Type: application/json

--- request body ---
{"handle":"qa-16c174d9217e","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80cd916d-9521-4409-a8a2-b23c639dd259
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80cd916d-9521-4409-a8a2-b23c639dd259"}
```
