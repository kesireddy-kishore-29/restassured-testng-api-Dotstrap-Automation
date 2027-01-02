# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-e5416249-60a6-479d-aea9-96580a8c6acd` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-71f4e107-b89f-43a5-8295-b9a9f2815875` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-22702273-0532-4a3e-b218-6585912e7010` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-d3b88ed0-f38f-40fd-b4bf-c04419ac2ea7` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 16 | `qa-4b46ecb6-3e10-4bb0-a573-049e6d4a649e` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-c573755a-2d94-41be-b2b7-95925f22fad1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-45a24b44-a5ab-471b-9e6f-8f3f0256153d` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-d2ce0391-f5d4-49ec-9b4d-ad83001ed570` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-825274f3-d76a-44dc-9c1b-5a14d237a076` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-f77a54ed-4087-4757-8860-b50fa2f772ae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e5416249-60a6-479d-aea9-96580a8c6acd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5416249-60a6-479d-aea9-96580a8c6acd
Content-Type: application/json

--- request body ---
{"handle":"qa-f9ed0ef04f4c","displayName":"QA f9ed0ef04f4c","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5416249-60a6-479d-aea9-96580a8c6acd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Location: /v1/accounts/qa-f9ed0ef04f4c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a797a3b5-2444-4716-9bed-5c08b35a0fbe","handle":"qa-f9ed0ef04f4c","displayName":"QA f9ed0ef04f4c","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.244320098Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-71f4e107-b89f-43a5-8295-b9a9f2815875

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71f4e107-b89f-43a5-8295-b9a9f2815875
Content-Type: application/json

--- request body ---
{"handle":"qa-121dce0c2f78","displayName":"QA 121dce0c2f78","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-71f4e107-b89f-43a5-8295-b9a9f2815875
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Location: /v1/accounts/qa-121dce0c2f78
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9fa50ebf-397e-4eb6-a1b8-cfcc1cdea117","handle":"qa-121dce0c2f78","displayName":"QA 121dce0c2f78","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.301654492Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-22702273-0532-4a3e-b218-6585912e7010

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22702273-0532-4a3e-b218-6585912e7010
Content-Type: application/json

--- request body ---
{"handle":"qa-f9ed0ef04f4c","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-22702273-0532-4a3e-b218-6585912e7010
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a797a3b5-2444-4716-9bed-5c08b35a0fbe"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d3b88ed0-f38f-40fd-b4bf-c04419ac2ea7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3b88ed0-f38f-40fd-b4bf-c04419ac2ea7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-121dce0c2f78","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3b88ed0-f38f-40fd-b4bf-c04419ac2ea7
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
Location: /v1/conversations/cnv_9bd9842c-91d5-4c4d-8e81-b4e98c972aee
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9bd9842c-91d5-4c4d-8e81-b4e98c972aee","subject":"Error contract","status":"open","region":"eu","participants":["qa-f9ed0ef04f4c","qa-121dce0c2f78"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.391219880Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_9bd9842c-91d5-4c4d-8e81-b4e98c972aee/messages
correlation: qa-4b46ecb6-3e10-4bb0-a573-049e6d4a649e

--- request headers ---
Accept: application/json
X-Fault-Key: 78dddad4-2d42-4f74-a803-1c878080164d
X-Fault: unavailable-once
X-Correlation-Id: qa-4b46ecb6-3e10-4bb0-a573-049e6d4a649e
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b46ecb6-3e10-4bb0-a573-049e6d4a649e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9bd9842c-91d5-4c4d-8e81-b4e98c972aee/messages","correlationId":"qa-4b46ecb6-3e10-4bb0-a573-049e6d4a649e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c573755a-2d94-41be-b2b7-95925f22fad1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c573755a-2d94-41be-b2b7-95925f22fad1
Content-Type: application/json

--- request body ---
{"handle":"qa-121dce0c2f78","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c573755a-2d94-41be-b2b7-95925f22fad1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9fa50ebf-397e-4eb6-a1b8-cfcc1cdea117"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45a24b44-a5ab-471b-9e6f-8f3f0256153d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45a24b44-a5ab-471b-9e6f-8f3f0256153d
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45a24b44-a5ab-471b-9e6f-8f3f0256153d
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
correlation: qa-d2ce0391-f5d4-49ec-9b4d-ad83001ed570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2ce0391-f5d4-49ec-9b4d-ad83001ed570
Content-Type: application/json

--- request body ---
{"handle":"qa-121dce0c2f78","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2ce0391-f5d4-49ec-9b4d-ad83001ed570
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d2ce0391-f5d4-49ec-9b4d-ad83001ed570"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-825274f3-d76a-44dc-9c1b-5a14d237a076

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-825274f3-d76a-44dc-9c1b-5a14d237a076
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-825274f3-d76a-44dc-9c1b-5a14d237a076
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
correlation: qa-f77a54ed-4087-4757-8860-b50fa2f772ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f77a54ed-4087-4757-8860-b50fa2f772ae
Content-Type: application/json

--- request body ---
{"handle":"qa-f9ed0ef04f4c","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f77a54ed-4087-4757-8860-b50fa2f772ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f77a54ed-4087-4757-8860-b50fa2f772ae"}
```
