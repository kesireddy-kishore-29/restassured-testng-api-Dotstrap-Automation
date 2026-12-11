# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 335 | `qa-f4ebec50-0ae8-4472-bf26-6e53f96583b9` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-7aceaa5d-c46c-49da-bd6d-571f6235864f` |
| 3 | `POST /v1/accounts` | 201 | 19 | `qa-c25aafeb-d0fa-4538-850c-682484b41df4` |
| 4 | `POST /v1/auth/token` | 200 | 37 | `qa-40b13789-035a-4b4f-b5b0-f996d2ef0fa5` |
| 5 | `POST /v1/conversations` | 201 | 42 | `qa-c1d1d053-697f-4a02-a20f-88c7ad8fdd7f` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-80249035-8e27-4428-b3d6-ab61745c9bfb` |
| 7 | `GET /v1/conversations/{id}` | 403 | 24 | `qa-cc20fb61-5cc1-4102-a830-64cd4f5396ea` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 19 | `qa-5258263a-f5b7-4bac-894c-6c2550fb2618` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 17 | `qa-2829bbd5-c0e2-46a8-9941-0eeb29b74fec` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3d7306c6-6e3e-4237-9c92-40ac194f2d28` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-5d406963-9a7b-4361-a39a-9610d18fea36` |
| 12 | `POST /v1/auth/token` | 200 | 30 | `qa-22e5e969-d059-43c9-a8b9-0bd87b46037a` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c8339bf3-2c43-4c34-9852-cb7f64f6b80e` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-8ea153e5-0439-4c25-8d6d-b3f781ab830c` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-24e7158a-f23c-4f20-ae7f-ebfab30e12de` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-b7ac2a6d-457b-4bf4-9eb6-e8dd2638dfdf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f4ebec50-0ae8-4472-bf26-6e53f96583b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4ebec50-0ae8-4472-bf26-6e53f96583b9
Content-Type: application/json

--- request body ---
{"handle":"qa-7211594ef285","displayName":"QA 7211594ef285","password":"****","region":"eu"}

--- response: 201 in 335 ms ---
Date: Thu, 10 Dec 2026 16:58:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4ebec50-0ae8-4472-bf26-6e53f96583b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-7211594ef285
X-Served-Region: eu
Content-Length: 181

