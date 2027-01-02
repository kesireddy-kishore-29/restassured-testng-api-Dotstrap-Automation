# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-f402e708-6b92-4d64-a4f7-8bb2c2b62a85` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-f797bb2e-a6de-4d99-9653-3d3ae89fd06c` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-af9f519d-02c9-4abb-a28f-630168e8ba49` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-b2e73238-53e9-43e1-b50b-6f0cad52721d` |
| 5 | `POST /v1/auth/token` | 200 | 40 | `qa-bcf65c27-27cc-488a-aaad-5801d3fb5fa0` |
| 6 | `GET /v1/admin/stats` | 200 | 14 | `qa-3d02cc55-9177-4294-8efc-b083a2dcd122` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-a4601054-f85e-418c-81e0-bd93f26ee0e4` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-6a05e32e-9795-4a8e-9f3b-e8347f0e1e7e` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-6d31228a-7850-4862-9cea-e631361fd52a` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-f66fff34-1a54-400b-b439-3c94eb33e2b3` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-d6f6dad7-d306-47d4-9ebc-1e75519b81f3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f402e708-6b92-4d64-a4f7-8bb2c2b62a85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f402e708-6b92-4d64-a4f7-8bb2c2b62a85
Content-Type: application/json

--- request body ---
{"handle":"qa-2b44653bd1a0","displayName":"QA 2b44653bd1a0","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f402e708-6b92-4d64-a4f7-8bb2c2b62a85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Location: /v1/accounts/qa-2b44653bd1a0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eae0aded-ae12-484e-9566-d810c799f2e6","handle":"qa-2b44653bd1a0","displayName":"QA 2b44653bd1a0","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.878004682Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f797bb2e-a6de-4d99-9653-3d3ae89fd06c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f797bb2e-a6de-4d99-9653-3d3ae89fd06c
Content-Type: application/json

--- request body ---
{"handle":"qa-13e1d52b6efa","displayName":"QA 13e1d52b6efa","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f797bb2e-a6de-4d99-9653-3d3ae89fd06c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Location: /v1/accounts/qa-13e1d52b6efa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2be0cb6-430c-444e-8d4e-fa43c216c6a0","handle":"qa-13e1d52b6efa","displayName":"QA 13e1d52b6efa","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.909179108Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af9f519d-02c9-4abb-a28f-630168e8ba49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af9f519d-02c9-4abb-a28f-630168e8ba49
Content-Type: application/json

--- request body ---
{"handle":"qa-2b44653bd1a0","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-af9f519d-02c9-4abb-a28f-630168e8ba49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eae0aded-ae12-484e-9566-d810c799f2e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b2e73238-53e9-43e1-b50b-6f0cad52721d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2e73238-53e9-43e1-b50b-6f0cad52721d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-13e1d52b6efa","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2e73238-53e9-43e1-b50b-6f0cad52721d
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
Location: /v1/conversations/cnv_f99d8362-ce47-4ef9-8d17-55e15b36258b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f99d8362-ce47-4ef9-8d17-55e15b36258b","subject":"Error contract","status":"open","region":"eu","participants":["qa-2b44653bd1a0","qa-13e1d52b6efa"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.985939301Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-bcf65c27-27cc-488a-aaad-5801d3fb5fa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf65c27-27cc-488a-aaad-5801d3fb5fa0
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcf65c27-27cc-488a-aaad-5801d3fb5fa0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_de5aeeef-c630-4923-9a4f-33c346df0f3c"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-3d02cc55-9177-4294-8efc-b083a2dcd122

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d02cc55-9177-4294-8efc-b083a2dcd122
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d02cc55-9177-4294-8efc-b083a2dcd122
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
Content-Length: 47

{"accounts":11,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-a4601054-f85e-418c-81e0-bd93f26ee0e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4601054-f85e-418c-81e0-bd93f26ee0e4
Content-Type: application/json

--- request body ---
{"handle":"qa-13e1d52b6efa","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4601054-f85e-418c-81e0-bd93f26ee0e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2be0cb6-430c-444e-8d4e-fa43c216c6a0"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a05e32e-9795-4a8e-9f3b-e8347f0e1e7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a05e32e-9795-4a8e-9f3b-e8347f0e1e7e
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a05e32e-9795-4a8e-9f3b-e8347f0e1e7e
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-6d31228a-7850-4862-9cea-e631361fd52a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d31228a-7850-4862-9cea-e631361fd52a
Content-Type: application/json

--- request body ---
{"handle":"qa-13e1d52b6efa","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d31228a-7850-4862-9cea-e631361fd52a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d31228a-7850-4862-9cea-e631361fd52a"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f66fff34-1a54-400b-b439-3c94eb33e2b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f66fff34-1a54-400b-b439-3c94eb33e2b3
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f66fff34-1a54-400b-b439-3c94eb33e2b3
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-d6f6dad7-d306-47d4-9ebc-1e75519b81f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6f6dad7-d306-47d4-9ebc-1e75519b81f3
Content-Type: application/json

--- request body ---
{"handle":"qa-2b44653bd1a0","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6f6dad7-d306-47d4-9ebc-1e75519b81f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d6f6dad7-d306-47d4-9ebc-1e75519b81f3"}
```
