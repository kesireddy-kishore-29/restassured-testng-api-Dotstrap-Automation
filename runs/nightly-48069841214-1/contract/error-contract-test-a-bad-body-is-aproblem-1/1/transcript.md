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
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-ac651a51-c4f1-4227-a9cf-074676f9e9b6` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-e0143c19-a243-425a-951b-6bf227823f27` |
| 3 | `POST /v1/auth/token` | 200 | 64 | `qa-cf6e9a8c-21c6-42e6-baea-7766d71cb66c` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-a3b8c9c6-4178-4c2d-9089-cb45c98ce6ae` |
| 5 | `POST /v1/auth/token` | 415 | 70 | `qa-ed1c9eb3-fda5-4c71-8a18-339b5b7ec7ef` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-29fabb4f-e783-46f4-85dc-c7a8c7fca158` |
| 7 | `DELETE /v1/accounts/me` | 204 | 42 | `qa-d3939920-7bec-43ff-9a2a-a4bdb7eae9c1` |
| 8 | `POST /v1/auth/token` | 401 | 57 | `qa-9a269555-837c-4c28-82be-cd5e0f162024` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-23f32020-1feb-4c55-a567-c2bc735fc53c` |
| 10 | `POST /v1/auth/token` | 401 | 40 | `qa-dd16db42-2aa9-413c-a001-a580a3b7bb88` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ac651a51-c4f1-4227-a9cf-074676f9e9b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac651a51-c4f1-4227-a9cf-074676f9e9b6
Content-Type: application/json

--- request body ---
{"handle":"qa-cec47759ce05","displayName":"QA cec47759ce05","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac651a51-c4f1-4227-a9cf-074676f9e9b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-cec47759ce05
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14b5edd8-09ae-4299-9397-38370134f497","handle":"qa-cec47759ce05","displayName":"QA cec47759ce05","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.726258427Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e0143c19-a243-425a-951b-6bf227823f27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0143c19-a243-425a-951b-6bf227823f27
Content-Type: application/json

--- request body ---
{"handle":"qa-c6456d6e3a98","displayName":"QA c6456d6e3a98","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0143c19-a243-425a-951b-6bf227823f27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Location: /v1/accounts/qa-c6456d6e3a98
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3267d6b-1e7c-4763-b4c3-276183660de0","handle":"qa-c6456d6e3a98","displayName":"QA c6456d6e3a98","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.793045325Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cf6e9a8c-21c6-42e6-baea-7766d71cb66c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf6e9a8c-21c6-42e6-baea-7766d71cb66c
Content-Type: application/json

--- request body ---
{"handle":"qa-cec47759ce05","password":"****"}

--- response: 200 in 64 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf6e9a8c-21c6-42e6-baea-7766d71cb66c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14b5edd8-09ae-4299-9397-38370134f497"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a3b8c9c6-4178-4c2d-9089-cb45c98ce6ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3b8c9c6-4178-4c2d-9089-cb45c98ce6ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c6456d6e3a98","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3b8c9c6-4178-4c2d-9089-cb45c98ce6ae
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
Location: /v1/conversations/cnv_5b338193-45e3-4ca3-ae68-dfb2ab712d60
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5b338193-45e3-4ca3-ae68-dfb2ab712d60","subject":"Error contract","status":"open","region":"eu","participants":["qa-cec47759ce05","qa-c6456d6e3a98"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.885010180Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-ed1c9eb3-fda5-4c71-8a18-339b5b7ec7ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed1c9eb3-fda5-4c71-8a18-339b5b7ec7ef
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 70 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed1c9eb3-fda5-4c71-8a18-339b5b7ec7ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-ed1c9eb3-fda5-4c71-8a18-339b5b7ec7ef"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-29fabb4f-e783-46f4-85dc-c7a8c7fca158

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29fabb4f-e783-46f4-85dc-c7a8c7fca158
Content-Type: application/json

--- request body ---
{"handle":"qa-c6456d6e3a98","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-29fabb4f-e783-46f4-85dc-c7a8c7fca158
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3267d6b-1e7c-4763-b4c3-276183660de0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d3939920-7bec-43ff-9a2a-a4bdb7eae9c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3939920-7bec-43ff-9a2a-a4bdb7eae9c1
Content-Type: application/json

--- response: 204 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d3939920-7bec-43ff-9a2a-a4bdb7eae9c1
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
correlation: qa-9a269555-837c-4c28-82be-cd5e0f162024

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a269555-837c-4c28-82be-cd5e0f162024
Content-Type: application/json

--- request body ---
{"handle":"qa-c6456d6e3a98","password":"****"}

--- response: 401 in 57 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a269555-837c-4c28-82be-cd5e0f162024
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9a269555-837c-4c28-82be-cd5e0f162024"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23f32020-1feb-4c55-a567-c2bc735fc53c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23f32020-1feb-4c55-a567-c2bc735fc53c
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23f32020-1feb-4c55-a567-c2bc735fc53c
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
correlation: qa-dd16db42-2aa9-413c-a001-a580a3b7bb88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd16db42-2aa9-413c-a001-a580a3b7bb88
Content-Type: application/json

--- request body ---
{"handle":"qa-cec47759ce05","password":"****"}

--- response: 401 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd16db42-2aa9-413c-a001-a580a3b7bb88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dd16db42-2aa9-413c-a001-a580a3b7bb88"}
```
