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
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-3c7ce46f-7d57-4f0a-aff8-9c53fd5658af` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-2143d428-f6cb-4423-9866-d6f572377fda` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-31116a64-92f7-4794-9033-12b7e617543e` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-9c0d20e9-dcaa-40c2-95ca-582725e932b4` |
| 5 | `POST /v1/accounts` | 415 | 5 | `qa-9abf0c19-604c-4e7e-a44a-7929e45fb30f` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-dccea945-fc41-4b94-97a6-a13c84e15ce8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f169ca2d-e9e4-408b-8a24-959710fa1681` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-b08db83e-7aa7-4f94-a438-9f0f6feaf7da` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-d143a9a7-31d2-4a5b-b0aa-18e190e804d1` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-9b3f9cac-882c-44ea-a9a9-b636af38efe4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3c7ce46f-7d57-4f0a-aff8-9c53fd5658af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c7ce46f-7d57-4f0a-aff8-9c53fd5658af
Content-Type: application/json

--- request body ---
{"handle":"qa-e8d231826312","displayName":"QA e8d231826312","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c7ce46f-7d57-4f0a-aff8-9c53fd5658af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 9
Location: /v1/accounts/qa-e8d231826312
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03dad8fd-fbd5-4d0a-876c-2119e1d30a6b","handle":"qa-e8d231826312","displayName":"QA e8d231826312","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.015058003Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2143d428-f6cb-4423-9866-d6f572377fda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2143d428-f6cb-4423-9866-d6f572377fda
Content-Type: application/json

--- request body ---
{"handle":"qa-388243192d7f","displayName":"QA 388243192d7f","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2143d428-f6cb-4423-9866-d6f572377fda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 9
Location: /v1/accounts/qa-388243192d7f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a479ba4-1c36-4835-8a2b-e4a8d8f069da","handle":"qa-388243192d7f","displayName":"QA 388243192d7f","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.053785516Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-31116a64-92f7-4794-9033-12b7e617543e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31116a64-92f7-4794-9033-12b7e617543e
Content-Type: application/json

--- request body ---
{"handle":"qa-e8d231826312","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-31116a64-92f7-4794-9033-12b7e617543e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03dad8fd-fbd5-4d0a-876c-2119e1d30a6b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9c0d20e9-dcaa-40c2-95ca-582725e932b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c0d20e9-dcaa-40c2-95ca-582725e932b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-388243192d7f","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c0d20e9-dcaa-40c2-95ca-582725e932b4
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
Location: /v1/conversations/cnv_5e7edacd-ca25-4b3e-81bb-feba1d629f56
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5e7edacd-ca25-4b3e-81bb-feba1d629f56","subject":"Error contract","status":"open","region":"eu","participants":["qa-e8d231826312","qa-388243192d7f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.138940278Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-9abf0c19-604c-4e7e-a44a-7929e45fb30f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9abf0c19-604c-4e7e-a44a-7929e45fb30f
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9abf0c19-604c-4e7e-a44a-7929e45fb30f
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
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-9abf0c19-604c-4e7e-a44a-7929e45fb30f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dccea945-fc41-4b94-97a6-a13c84e15ce8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dccea945-fc41-4b94-97a6-a13c84e15ce8
Content-Type: application/json

--- request body ---
{"handle":"qa-388243192d7f","password":"****"}

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-dccea945-fc41-4b94-97a6-a13c84e15ce8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a479ba4-1c36-4835-8a2b-e4a8d8f069da"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f169ca2d-e9e4-408b-8a24-959710fa1681

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f169ca2d-e9e4-408b-8a24-959710fa1681
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f169ca2d-e9e4-408b-8a24-959710fa1681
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
correlation: qa-b08db83e-7aa7-4f94-a438-9f0f6feaf7da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b08db83e-7aa7-4f94-a438-9f0f6feaf7da
Content-Type: application/json

--- request body ---
{"handle":"qa-388243192d7f","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b08db83e-7aa7-4f94-a438-9f0f6feaf7da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b08db83e-7aa7-4f94-a438-9f0f6feaf7da"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d143a9a7-31d2-4a5b-b0aa-18e190e804d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d143a9a7-31d2-4a5b-b0aa-18e190e804d1
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d143a9a7-31d2-4a5b-b0aa-18e190e804d1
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
correlation: qa-9b3f9cac-882c-44ea-a9a9-b636af38efe4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b3f9cac-882c-44ea-a9a9-b636af38efe4
Content-Type: application/json

--- request body ---
{"handle":"qa-e8d231826312","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b3f9cac-882c-44ea-a9a9-b636af38efe4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b3f9cac-882c-44ea-a9a9-b636af38efe4"}
```
