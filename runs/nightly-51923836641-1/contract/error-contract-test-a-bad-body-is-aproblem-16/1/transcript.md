# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-5ec04383-fe89-4394-bcba-501e00510120` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-3999f4ca-1d9e-4946-842e-ef2c61f001a9` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-af6bf2b9-6c33-4bae-b5ef-f07f04e999bb` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-24958c1b-6c1d-4af0-9b8d-43a88b553d49` |
| 5 | `POST /v1/credits/purchases` | 415 | 10 | `qa-35285386-4f9e-49d4-a269-833824025dd7` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-af891213-b519-40f9-8d3f-ca04921ce237` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-ad5adaf7-05a3-42a1-b146-45cb7fa27f81` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-dd76a5fa-9495-4dfa-b19f-b628c020d606` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-2be584a3-3e21-442e-a003-a5ba1ca00af2` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-b0501339-f470-49ee-a060-7f490a01026c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ec04383-fe89-4394-bcba-501e00510120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ec04383-fe89-4394-bcba-501e00510120
Content-Type: application/json

--- request body ---
{"handle":"qa-9dbe87308651","displayName":"QA 9dbe87308651","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ec04383-fe89-4394-bcba-501e00510120
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Location: /v1/accounts/qa-9dbe87308651
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f76ca4c-0070-4028-be93-e6bb1ab300d5","handle":"qa-9dbe87308651","displayName":"QA 9dbe87308651","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.298480255Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3999f4ca-1d9e-4946-842e-ef2c61f001a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3999f4ca-1d9e-4946-842e-ef2c61f001a9
Content-Type: application/json

--- request body ---
{"handle":"qa-d75757f89756","displayName":"QA d75757f89756","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3999f4ca-1d9e-4946-842e-ef2c61f001a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Location: /v1/accounts/qa-d75757f89756
X-Served-Region: eu
Content-Length: 181

{"id":"acc_20c5c9c6-c718-48af-8d66-4b481bb05060","handle":"qa-d75757f89756","displayName":"QA d75757f89756","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.342107410Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af6bf2b9-6c33-4bae-b5ef-f07f04e999bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af6bf2b9-6c33-4bae-b5ef-f07f04e999bb
Content-Type: application/json

--- request body ---
{"handle":"qa-9dbe87308651","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-af6bf2b9-6c33-4bae-b5ef-f07f04e999bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f76ca4c-0070-4028-be93-e6bb1ab300d5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-24958c1b-6c1d-4af0-9b8d-43a88b553d49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24958c1b-6c1d-4af0-9b8d-43a88b553d49
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d75757f89756","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-24958c1b-6c1d-4af0-9b8d-43a88b553d49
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
Location: /v1/conversations/cnv_37a6519c-7b1e-42a2-90fc-19152b28ef8c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_37a6519c-7b1e-42a2-90fc-19152b28ef8c","subject":"Error contract","status":"open","region":"eu","participants":["qa-9dbe87308651","qa-d75757f89756"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.420006595Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-35285386-4f9e-49d4-a269-833824025dd7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cb7b1ba72ffe4afa877c23f1d0a88ab1
X-Correlation-Id: qa-35285386-4f9e-49d4-a269-833824025dd7
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35285386-4f9e-49d4-a269-833824025dd7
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-35285386-4f9e-49d4-a269-833824025dd7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-af891213-b519-40f9-8d3f-ca04921ce237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af891213-b519-40f9-8d3f-ca04921ce237
Content-Type: application/json

--- request body ---
{"handle":"qa-d75757f89756","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-af891213-b519-40f9-8d3f-ca04921ce237
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_20c5c9c6-c718-48af-8d66-4b481bb05060"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad5adaf7-05a3-42a1-b146-45cb7fa27f81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad5adaf7-05a3-42a1-b146-45cb7fa27f81
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad5adaf7-05a3-42a1-b146-45cb7fa27f81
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
correlation: qa-dd76a5fa-9495-4dfa-b19f-b628c020d606

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd76a5fa-9495-4dfa-b19f-b628c020d606
Content-Type: application/json

--- request body ---
{"handle":"qa-d75757f89756","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd76a5fa-9495-4dfa-b19f-b628c020d606
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dd76a5fa-9495-4dfa-b19f-b628c020d606"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2be584a3-3e21-442e-a003-a5ba1ca00af2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2be584a3-3e21-442e-a003-a5ba1ca00af2
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2be584a3-3e21-442e-a003-a5ba1ca00af2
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
correlation: qa-b0501339-f470-49ee-a060-7f490a01026c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0501339-f470-49ee-a060-7f490a01026c
Content-Type: application/json

--- request body ---
{"handle":"qa-9dbe87308651","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0501339-f470-49ee-a060-7f490a01026c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0501339-f470-49ee-a060-7f490a01026c"}
```
