# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-655ce7d2-c348-484b-9662-d5c6dd179b54` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-1c8f202a-6b64-497b-b909-2006a5852b57` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-ddfcfbb1-60ef-410e-aa30-372dc4166458` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-cd5223dd-3d07-42ae-8e52-7d2394de9aa8` |
| 5 | `POST /v1/accounts` | 415 | 16 | `qa-88f9afe4-a185-4085-bc10-0c8d02011ead` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-88ae2089-5bc3-472d-b0a8-c37d4ffda531` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-086d99bc-4d0f-4082-91e6-ad7dcdb52036` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-889d663e-d80d-4cbf-8515-9079ce4a5e0c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-86d3dc17-6e4d-44a4-ad8d-908cd43e4087` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-25fd4943-27b6-4564-8187-c81fd207e87c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-655ce7d2-c348-484b-9662-d5c6dd179b54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-655ce7d2-c348-484b-9662-d5c6dd179b54
Content-Type: application/json

--- request body ---
{"handle":"qa-04282475d888","displayName":"QA 04282475d888","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-655ce7d2-c348-484b-9662-d5c6dd179b54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Location: /v1/accounts/qa-04282475d888
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5de8ab99-dd65-4fd0-b781-5cad6832c371","handle":"qa-04282475d888","displayName":"QA 04282475d888","region":"eu","role":"user","createdAt":"2027-01-01T09:55:10.910663780Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1c8f202a-6b64-497b-b909-2006a5852b57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c8f202a-6b64-497b-b909-2006a5852b57
Content-Type: application/json

--- request body ---
{"handle":"qa-1fefb4a1e2fd","displayName":"QA 1fefb4a1e2fd","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c8f202a-6b64-497b-b909-2006a5852b57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Location: /v1/accounts/qa-1fefb4a1e2fd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_08aaa298-a540-4892-afc4-1cda69ec04b7","handle":"qa-1fefb4a1e2fd","displayName":"QA 1fefb4a1e2fd","region":"eu","role":"user","createdAt":"2027-01-01T09:55:10.974442285Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ddfcfbb1-60ef-410e-aa30-372dc4166458

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddfcfbb1-60ef-410e-aa30-372dc4166458
Content-Type: application/json

--- request body ---
{"handle":"qa-04282475d888","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddfcfbb1-60ef-410e-aa30-372dc4166458
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5de8ab99-dd65-4fd0-b781-5cad6832c371"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cd5223dd-3d07-42ae-8e52-7d2394de9aa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd5223dd-3d07-42ae-8e52-7d2394de9aa8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1fefb4a1e2fd","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd5223dd-3d07-42ae-8e52-7d2394de9aa8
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
Location: /v1/conversations/cnv_40deeefb-7c80-4d19-a610-b172faa305d8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_40deeefb-7c80-4d19-a610-b172faa305d8","subject":"Error contract","status":"open","region":"eu","participants":["qa-04282475d888","qa-1fefb4a1e2fd"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.091492084Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-88f9afe4-a185-4085-bc10-0c8d02011ead

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88f9afe4-a185-4085-bc10-0c8d02011ead
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88f9afe4-a185-4085-bc10-0c8d02011ead
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 7
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-88f9afe4-a185-4085-bc10-0c8d02011ead"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-88ae2089-5bc3-472d-b0a8-c37d4ffda531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88ae2089-5bc3-472d-b0a8-c37d4ffda531
Content-Type: application/json

--- request body ---
{"handle":"qa-1fefb4a1e2fd","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-88ae2089-5bc3-472d-b0a8-c37d4ffda531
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_08aaa298-a540-4892-afc4-1cda69ec04b7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-086d99bc-4d0f-4082-91e6-ad7dcdb52036

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-086d99bc-4d0f-4082-91e6-ad7dcdb52036
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-086d99bc-4d0f-4082-91e6-ad7dcdb52036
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
correlation: qa-889d663e-d80d-4cbf-8515-9079ce4a5e0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-889d663e-d80d-4cbf-8515-9079ce4a5e0c
Content-Type: application/json

--- request body ---
{"handle":"qa-1fefb4a1e2fd","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-889d663e-d80d-4cbf-8515-9079ce4a5e0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-889d663e-d80d-4cbf-8515-9079ce4a5e0c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-86d3dc17-6e4d-44a4-ad8d-908cd43e4087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86d3dc17-6e4d-44a4-ad8d-908cd43e4087
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-86d3dc17-6e4d-44a4-ad8d-908cd43e4087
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
correlation: qa-25fd4943-27b6-4564-8187-c81fd207e87c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25fd4943-27b6-4564-8187-c81fd207e87c
Content-Type: application/json

--- request body ---
{"handle":"qa-04282475d888","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25fd4943-27b6-4564-8187-c81fd207e87c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25fd4943-27b6-4564-8187-c81fd207e87c"}
```
