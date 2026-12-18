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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-1f1a9037-0523-44ae-813f-6aad1cf1bba6` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-465a2c46-b63c-4ca1-872c-b7807a67db33` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-7c1ff554-3f0b-420b-ae9b-78ea4b091170` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-55ce68b8-f500-48c2-aeae-0fbe020543f6` |
| 5 | `POST /v1/conversations` | 415 | 30 | `qa-4a4a0b7e-3d68-4c05-ae3a-733abc34f00f` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-4b16b2ef-0742-497a-b87c-4a4fd2a113ac` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-7ecfaef9-4778-4590-bf4e-45b4662744c6` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-fff567c8-e794-4186-bf50-ec7ab5150f97` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-46ac2aad-48d6-42fe-9fd7-5c5c5a2021dc` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-df657488-da6e-44d0-b626-a63c3123d0ad` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1f1a9037-0523-44ae-813f-6aad1cf1bba6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f1a9037-0523-44ae-813f-6aad1cf1bba6
Content-Type: application/json

--- request body ---
{"handle":"qa-7e7ac281cc12","displayName":"QA 7e7ac281cc12","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f1a9037-0523-44ae-813f-6aad1cf1bba6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Location: /v1/accounts/qa-7e7ac281cc12
X-Served-Region: eu
Content-Length: 181

{"id":"acc_82ba97f5-a71e-4005-8b12-101f0cee1773","handle":"qa-7e7ac281cc12","displayName":"QA 7e7ac281cc12","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.831295576Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-465a2c46-b63c-4ca1-872c-b7807a67db33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-465a2c46-b63c-4ca1-872c-b7807a67db33
Content-Type: application/json

--- request body ---
{"handle":"qa-414a6bab0d38","displayName":"QA 414a6bab0d38","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-465a2c46-b63c-4ca1-872c-b7807a67db33
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Location: /v1/accounts/qa-414a6bab0d38
X-Served-Region: eu
Content-Length: 181

{"id":"acc_97c83e89-d479-4fb9-89f7-95a10b315f51","handle":"qa-414a6bab0d38","displayName":"QA 414a6bab0d38","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.889236872Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7c1ff554-3f0b-420b-ae9b-78ea4b091170

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c1ff554-3f0b-420b-ae9b-78ea4b091170
Content-Type: application/json

--- request body ---
{"handle":"qa-7e7ac281cc12","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c1ff554-3f0b-420b-ae9b-78ea4b091170
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82ba97f5-a71e-4005-8b12-101f0cee1773"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-55ce68b8-f500-48c2-aeae-0fbe020543f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55ce68b8-f500-48c2-aeae-0fbe020543f6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-414a6bab0d38","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-55ce68b8-f500-48c2-aeae-0fbe020543f6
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
Location: /v1/conversations/cnv_c323822b-7fcc-4478-a658-02f021fe1415
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c323822b-7fcc-4478-a658-02f021fe1415","subject":"Error contract","status":"open","region":"eu","participants":["qa-7e7ac281cc12","qa-414a6bab0d38"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.965065671Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4a4a0b7e-3d68-4c05-ae3a-733abc34f00f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a4a0b7e-3d68-4c05-ae3a-733abc34f00f
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a4a0b7e-3d68-4c05-ae3a-733abc34f00f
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-4a4a0b7e-3d68-4c05-ae3a-733abc34f00f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4b16b2ef-0742-497a-b87c-4a4fd2a113ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b16b2ef-0742-497a-b87c-4a4fd2a113ac
Content-Type: application/json

--- request body ---
{"handle":"qa-414a6bab0d38","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b16b2ef-0742-497a-b87c-4a4fd2a113ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97c83e89-d479-4fb9-89f7-95a10b315f51"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ecfaef9-4778-4590-bf4e-45b4662744c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ecfaef9-4778-4590-bf4e-45b4662744c6
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ecfaef9-4778-4590-bf4e-45b4662744c6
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
correlation: qa-fff567c8-e794-4186-bf50-ec7ab5150f97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fff567c8-e794-4186-bf50-ec7ab5150f97
Content-Type: application/json

--- request body ---
{"handle":"qa-414a6bab0d38","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fff567c8-e794-4186-bf50-ec7ab5150f97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fff567c8-e794-4186-bf50-ec7ab5150f97"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46ac2aad-48d6-42fe-9fd7-5c5c5a2021dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46ac2aad-48d6-42fe-9fd7-5c5c5a2021dc
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46ac2aad-48d6-42fe-9fd7-5c5c5a2021dc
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
correlation: qa-df657488-da6e-44d0-b626-a63c3123d0ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df657488-da6e-44d0-b626-a63c3123d0ad
Content-Type: application/json

--- request body ---
{"handle":"qa-7e7ac281cc12","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df657488-da6e-44d0-b626-a63c3123d0ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df657488-da6e-44d0-b626-a63c3123d0ad"}
```