{"id":"acc_afe00ab1-d62d-44a9-9774-7011db4ed974","handle":"qa-7211594ef285","displayName":"QA 7211594ef285","region":"eu","role":"user","createdAt":"2026-12-10T16:58:13.397223460Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7aceaa5d-c46c-49da-bd6d-571f6235864f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aceaa5d-c46c-49da-bd6d-571f6235864f
Content-Type: application/json

--- request body ---
{"handle":"qa-3afe4bfcd891","displayName":"QA 3afe4bfcd891","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-7aceaa5d-c46c-49da-bd6d-571f6235864f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-3afe4bfcd891
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04329876-3858-410b-a4eb-b5eeb94002fb","handle":"qa-3afe4bfcd891","displayName":"QA 3afe4bfcd891","region":"eu","role":"user","createdAt":"2026-12-10T16:58:13.661950222Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c25aafeb-d0fa-4538-850c-682484b41df4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c25aafeb-d0fa-4538-850c-682484b41df4
Content-Type: application/json

--- request body ---
{"handle":"qa-d87384629f34","displayName":"QA d87384629f34","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c25aafeb-d0fa-4538-850c-682484b41df4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-d87384629f34
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f9585392-a139-4ede-bd8c-ccd1f24089ac","handle":"qa-d87384629f34","displayName":"QA d87384629f34","region":"eu","role":"user","createdAt":"2026-12-10T16:58:13.692988251Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-40b13789-035a-4b4f-b5b0-f996d2ef0fa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40b13789-035a-4b4f-b5b0-f996d2ef0fa5
Content-Type: application/json

--- request body ---
{"handle":"qa-7211594ef285","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-40b13789-035a-4b4f-b5b0-f996d2ef0fa5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_afe00ab1-d62d-44a9-9774-7011db4ed974"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c1d1d053-697f-4a02-a20f-88c7ad8fdd7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1d1d053-697f-4a02-a20f-88c7ad8fdd7f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3afe4bfcd891","subject":"Private","message":"Just us"}

--- response: 201 in 42 ms ---
Date: Thu, 10 Dec 2026 16:58:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1d1d053-697f-4a02-a20f-88c7ad8fdd7f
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
Location: /v1/conversations/cnv_fc6a485f-49b0-4182-b60d-721543f34ad2
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_fc6a485f-49b0-4182-b60d-721543f34ad2","subject":"Private","status":"open","region":"eu","participants":["qa-7211594ef285","qa-3afe4bfcd891"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:13.814964586Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-80249035-8e27-4428-b3d6-ab61745c9bfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80249035-8e27-4428-b3d6-ab61745c9bfb
Content-Type: application/json

--- request body ---
{"handle":"qa-d87384629f34","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-80249035-8e27-4428-b3d6-ab61745c9bfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f9585392-a139-4ede-bd8c-ccd1f24089ac"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_fc6a485f-49b0-4182-b60d-721543f34ad2
correlation: qa-cc20fb61-5cc1-4102-a830-64cd4f5396ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc20fb61-5cc1-4102-a830-64cd4f5396ea
Content-Type: application/json

--- response: 403 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc20fb61-5cc1-4102-a830-64cd4f5396ea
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fc6a485f-49b0-4182-b60d-721543f34ad2","correlationId":"qa-cc20fb61-5cc1-4102-a830-64cd4f5396ea"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_fc6a485f-49b0-4182-b60d-721543f34ad2/messages
correlation: qa-5258263a-f5b7-4bac-894c-6c2550fb2618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5258263a-f5b7-4bac-894c-6c2550fb2618
Content-Type: application/json

--- response: 403 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5258263a-f5b7-4bac-894c-6c2550fb2618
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fc6a485f-49b0-4182-b60d-721543f34ad2/messages","correlationId":"qa-5258263a-f5b7-4bac-894c-6c2550fb2618"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_fc6a485f-49b0-4182-b60d-721543f34ad2/messages
correlation: qa-2829bbd5-c0e2-46a8-9941-0eeb29b74fec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2829bbd5-c0e2-46a8-9941-0eeb29b74fec
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2829bbd5-c0e2-46a8-9941-0eeb29b74fec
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fc6a485f-49b0-4182-b60d-721543f34ad2/messages","correlationId":"qa-2829bbd5-c0e2-46a8-9941-0eeb29b74fec"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d7306c6-6e3e-4237-9c92-40ac194f2d28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d7306c6-6e3e-4237-9c92-40ac194f2d28
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d7306c6-6e3e-4237-9c92-40ac194f2d28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-5d406963-9a7b-4361-a39a-9610d18fea36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d406963-9a7b-4361-a39a-9610d18fea36
Content-Type: application/json

--- request body ---
{"handle":"qa-d87384629f34","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d406963-9a7b-4361-a39a-9610d18fea36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5d406963-9a7b-4361-a39a-9610d18fea36"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-22e5e969-d059-43c9-a8b9-0bd87b46037a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22e5e969-d059-43c9-a8b9-0bd87b46037a
Content-Type: application/json

--- request body ---
{"handle":"qa-3afe4bfcd891","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-22e5e969-d059-43c9-a8b9-0bd87b46037a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04329876-3858-410b-a4eb-b5eeb94002fb"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8339bf3-2c43-4c34-9852-cb7f64f6b80e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8339bf3-2c43-4c34-9852-cb7f64f6b80e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8339bf3-2c43-4c34-9852-cb7f64f6b80e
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-8ea153e5-0439-4c25-8d6d-b3f781ab830c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ea153e5-0439-4c25-8d6d-b3f781ab830c
Content-Type: application/json

--- request body ---
{"handle":"qa-3afe4bfcd891","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ea153e5-0439-4c25-8d6d-b3f781ab830c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ea153e5-0439-4c25-8d6d-b3f781ab830c"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24e7158a-f23c-4f20-ae7f-ebfab30e12de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24e7158a-f23c-4f20-ae7f-ebfab30e12de
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24e7158a-f23c-4f20-ae7f-ebfab30e12de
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-b7ac2a6d-457b-4bf4-9eb6-e8dd2638dfdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7ac2a6d-457b-4bf4-9eb6-e8dd2638dfdf
Content-Type: application/json

--- request body ---
{"handle":"qa-7211594ef285","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7ac2a6d-457b-4bf4-9eb6-e8dd2638dfdf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b7ac2a6d-457b-4bf4-9eb6-e8dd2638dfdf"}
```
