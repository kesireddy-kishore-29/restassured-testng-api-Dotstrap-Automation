# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 66 | `qa-594fe740-b98c-4793-b460-c2d53c824af4` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-5653b754-25f9-4ddc-8019-2ca62dd09a50` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-0e3aa21f-6bcd-4f68-b9f2-0d5c2dc97dec` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-09143d0b-0731-448b-84b7-ad1fad8be4a1` |
| 5 | `POST /v1/conversations` | 503 | 32 | `qa-cbdbb269-86e6-43f4-ae02-d83d0687cbe2` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-71b0c2e7-695d-448a-ae69-c96361a48cf0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-c0c32153-2b6f-45e8-89e1-a276b8ff5523` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-13e7fe8c-feac-43f8-874e-794414f8bc97` |
| 9 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-ba89c517-a1a0-4634-8e94-c75e63b751a9` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-6d57ea34-4aa3-445f-a93b-03f3988d41e1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-594fe740-b98c-4793-b460-c2d53c824af4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-594fe740-b98c-4793-b460-c2d53c824af4
Content-Type: application/json

--- request body ---
{"handle":"qa-2915dd7309bf","displayName":"QA 2915dd7309bf","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-594fe740-b98c-4793-b460-c2d53c824af4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Location: /v1/accounts/qa-2915dd7309bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d7958cf7-3d3e-4a01-85a7-8bfc12526fe3","handle":"qa-2915dd7309bf","displayName":"QA 2915dd7309bf","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.392112224Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5653b754-25f9-4ddc-8019-2ca62dd09a50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5653b754-25f9-4ddc-8019-2ca62dd09a50
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2d49e22f3e","displayName":"QA cd2d49e22f3e","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5653b754-25f9-4ddc-8019-2ca62dd09a50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Location: /v1/accounts/qa-cd2d49e22f3e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e72a185a-a043-4557-b249-c24264f394c0","handle":"qa-cd2d49e22f3e","displayName":"QA cd2d49e22f3e","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.439666834Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0e3aa21f-6bcd-4f68-b9f2-0d5c2dc97dec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e3aa21f-6bcd-4f68-b9f2-0d5c2dc97dec
Content-Type: application/json

--- request body ---
{"handle":"qa-2915dd7309bf","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e3aa21f-6bcd-4f68-b9f2-0d5c2dc97dec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d7958cf7-3d3e-4a01-85a7-8bfc12526fe3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-09143d0b-0731-448b-84b7-ad1fad8be4a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09143d0b-0731-448b-84b7-ad1fad8be4a1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd2d49e22f3e","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-09143d0b-0731-448b-84b7-ad1fad8be4a1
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
Location: /v1/conversations/cnv_39273af7-b32e-4ad7-a017-94d0d16ede26
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_39273af7-b32e-4ad7-a017-94d0d16ede26","subject":"Error contract","status":"open","region":"eu","participants":["qa-2915dd7309bf","qa-cd2d49e22f3e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.527815736Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-cbdbb269-86e6-43f4-ae02-d83d0687cbe2

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ed7db52a-f5aa-4e47-90d8-b16b15f907d9
X-Correlation-Id: qa-cbdbb269-86e6-43f4-ae02-d83d0687cbe2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2915dd7309bf","subject":"Probe","message":"Hi"}

--- response: 503 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cbdbb269-86e6-43f4-ae02-d83d0687cbe2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-cbdbb269-86e6-43f4-ae02-d83d0687cbe2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-71b0c2e7-695d-448a-ae69-c96361a48cf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71b0c2e7-695d-448a-ae69-c96361a48cf0
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2d49e22f3e","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-71b0c2e7-695d-448a-ae69-c96361a48cf0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e72a185a-a043-4557-b249-c24264f394c0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c0c32153-2b6f-45e8-89e1-a276b8ff5523

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0c32153-2b6f-45e8-89e1-a276b8ff5523
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c0c32153-2b6f-45e8-89e1-a276b8ff5523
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
correlation: qa-13e7fe8c-feac-43f8-874e-794414f8bc97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13e7fe8c-feac-43f8-874e-794414f8bc97
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2d49e22f3e","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13e7fe8c-feac-43f8-874e-794414f8bc97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-13e7fe8c-feac-43f8-874e-794414f8bc97"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba89c517-a1a0-4634-8e94-c75e63b751a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba89c517-a1a0-4634-8e94-c75e63b751a9
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba89c517-a1a0-4634-8e94-c75e63b751a9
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
correlation: qa-6d57ea34-4aa3-445f-a93b-03f3988d41e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d57ea34-4aa3-445f-a93b-03f3988d41e1
Content-Type: application/json

--- request body ---
{"handle":"qa-2915dd7309bf","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d57ea34-4aa3-445f-a93b-03f3988d41e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d57ea34-4aa3-445f-a93b-03f3988d41e1"}
```
