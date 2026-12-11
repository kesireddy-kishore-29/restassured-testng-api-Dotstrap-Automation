# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-20155bc3-6808-4036-9ce8-406bd306cd90` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-5190cdf0-f5a9-426c-b19d-28ccb6a02faf` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-2aab19b8-099a-49c4-9abd-c3bbd29bd641` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-c78c3c67-3025-4980-90d3-b21f6154ab82` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 42 | `qa-1e35da3e-7bbd-40a3-92f6-22d0409e1dd3` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-496dcdfb-701d-4eea-ba07-3a5437b3466c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-405fae9b-9d35-4be0-8962-0d66aaa69f1f` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-2cf11e13-7341-4abe-8f4d-7bf206b73dd8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-b435e427-a26d-4293-a573-3e9c8090c676` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-480b2522-2c20-4ad4-8045-cdba84ff69bb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-20155bc3-6808-4036-9ce8-406bd306cd90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20155bc3-6808-4036-9ce8-406bd306cd90
Content-Type: application/json

--- request body ---
{"handle":"qa-9db7b4889df8","displayName":"QA 9db7b4889df8","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-20155bc3-6808-4036-9ce8-406bd306cd90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Location: /v1/accounts/qa-9db7b4889df8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3f7aabb8-9faa-449c-982e-e635c770efac","handle":"qa-9db7b4889df8","displayName":"QA 9db7b4889df8","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.091007295Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5190cdf0-f5a9-426c-b19d-28ccb6a02faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5190cdf0-f5a9-426c-b19d-28ccb6a02faf
Content-Type: application/json

--- request body ---
{"handle":"qa-f887cab71913","displayName":"QA f887cab71913","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5190cdf0-f5a9-426c-b19d-28ccb6a02faf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 7
Location: /v1/accounts/qa-f887cab71913
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e5702398-a84f-48f7-8f47-c9f4099aa326","handle":"qa-f887cab71913","displayName":"QA f887cab71913","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.127746102Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2aab19b8-099a-49c4-9abd-c3bbd29bd641

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2aab19b8-099a-49c4-9abd-c3bbd29bd641
Content-Type: application/json

--- request body ---
{"handle":"qa-9db7b4889df8","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2aab19b8-099a-49c4-9abd-c3bbd29bd641
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3f7aabb8-9faa-449c-982e-e635c770efac"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c78c3c67-3025-4980-90d3-b21f6154ab82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c78c3c67-3025-4980-90d3-b21f6154ab82
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f887cab71913","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c78c3c67-3025-4980-90d3-b21f6154ab82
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
Location: /v1/conversations/cnv_1d9d981c-d1ab-497a-8b81-ff5a84d5380b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1d9d981c-d1ab-497a-8b81-ff5a84d5380b","subject":"Error contract","status":"open","region":"eu","participants":["qa-9db7b4889df8","qa-f887cab71913"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.190333656Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1d9d981c-d1ab-497a-8b81-ff5a84d5380b/messages
correlation: qa-1e35da3e-7bbd-40a3-92f6-22d0409e1dd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e35da3e-7bbd-40a3-92f6-22d0409e1dd3
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 42 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e35da3e-7bbd-40a3-92f6-22d0409e1dd3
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_1d9d981c-d1ab-497a-8b81-ff5a84d5380b/messages","correlationId":"qa-1e35da3e-7bbd-40a3-92f6-22d0409e1dd3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-496dcdfb-701d-4eea-ba07-3a5437b3466c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-496dcdfb-701d-4eea-ba07-3a5437b3466c
Content-Type: application/json

--- request body ---
{"handle":"qa-f887cab71913","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-496dcdfb-701d-4eea-ba07-3a5437b3466c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e5702398-a84f-48f7-8f47-c9f4099aa326"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-405fae9b-9d35-4be0-8962-0d66aaa69f1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-405fae9b-9d35-4be0-8962-0d66aaa69f1f
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-405fae9b-9d35-4be0-8962-0d66aaa69f1f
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
correlation: qa-2cf11e13-7341-4abe-8f4d-7bf206b73dd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cf11e13-7341-4abe-8f4d-7bf206b73dd8
Content-Type: application/json

--- request body ---
{"handle":"qa-f887cab71913","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cf11e13-7341-4abe-8f4d-7bf206b73dd8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2cf11e13-7341-4abe-8f4d-7bf206b73dd8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b435e427-a26d-4293-a573-3e9c8090c676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b435e427-a26d-4293-a573-3e9c8090c676
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b435e427-a26d-4293-a573-3e9c8090c676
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
correlation: qa-480b2522-2c20-4ad4-8045-cdba84ff69bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-480b2522-2c20-4ad4-8045-cdba84ff69bb
Content-Type: application/json

--- request body ---
{"handle":"qa-9db7b4889df8","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-480b2522-2c20-4ad4-8045-cdba84ff69bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-480b2522-2c20-4ad4-8045-cdba84ff69bb"}
```
