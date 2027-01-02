# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-e206dad8-b763-4aae-930e-3c3190d62722` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-e723773b-40ee-47c0-9840-2e37a4ef15d9` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-0adb13ca-a233-4ba9-bbeb-8058a2031f43` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-3c85ea51-de4b-481b-b10e-6dac30d6e94e` |
| 5 | `POST /v1/conversations` | 400 | 20 | `qa-23a7ab55-8454-40c1-8a3b-189204633427` |
| 6 | `POST /v1/auth/token` | 200 | 51 | `qa-a11ac274-29a8-4e21-8301-f8016770d5a7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-26ebf328-8461-4868-bb48-3ca249f8bdfe` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-5eea53e6-f1d0-42e9-91bb-2f9866e4a5a3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-db3c579a-81a0-4513-9eb1-9b7257ca7f10` |
| 10 | `POST /v1/auth/token` | 401 | 33 | `qa-20ece78d-38e6-46b8-8918-d815e05bdadb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e206dad8-b763-4aae-930e-3c3190d62722

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e206dad8-b763-4aae-930e-3c3190d62722
Content-Type: application/json

--- request body ---
{"handle":"qa-7ca9457c0d2f","displayName":"QA 7ca9457c0d2f","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e206dad8-b763-4aae-930e-3c3190d62722
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Location: /v1/accounts/qa-7ca9457c0d2f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_85700d0f-f4a6-4fdf-993a-117eca02908a","handle":"qa-7ca9457c0d2f","displayName":"QA 7ca9457c0d2f","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.222395417Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e723773b-40ee-47c0-9840-2e37a4ef15d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e723773b-40ee-47c0-9840-2e37a4ef15d9
Content-Type: application/json

--- request body ---
{"handle":"qa-f8917a084700","displayName":"QA f8917a084700","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e723773b-40ee-47c0-9840-2e37a4ef15d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-f8917a084700
X-Served-Region: eu
Content-Length: 181

{"id":"acc_75a68676-35fa-4e09-87e4-941266169028","handle":"qa-f8917a084700","displayName":"QA f8917a084700","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.275287352Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0adb13ca-a233-4ba9-bbeb-8058a2031f43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0adb13ca-a233-4ba9-bbeb-8058a2031f43
Content-Type: application/json

--- request body ---
{"handle":"qa-7ca9457c0d2f","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0adb13ca-a233-4ba9-bbeb-8058a2031f43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85700d0f-f4a6-4fdf-993a-117eca02908a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3c85ea51-de4b-481b-b10e-6dac30d6e94e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c85ea51-de4b-481b-b10e-6dac30d6e94e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f8917a084700","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c85ea51-de4b-481b-b10e-6dac30d6e94e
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
Location: /v1/conversations/cnv_35f5584e-7848-4402-aaa8-b8fc226e8370
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_35f5584e-7848-4402-aaa8-b8fc226e8370","subject":"Error contract","status":"open","region":"eu","participants":["qa-7ca9457c0d2f","qa-f8917a084700"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.394401518Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-23a7ab55-8454-40c1-8a3b-189204633427

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23a7ab55-8454-40c1-8a3b-189204633427
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23a7ab55-8454-40c1-8a3b-189204633427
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-23a7ab55-8454-40c1-8a3b-189204633427"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a11ac274-29a8-4e21-8301-f8016770d5a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a11ac274-29a8-4e21-8301-f8016770d5a7
Content-Type: application/json

--- request body ---
{"handle":"qa-f8917a084700","password":"****"}

--- response: 200 in 51 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a11ac274-29a8-4e21-8301-f8016770d5a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_75a68676-35fa-4e09-87e4-941266169028"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26ebf328-8461-4868-bb48-3ca249f8bdfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26ebf328-8461-4868-bb48-3ca249f8bdfe
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26ebf328-8461-4868-bb48-3ca249f8bdfe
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
correlation: qa-5eea53e6-f1d0-42e9-91bb-2f9866e4a5a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eea53e6-f1d0-42e9-91bb-2f9866e4a5a3
Content-Type: application/json

--- request body ---
{"handle":"qa-f8917a084700","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5eea53e6-f1d0-42e9-91bb-2f9866e4a5a3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5eea53e6-f1d0-42e9-91bb-2f9866e4a5a3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db3c579a-81a0-4513-9eb1-9b7257ca7f10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db3c579a-81a0-4513-9eb1-9b7257ca7f10
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db3c579a-81a0-4513-9eb1-9b7257ca7f10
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
correlation: qa-20ece78d-38e6-46b8-8918-d815e05bdadb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20ece78d-38e6-46b8-8918-d815e05bdadb
Content-Type: application/json

--- request body ---
{"handle":"qa-7ca9457c0d2f","password":"****"}

--- response: 401 in 33 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20ece78d-38e6-46b8-8918-d815e05bdadb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20ece78d-38e6-46b8-8918-d815e05bdadb"}
```
