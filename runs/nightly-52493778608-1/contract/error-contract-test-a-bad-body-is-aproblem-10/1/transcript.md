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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-dcdbb5e3-18a0-423b-9637-6da13eb65670` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-86ab0bd0-a3ca-4355-93f3-b66d94bdeb9b` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-866492f6-3f0e-4732-8acf-2fcb01f3371b` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-e9e75742-8cd3-4e42-a8ed-9ac7d254f8d0` |
| 5 | `POST /v1/conversations` | 415 | 12 | `qa-0a64c338-88de-4666-9577-4239a358f681` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-26ba9b94-6361-4449-bd76-cfc67053d453` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-e277b4c3-e49a-4ae9-a86d-9ac0a0654852` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-c38265ca-b776-44d4-abca-95423c00534e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-bddd5b0f-3704-46a3-ae83-b7852b73a6f0` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-66aabb57-ebfc-4ef5-8702-034b66aa00ec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dcdbb5e3-18a0-423b-9637-6da13eb65670

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcdbb5e3-18a0-423b-9637-6da13eb65670
Content-Type: application/json

--- request body ---
{"handle":"qa-81ac15e5c337","displayName":"QA 81ac15e5c337","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcdbb5e3-18a0-423b-9637-6da13eb65670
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
Location: /v1/accounts/qa-81ac15e5c337
X-Served-Region: eu
Content-Length: 181

{"id":"acc_56d9df5b-5af5-46d2-8254-3cb9de10b510","handle":"qa-81ac15e5c337","displayName":"QA 81ac15e5c337","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.838082754Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-86ab0bd0-a3ca-4355-93f3-b66d94bdeb9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86ab0bd0-a3ca-4355-93f3-b66d94bdeb9b
Content-Type: application/json

--- request body ---
{"handle":"qa-4dea58b404b7","displayName":"QA 4dea58b404b7","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-86ab0bd0-a3ca-4355-93f3-b66d94bdeb9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-4dea58b404b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_84ba8b52-7c8d-42f0-8851-5d88fddf8538","handle":"qa-4dea58b404b7","displayName":"QA 4dea58b404b7","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.892592487Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-866492f6-3f0e-4732-8acf-2fcb01f3371b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-866492f6-3f0e-4732-8acf-2fcb01f3371b
Content-Type: application/json

--- request body ---
{"handle":"qa-81ac15e5c337","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-866492f6-3f0e-4732-8acf-2fcb01f3371b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56d9df5b-5af5-46d2-8254-3cb9de10b510"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e9e75742-8cd3-4e42-a8ed-9ac7d254f8d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9e75742-8cd3-4e42-a8ed-9ac7d254f8d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4dea58b404b7","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9e75742-8cd3-4e42-a8ed-9ac7d254f8d0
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
Location: /v1/conversations/cnv_ce1a0bdb-4d5a-46fc-8f25-48260ff4ea68
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ce1a0bdb-4d5a-46fc-8f25-48260ff4ea68","subject":"Error contract","status":"open","region":"eu","participants":["qa-81ac15e5c337","qa-4dea58b404b7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.995113303Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-0a64c338-88de-4666-9577-4239a358f681

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a64c338-88de-4666-9577-4239a358f681
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a64c338-88de-4666-9577-4239a358f681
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-0a64c338-88de-4666-9577-4239a358f681"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-26ba9b94-6361-4449-bd76-cfc67053d453

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26ba9b94-6361-4449-bd76-cfc67053d453
Content-Type: application/json

--- request body ---
{"handle":"qa-4dea58b404b7","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-26ba9b94-6361-4449-bd76-cfc67053d453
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_84ba8b52-7c8d-42f0-8851-5d88fddf8538"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e277b4c3-e49a-4ae9-a86d-9ac0a0654852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e277b4c3-e49a-4ae9-a86d-9ac0a0654852
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e277b4c3-e49a-4ae9-a86d-9ac0a0654852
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
correlation: qa-c38265ca-b776-44d4-abca-95423c00534e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c38265ca-b776-44d4-abca-95423c00534e
Content-Type: application/json

--- request body ---
{"handle":"qa-4dea58b404b7","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c38265ca-b776-44d4-abca-95423c00534e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c38265ca-b776-44d4-abca-95423c00534e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bddd5b0f-3704-46a3-ae83-b7852b73a6f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bddd5b0f-3704-46a3-ae83-b7852b73a6f0
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bddd5b0f-3704-46a3-ae83-b7852b73a6f0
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
correlation: qa-66aabb57-ebfc-4ef5-8702-034b66aa00ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66aabb57-ebfc-4ef5-8702-034b66aa00ec
Content-Type: application/json

--- request body ---
{"handle":"qa-81ac15e5c337","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66aabb57-ebfc-4ef5-8702-034b66aa00ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-66aabb57-ebfc-4ef5-8702-034b66aa00ec"}
```
