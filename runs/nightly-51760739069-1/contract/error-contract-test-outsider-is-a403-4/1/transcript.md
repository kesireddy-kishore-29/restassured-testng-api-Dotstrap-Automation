# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-0df249c2-32b5-45e9-b2b7-803497f0785b` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-a115b199-1a51-4d74-a764-cbf359325d63` |
| 3 | `POST /v1/accounts` | 201 | 68 | `qa-1bdbd444-92d6-4303-aab0-3fb5c1fb223c` |
| 4 | `POST /v1/auth/token` | 200 | 26 | `qa-dcb76191-0f0d-4b83-a979-765411fc688c` |
| 5 | `POST /v1/conversations` | 201 | 18 | `qa-3b0d945e-2078-4d9d-aea7-d7e78f8a6a5c` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-a454176f-d792-4bfb-9bac-78691236507d` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 24 | `qa-f97bfd00-3d84-42c8-ae70-7288b64c5bd2` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-f8bc6f48-1984-4864-9f3c-7e74ccd780e0` |
| 9 | `POST /v1/auth/token` | 401 | 17 | `qa-b912705d-c46b-4300-a137-03ce8bd07a06` |
| 10 | `POST /v1/auth/token` | 200 | 25 | `qa-b250c68d-c872-4ba4-b3b9-6ff5346519d1` |
| 11 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-fbdbfd30-3c20-4036-a1da-e2029c8d473a` |
| 12 | `POST /v1/auth/token` | 401 | 41 | `qa-d578ada0-03c4-48e3-acd0-6247e9a8acaf` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-cbd81333-2192-41f8-83bf-f007b619b616` |
| 14 | `POST /v1/auth/token` | 401 | 25 | `qa-03ff262f-97a0-4633-a393-afa51cd08b02` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0df249c2-32b5-45e9-b2b7-803497f0785b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df249c2-32b5-45e9-b2b7-803497f0785b
Content-Type: application/json

--- request body ---
{"handle":"qa-ea2c2d0680eb","displayName":"QA ea2c2d0680eb","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0df249c2-32b5-45e9-b2b7-803497f0785b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Location: /v1/accounts/qa-ea2c2d0680eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fa44a0e3-d446-44bd-a5a2-4018603eac9e","handle":"qa-ea2c2d0680eb","displayName":"QA ea2c2d0680eb","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.513136140Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a115b199-1a51-4d74-a764-cbf359325d63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a115b199-1a51-4d74-a764-cbf359325d63
Content-Type: application/json

--- request body ---
{"handle":"qa-bb9185827691","displayName":"QA bb9185827691","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-a115b199-1a51-4d74-a764-cbf359325d63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Location: /v1/accounts/qa-bb9185827691
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c9683c80-f6fb-4050-b591-01aad40cc1e2","handle":"qa-bb9185827691","displayName":"QA bb9185827691","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.562081469Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-1bdbd444-92d6-4303-aab0-3fb5c1fb223c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bdbd444-92d6-4303-aab0-3fb5c1fb223c
Content-Type: application/json

--- request body ---
{"handle":"qa-ba1ecaf411f4","displayName":"QA ba1ecaf411f4","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bdbd444-92d6-4303-aab0-3fb5c1fb223c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Location: /v1/accounts/qa-ba1ecaf411f4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_11c2712b-81ec-4ee0-a339-311a79899d8a","handle":"qa-ba1ecaf411f4","displayName":"QA ba1ecaf411f4","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.675861655Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-dcb76191-0f0d-4b83-a979-765411fc688c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcb76191-0f0d-4b83-a979-765411fc688c
Content-Type: application/json

--- request body ---
{"handle":"qa-ea2c2d0680eb","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcb76191-0f0d-4b83-a979-765411fc688c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa44a0e3-d446-44bd-a5a2-4018603eac9e"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3b0d945e-2078-4d9d-aea7-d7e78f8a6a5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b0d945e-2078-4d9d-aea7-d7e78f8a6a5c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bb9185827691","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b0d945e-2078-4d9d-aea7-d7e78f8a6a5c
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
Location: /v1/conversations/cnv_3f8b06c6-de43-4a89-9036-5a49eb788396
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3f8b06c6-de43-4a89-9036-5a49eb788396","subject":"Error contract","status":"open","region":"eu","participants":["qa-ea2c2d0680eb","qa-bb9185827691"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.760701563Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a454176f-d792-4bfb-9bac-78691236507d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a454176f-d792-4bfb-9bac-78691236507d
Content-Type: application/json

--- request body ---
{"handle":"qa-ba1ecaf411f4","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-a454176f-d792-4bfb-9bac-78691236507d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11c2712b-81ec-4ee0-a339-311a79899d8a"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_3f8b06c6-de43-4a89-9036-5a49eb788396/close
correlation: qa-f97bfd00-3d84-42c8-ae70-7288b64c5bd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f97bfd00-3d84-42c8-ae70-7288b64c5bd2
Content-Type: application/json

--- response: 403 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f97bfd00-3d84-42c8-ae70-7288b64c5bd2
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_3f8b06c6-de43-4a89-9036-5a49eb788396/close","correlationId":"qa-f97bfd00-3d84-42c8-ae70-7288b64c5bd2"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8bc6f48-1984-4864-9f3c-7e74ccd780e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8bc6f48-1984-4864-9f3c-7e74ccd780e0
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8bc6f48-1984-4864-9f3c-7e74ccd780e0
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-b912705d-c46b-4300-a137-03ce8bd07a06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b912705d-c46b-4300-a137-03ce8bd07a06
Content-Type: application/json

--- request body ---
{"handle":"qa-ba1ecaf411f4","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b912705d-c46b-4300-a137-03ce8bd07a06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b912705d-c46b-4300-a137-03ce8bd07a06"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b250c68d-c872-4ba4-b3b9-6ff5346519d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b250c68d-c872-4ba4-b3b9-6ff5346519d1
Content-Type: application/json

--- request body ---
{"handle":"qa-bb9185827691","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b250c68d-c872-4ba4-b3b9-6ff5346519d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c9683c80-f6fb-4050-b591-01aad40cc1e2"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fbdbfd30-3c20-4036-a1da-e2029c8d473a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbdbfd30-3c20-4036-a1da-e2029c8d473a
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fbdbfd30-3c20-4036-a1da-e2029c8d473a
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-d578ada0-03c4-48e3-acd0-6247e9a8acaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d578ada0-03c4-48e3-acd0-6247e9a8acaf
Content-Type: application/json

--- request body ---
{"handle":"qa-bb9185827691","password":"****"}

--- response: 401 in 41 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d578ada0-03c4-48e3-acd0-6247e9a8acaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d578ada0-03c4-48e3-acd0-6247e9a8acaf"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cbd81333-2192-41f8-83bf-f007b619b616

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbd81333-2192-41f8-83bf-f007b619b616
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cbd81333-2192-41f8-83bf-f007b619b616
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-03ff262f-97a0-4633-a393-afa51cd08b02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03ff262f-97a0-4633-a393-afa51cd08b02
Content-Type: application/json

--- request body ---
{"handle":"qa-ea2c2d0680eb","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03ff262f-97a0-4633-a393-afa51cd08b02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03ff262f-97a0-4633-a393-afa51cd08b02"}
```
