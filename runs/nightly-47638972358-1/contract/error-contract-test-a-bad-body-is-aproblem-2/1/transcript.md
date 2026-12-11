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
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-9027a275-f62a-4383-ac39-9c7e6f7ac6f5` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-1e53f29e-84fa-4ed1-b851-ddc2ecb27444` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-d6e5e6b0-ea66-420d-9154-95db558ace28` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-4722b424-8088-4d27-9358-2122a20c16db` |
| 5 | `POST /v1/auth/token` | 422 | 34 | `qa-36ff5e46-4ba7-45f0-8989-6a5a35dc68ae` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-b06651c6-d498-4c45-94fb-6c73244e5df9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-feeae5c8-9754-455e-a66e-e85e95b31659` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-c38d03fa-8590-4e9e-81e5-232aed47432b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-10b91e35-f4e8-461c-b978-1793aa903d31` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-bcc97088-13e0-4a8c-95ec-f47275f31112` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9027a275-f62a-4383-ac39-9c7e6f7ac6f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9027a275-f62a-4383-ac39-9c7e6f7ac6f5
Content-Type: application/json

--- request body ---
{"handle":"qa-8a7911b3e442","displayName":"QA 8a7911b3e442","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9027a275-f62a-4383-ac39-9c7e6f7ac6f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-8a7911b3e442
X-Served-Region: eu
Content-Length: 181

{"id":"acc_71f47349-e58c-4c1c-b940-a559f51ee1f7","handle":"qa-8a7911b3e442","displayName":"QA 8a7911b3e442","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.982239644Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1e53f29e-84fa-4ed1-b851-ddc2ecb27444

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e53f29e-84fa-4ed1-b851-ddc2ecb27444
Content-Type: application/json

--- request body ---
{"handle":"qa-273d7976bcc5","displayName":"QA 273d7976bcc5","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e53f29e-84fa-4ed1-b851-ddc2ecb27444
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-273d7976bcc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2ffdae9-5670-4ce4-9562-c3db3854d339","handle":"qa-273d7976bcc5","displayName":"QA 273d7976bcc5","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.024905557Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d6e5e6b0-ea66-420d-9154-95db558ace28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6e5e6b0-ea66-420d-9154-95db558ace28
Content-Type: application/json

--- request body ---
{"handle":"qa-8a7911b3e442","password":"****"}

--- response: 200 in 30 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6e5e6b0-ea66-420d-9154-95db558ace28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71f47349-e58c-4c1c-b940-a559f51ee1f7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4722b424-8088-4d27-9358-2122a20c16db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4722b424-8088-4d27-9358-2122a20c16db
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-273d7976bcc5","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4722b424-8088-4d27-9358-2122a20c16db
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
Location: /v1/conversations/cnv_5fedc560-5017-4862-8837-64089a101db9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5fedc560-5017-4862-8837-64089a101db9","subject":"Error contract","status":"open","region":"eu","participants":["qa-8a7911b3e442","qa-273d7976bcc5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.111166577Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-36ff5e46-4ba7-45f0-8989-6a5a35dc68ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36ff5e46-4ba7-45f0-8989-6a5a35dc68ae
Content-Type: application/json

--- request body ---
{"handle":"qa-8a7911b3e442","password":"****","ttlSeconds":0}

--- response: 422 in 34 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36ff5e46-4ba7-45f0-8989-6a5a35dc68ae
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-36ff5e46-4ba7-45f0-8989-6a5a35dc68ae","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b06651c6-d498-4c45-94fb-6c73244e5df9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b06651c6-d498-4c45-94fb-6c73244e5df9
Content-Type: application/json

--- request body ---
{"handle":"qa-273d7976bcc5","password":"****"}

--- response: 200 in 39 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b06651c6-d498-4c45-94fb-6c73244e5df9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2ffdae9-5670-4ce4-9562-c3db3854d339"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-feeae5c8-9754-455e-a66e-e85e95b31659

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-feeae5c8-9754-455e-a66e-e85e95b31659
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-feeae5c8-9754-455e-a66e-e85e95b31659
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
correlation: qa-c38d03fa-8590-4e9e-81e5-232aed47432b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c38d03fa-8590-4e9e-81e5-232aed47432b
Content-Type: application/json

--- request body ---
{"handle":"qa-273d7976bcc5","password":"****"}

--- response: 401 in 30 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c38d03fa-8590-4e9e-81e5-232aed47432b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c38d03fa-8590-4e9e-81e5-232aed47432b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10b91e35-f4e8-461c-b978-1793aa903d31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10b91e35-f4e8-461c-b978-1793aa903d31
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-10b91e35-f4e8-461c-b978-1793aa903d31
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
correlation: qa-bcc97088-13e0-4a8c-95ec-f47275f31112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcc97088-13e0-4a8c-95ec-f47275f31112
Content-Type: application/json

--- request body ---
{"handle":"qa-8a7911b3e442","password":"****"}

--- response: 401 in 35 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcc97088-13e0-4a8c-95ec-f47275f31112
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcc97088-13e0-4a8c-95ec-f47275f31112"}
```
