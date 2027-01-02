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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-9a46cbbf-96f8-41aa-8361-1a83f20f1471` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-ed199597-67ee-453f-bb31-6a008f7d4dd3` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-24be759f-7dab-4a05-81c5-6f8877d95d9d` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-3b05d968-8db3-49f5-a6b6-dca70b1bee57` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 23 | `qa-b4982227-692a-43e8-ac92-9a934c53a5d9` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-4258690d-30c0-4e1c-8633-c2b02a484f5f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-6257d11b-1983-402b-964f-831db768d6cd` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-9f1bfbef-6ac6-4da9-9a80-a247577b77bc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-44cf869f-ec5e-44d2-b8fc-f598b6d66b38` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-776dc6fd-9fc8-4eb5-a089-84dd5f944dee` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9a46cbbf-96f8-41aa-8361-1a83f20f1471

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a46cbbf-96f8-41aa-8361-1a83f20f1471
Content-Type: application/json

--- request body ---
{"handle":"qa-08c0919afe3e","displayName":"QA 08c0919afe3e","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a46cbbf-96f8-41aa-8361-1a83f20f1471
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Location: /v1/accounts/qa-08c0919afe3e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eda3cb07-7730-4c8d-b13a-c2d5b080ba10","handle":"qa-08c0919afe3e","displayName":"QA 08c0919afe3e","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.910094043Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ed199597-67ee-453f-bb31-6a008f7d4dd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed199597-67ee-453f-bb31-6a008f7d4dd3
Content-Type: application/json

--- request body ---
{"handle":"qa-641a28138c03","displayName":"QA 641a28138c03","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed199597-67ee-453f-bb31-6a008f7d4dd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Location: /v1/accounts/qa-641a28138c03
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f4793a8-71d2-45a3-a2db-f74e9fc4125b","handle":"qa-641a28138c03","displayName":"QA 641a28138c03","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.974819886Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-24be759f-7dab-4a05-81c5-6f8877d95d9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24be759f-7dab-4a05-81c5-6f8877d95d9d
Content-Type: application/json

--- request body ---
{"handle":"qa-08c0919afe3e","password":"****"}

--- response: 200 in 56 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-24be759f-7dab-4a05-81c5-6f8877d95d9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eda3cb07-7730-4c8d-b13a-c2d5b080ba10"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3b05d968-8db3-49f5-a6b6-dca70b1bee57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b05d968-8db3-49f5-a6b6-dca70b1bee57
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-641a28138c03","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b05d968-8db3-49f5-a6b6-dca70b1bee57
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
Location: /v1/conversations/cnv_d112c656-b608-4dd2-9608-126df838b20c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d112c656-b608-4dd2-9608-126df838b20c","subject":"Error contract","status":"open","region":"eu","participants":["qa-08c0919afe3e","qa-641a28138c03"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.073028095Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d112c656-b608-4dd2-9608-126df838b20c/messages
correlation: qa-b4982227-692a-43e8-ac92-9a934c53a5d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4982227-692a-43e8-ac92-9a934c53a5d9
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4982227-692a-43e8-ac92-9a934c53a5d9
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_d112c656-b608-4dd2-9608-126df838b20c/messages","correlationId":"qa-b4982227-692a-43e8-ac92-9a934c53a5d9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4258690d-30c0-4e1c-8633-c2b02a484f5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4258690d-30c0-4e1c-8633-c2b02a484f5f
Content-Type: application/json

--- request body ---
{"handle":"qa-641a28138c03","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4258690d-30c0-4e1c-8633-c2b02a484f5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f4793a8-71d2-45a3-a2db-f74e9fc4125b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6257d11b-1983-402b-964f-831db768d6cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6257d11b-1983-402b-964f-831db768d6cd
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6257d11b-1983-402b-964f-831db768d6cd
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
correlation: qa-9f1bfbef-6ac6-4da9-9a80-a247577b77bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f1bfbef-6ac6-4da9-9a80-a247577b77bc
Content-Type: application/json

--- request body ---
{"handle":"qa-641a28138c03","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f1bfbef-6ac6-4da9-9a80-a247577b77bc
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f1bfbef-6ac6-4da9-9a80-a247577b77bc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-44cf869f-ec5e-44d2-b8fc-f598b6d66b38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44cf869f-ec5e-44d2-b8fc-f598b6d66b38
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-44cf869f-ec5e-44d2-b8fc-f598b6d66b38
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
correlation: qa-776dc6fd-9fc8-4eb5-a089-84dd5f944dee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-776dc6fd-9fc8-4eb5-a089-84dd5f944dee
Content-Type: application/json

--- request body ---
{"handle":"qa-08c0919afe3e","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-776dc6fd-9fc8-4eb5-a089-84dd5f944dee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-776dc6fd-9fc8-4eb5-a089-84dd5f944dee"}
```
