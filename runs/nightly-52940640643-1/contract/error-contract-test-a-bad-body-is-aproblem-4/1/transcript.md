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
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-a5921cc4-f2c3-4a81-b3d2-61119a95427e` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-d13a65c1-b1b6-4442-a9bc-43e1d2017615` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-6d872336-cf94-4ad5-8be6-a95856db3db2` |
| 4 | `POST /v1/conversations` | 201 | 43 | `qa-fc270ea2-f786-4524-b39d-67a36f9ab6fd` |
| 5 | `POST /v1/accounts` | 415 | 19 | `qa-733603ef-fe01-41dd-98b4-8f72f07c08f8` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-dc1a4367-123e-480c-9c04-997e0694f06c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-4856002d-6851-4889-acc8-6a39c499e9c0` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-35d819d5-1c53-4859-a0b0-a3c5c156514f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-a4956a27-027c-42fa-9090-ec460f3433c2` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-0e4ff6c5-b7c3-4870-a8cc-0e18880d1ae5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a5921cc4-f2c3-4a81-b3d2-61119a95427e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5921cc4-f2c3-4a81-b3d2-61119a95427e
Content-Type: application/json

--- request body ---
{"handle":"qa-e7a84fb73a35","displayName":"QA e7a84fb73a35","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5921cc4-f2c3-4a81-b3d2-61119a95427e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Location: /v1/accounts/qa-e7a84fb73a35
X-Served-Region: eu
Content-Length: 181

{"id":"acc_05064a53-32df-4423-8138-563ae47e1fff","handle":"qa-e7a84fb73a35","displayName":"QA e7a84fb73a35","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.797819433Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d13a65c1-b1b6-4442-a9bc-43e1d2017615

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d13a65c1-b1b6-4442-a9bc-43e1d2017615
Content-Type: application/json

--- request body ---
{"handle":"qa-d4986de7e758","displayName":"QA d4986de7e758","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d13a65c1-b1b6-4442-a9bc-43e1d2017615
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Location: /v1/accounts/qa-d4986de7e758
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d7769cb-4b6b-4f87-b87e-b2f7ffd87eea","handle":"qa-d4986de7e758","displayName":"QA d4986de7e758","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.868524576Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6d872336-cf94-4ad5-8be6-a95856db3db2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d872336-cf94-4ad5-8be6-a95856db3db2
Content-Type: application/json

--- request body ---
{"handle":"qa-e7a84fb73a35","password":"****"}

--- response: 200 in 54 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d872336-cf94-4ad5-8be6-a95856db3db2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_05064a53-32df-4423-8138-563ae47e1fff"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fc270ea2-f786-4524-b39d-67a36f9ab6fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc270ea2-f786-4524-b39d-67a36f9ab6fd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d4986de7e758","subject":"Error contract","message":"Hi"}

--- response: 201 in 43 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc270ea2-f786-4524-b39d-67a36f9ab6fd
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
Location: /v1/conversations/cnv_9a6b2b03-7cd6-449b-a4ff-a8d753992927
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9a6b2b03-7cd6-449b-a4ff-a8d753992927","subject":"Error contract","status":"open","region":"eu","participants":["qa-e7a84fb73a35","qa-d4986de7e758"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:25.991615531Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-733603ef-fe01-41dd-98b4-8f72f07c08f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-733603ef-fe01-41dd-98b4-8f72f07c08f8
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-733603ef-fe01-41dd-98b4-8f72f07c08f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-733603ef-fe01-41dd-98b4-8f72f07c08f8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dc1a4367-123e-480c-9c04-997e0694f06c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc1a4367-123e-480c-9c04-997e0694f06c
Content-Type: application/json

--- request body ---
{"handle":"qa-d4986de7e758","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc1a4367-123e-480c-9c04-997e0694f06c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d7769cb-4b6b-4f87-b87e-b2f7ffd87eea"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4856002d-6851-4889-acc8-6a39c499e9c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4856002d-6851-4889-acc8-6a39c499e9c0
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4856002d-6851-4889-acc8-6a39c499e9c0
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
correlation: qa-35d819d5-1c53-4859-a0b0-a3c5c156514f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35d819d5-1c53-4859-a0b0-a3c5c156514f
Content-Type: application/json

--- request body ---
{"handle":"qa-d4986de7e758","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35d819d5-1c53-4859-a0b0-a3c5c156514f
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-35d819d5-1c53-4859-a0b0-a3c5c156514f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4956a27-027c-42fa-9090-ec460f3433c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4956a27-027c-42fa-9090-ec460f3433c2
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4956a27-027c-42fa-9090-ec460f3433c2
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
correlation: qa-0e4ff6c5-b7c3-4870-a8cc-0e18880d1ae5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e4ff6c5-b7c3-4870-a8cc-0e18880d1ae5
Content-Type: application/json

--- request body ---
{"handle":"qa-e7a84fb73a35","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e4ff6c5-b7c3-4870-a8cc-0e18880d1ae5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e4ff6c5-b7c3-4870-a8cc-0e18880d1ae5"}
```
