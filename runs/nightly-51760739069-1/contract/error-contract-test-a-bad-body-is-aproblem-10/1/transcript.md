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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-e8f52289-4e03-4691-8240-d184d75d1bee` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-2eff1089-c0cf-42a5-b144-271250f7d972` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-b949efc2-35bb-4c8a-9b8e-93ee64ea53b0` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-f2ec1e80-f25f-48e3-8535-9162913142fb` |
| 5 | `POST /v1/conversations` | 415 | 21 | `qa-47db651a-2d18-4704-873c-c9c24732a7a1` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-a33cac82-8cbd-42d3-92e6-74cf169b80eb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-784294dd-4225-4dce-bf4e-564a4e48198e` |
| 8 | `POST /v1/auth/token` | 401 | 40 | `qa-84adcc13-1c4c-4c81-b16a-fa6e2d6108cb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 87 | `qa-59976da0-70c3-4e51-a0c8-9a7789af4ca6` |
| 10 | `POST /v1/auth/token` | 401 | 53 | `qa-bc0671c4-9333-472b-bece-78337736043c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e8f52289-4e03-4691-8240-d184d75d1bee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8f52289-4e03-4691-8240-d184d75d1bee
Content-Type: application/json

--- request body ---
{"handle":"qa-d07f6171d8b6","displayName":"QA d07f6171d8b6","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8f52289-4e03-4691-8240-d184d75d1bee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Location: /v1/accounts/qa-d07f6171d8b6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa4bd5ed-c13e-4437-9535-4c48980eac43","handle":"qa-d07f6171d8b6","displayName":"QA d07f6171d8b6","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.203881890Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2eff1089-c0cf-42a5-b144-271250f7d972

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2eff1089-c0cf-42a5-b144-271250f7d972
Content-Type: application/json

--- request body ---
{"handle":"qa-36301feef45e","displayName":"QA 36301feef45e","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2eff1089-c0cf-42a5-b144-271250f7d972
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Location: /v1/accounts/qa-36301feef45e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dfad298f-b9dc-4b1f-b373-1ef3c3930a17","handle":"qa-36301feef45e","displayName":"QA 36301feef45e","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.247377490Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b949efc2-35bb-4c8a-9b8e-93ee64ea53b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b949efc2-35bb-4c8a-9b8e-93ee64ea53b0
Content-Type: application/json

--- request body ---
{"handle":"qa-d07f6171d8b6","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b949efc2-35bb-4c8a-9b8e-93ee64ea53b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa4bd5ed-c13e-4437-9535-4c48980eac43"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f2ec1e80-f25f-48e3-8535-9162913142fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2ec1e80-f25f-48e3-8535-9162913142fb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-36301feef45e","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2ec1e80-f25f-48e3-8535-9162913142fb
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
Location: /v1/conversations/cnv_74471cd4-754d-448c-8505-aa88185ddbe6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_74471cd4-754d-448c-8505-aa88185ddbe6","subject":"Error contract","status":"open","region":"eu","participants":["qa-d07f6171d8b6","qa-36301feef45e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.349673543Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-47db651a-2d18-4704-873c-c9c24732a7a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47db651a-2d18-4704-873c-c9c24732a7a1
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47db651a-2d18-4704-873c-c9c24732a7a1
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-47db651a-2d18-4704-873c-c9c24732a7a1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a33cac82-8cbd-42d3-92e6-74cf169b80eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a33cac82-8cbd-42d3-92e6-74cf169b80eb
Content-Type: application/json

--- request body ---
{"handle":"qa-36301feef45e","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a33cac82-8cbd-42d3-92e6-74cf169b80eb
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dfad298f-b9dc-4b1f-b373-1ef3c3930a17"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-784294dd-4225-4dce-bf4e-564a4e48198e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-784294dd-4225-4dce-bf4e-564a4e48198e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-784294dd-4225-4dce-bf4e-564a4e48198e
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
correlation: qa-84adcc13-1c4c-4c81-b16a-fa6e2d6108cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84adcc13-1c4c-4c81-b16a-fa6e2d6108cb
Content-Type: application/json

--- request body ---
{"handle":"qa-36301feef45e","password":"****"}

--- response: 401 in 40 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84adcc13-1c4c-4c81-b16a-fa6e2d6108cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-84adcc13-1c4c-4c81-b16a-fa6e2d6108cb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59976da0-70c3-4e51-a0c8-9a7789af4ca6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59976da0-70c3-4e51-a0c8-9a7789af4ca6
Content-Type: application/json

--- response: 204 in 87 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59976da0-70c3-4e51-a0c8-9a7789af4ca6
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
correlation: qa-bc0671c4-9333-472b-bece-78337736043c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc0671c4-9333-472b-bece-78337736043c
Content-Type: application/json

--- request body ---
{"handle":"qa-d07f6171d8b6","password":"****"}

--- response: 401 in 53 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc0671c4-9333-472b-bece-78337736043c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc0671c4-9333-472b-bece-78337736043c"}
```
