# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-b9e591dd-2244-45b0-a6ae-f638e78f5182` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-c688561a-8f86-46ce-821a-fb0a25d503df` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-11db499d-bb76-406e-bef6-d95dc2bf4422` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-5f717ae9-0fec-4f2e-ad31-1787c3379fa4` |
| 5 | `POST /v1/conversations` | 415 | 16 | `qa-2c47b315-6c82-4025-ae99-eac25fa91e66` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-6d3bb83d-1ebb-4386-bf2d-2203a812eb61` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-2cf3f302-8048-46ae-acb6-07bcd7e93bb4` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-390e4656-645b-41c6-84e7-47daafc7465d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-1c0255e8-4b81-4df7-82e3-7db20b076564` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-c43488fc-7fac-4b20-b2ae-c9c840355b00` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b9e591dd-2244-45b0-a6ae-f638e78f5182

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9e591dd-2244-45b0-a6ae-f638e78f5182
Content-Type: application/json

--- request body ---
{"handle":"qa-68b6dcf3e6ca","displayName":"QA 68b6dcf3e6ca","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9e591dd-2244-45b0-a6ae-f638e78f5182
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Location: /v1/accounts/qa-68b6dcf3e6ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e110caf2-9dd6-4e0b-9462-920df44de4bd","handle":"qa-68b6dcf3e6ca","displayName":"QA 68b6dcf3e6ca","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.597799729Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c688561a-8f86-46ce-821a-fb0a25d503df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c688561a-8f86-46ce-821a-fb0a25d503df
Content-Type: application/json

--- request body ---
{"handle":"qa-07053a221ed3","displayName":"QA 07053a221ed3","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c688561a-8f86-46ce-821a-fb0a25d503df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 6
Location: /v1/accounts/qa-07053a221ed3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ad8ba55-6c3f-4162-af46-8eb79b65b143","handle":"qa-07053a221ed3","displayName":"QA 07053a221ed3","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.679352690Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-11db499d-bb76-406e-bef6-d95dc2bf4422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11db499d-bb76-406e-bef6-d95dc2bf4422
Content-Type: application/json

--- request body ---
{"handle":"qa-68b6dcf3e6ca","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-11db499d-bb76-406e-bef6-d95dc2bf4422
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e110caf2-9dd6-4e0b-9462-920df44de4bd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5f717ae9-0fec-4f2e-ad31-1787c3379fa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f717ae9-0fec-4f2e-ad31-1787c3379fa4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-07053a221ed3","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f717ae9-0fec-4f2e-ad31-1787c3379fa4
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
Location: /v1/conversations/cnv_42d9a292-eb8c-4891-93a3-7468d0291f8c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_42d9a292-eb8c-4891-93a3-7468d0291f8c","subject":"Error contract","status":"open","region":"eu","participants":["qa-68b6dcf3e6ca","qa-07053a221ed3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.790627187Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-2c47b315-6c82-4025-ae99-eac25fa91e66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c47b315-6c82-4025-ae99-eac25fa91e66
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c47b315-6c82-4025-ae99-eac25fa91e66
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-2c47b315-6c82-4025-ae99-eac25fa91e66"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6d3bb83d-1ebb-4386-bf2d-2203a812eb61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d3bb83d-1ebb-4386-bf2d-2203a812eb61
Content-Type: application/json

--- request body ---
{"handle":"qa-07053a221ed3","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d3bb83d-1ebb-4386-bf2d-2203a812eb61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ad8ba55-6c3f-4162-af46-8eb79b65b143"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cf3f302-8048-46ae-acb6-07bcd7e93bb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cf3f302-8048-46ae-acb6-07bcd7e93bb4
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cf3f302-8048-46ae-acb6-07bcd7e93bb4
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
correlation: qa-390e4656-645b-41c6-84e7-47daafc7465d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-390e4656-645b-41c6-84e7-47daafc7465d
Content-Type: application/json

--- request body ---
{"handle":"qa-07053a221ed3","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-390e4656-645b-41c6-84e7-47daafc7465d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-390e4656-645b-41c6-84e7-47daafc7465d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1c0255e8-4b81-4df7-82e3-7db20b076564

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c0255e8-4b81-4df7-82e3-7db20b076564
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1c0255e8-4b81-4df7-82e3-7db20b076564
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
correlation: qa-c43488fc-7fac-4b20-b2ae-c9c840355b00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c43488fc-7fac-4b20-b2ae-c9c840355b00
Content-Type: application/json

--- request body ---
{"handle":"qa-68b6dcf3e6ca","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c43488fc-7fac-4b20-b2ae-c9c840355b00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c43488fc-7fac-4b20-b2ae-c9c840355b00"}
```
