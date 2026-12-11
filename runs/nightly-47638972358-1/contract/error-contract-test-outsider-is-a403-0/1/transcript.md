# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-c68a4705-c5cc-42ea-912a-7159595e61bc` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-ec30731d-9123-4175-8710-4ae2299827ea` |
| 3 | `POST /v1/accounts` | 201 | 16 | `qa-3ab96c65-8e29-448d-8934-c3745d0f3035` |
| 4 | `POST /v1/auth/token` | 200 | 14 | `qa-d5a01c3b-15fb-43b0-968a-8a9725ef3a04` |
| 5 | `POST /v1/conversations` | 201 | 26 | `qa-8ee03f7f-42c1-48f5-b878-61d72c363394` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-283df6e3-be03-4307-8046-bdcf9c7d1f83` |
| 7 | `GET /v1/conversations/{id}` | 403 | 11 | `qa-7aeca4ac-3430-4705-a4e3-b1769ccd517d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-469b0ba9-7e4c-4ef9-8c63-6cfc5988c2ab` |
| 9 | `POST /v1/auth/token` | 401 | 26 | `qa-6ed8fff2-4923-4757-95c3-83810b8eb89b` |
| 10 | `POST /v1/auth/token` | 200 | 37 | `qa-a34d520a-bec3-410b-b1c0-b41eaca1beba` |
| 11 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-7c1775cd-811b-488d-ac93-5fd655f7ba07` |
| 12 | `POST /v1/auth/token` | 401 | 23 | `qa-b7a3255c-e703-4edf-9b28-132c71571655` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-495c936a-ae2e-419e-b805-1941eab0c9ac` |
| 14 | `POST /v1/auth/token` | 401 | 28 | `qa-810d20b3-72c6-48f9-94f8-cafc7b0a565d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c68a4705-c5cc-42ea-912a-7159595e61bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c68a4705-c5cc-42ea-912a-7159595e61bc
Content-Type: application/json

--- request body ---
{"handle":"qa-8fa9aecb9027","displayName":"QA 8fa9aecb9027","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c68a4705-c5cc-42ea-912a-7159595e61bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Location: /v1/accounts/qa-8fa9aecb9027
X-Served-Region: eu
Content-Length: 181

{"id":"acc_608afad6-bcf7-4e0d-bcdf-1a357b0a2fae","handle":"qa-8fa9aecb9027","displayName":"QA 8fa9aecb9027","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.158879409Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ec30731d-9123-4175-8710-4ae2299827ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec30731d-9123-4175-8710-4ae2299827ea
Content-Type: application/json

--- request body ---
{"handle":"qa-affd00ffd2d2","displayName":"QA affd00ffd2d2","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec30731d-9123-4175-8710-4ae2299827ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Location: /v1/accounts/qa-affd00ffd2d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_27b50e94-056f-4ed3-8507-b5f97d554507","handle":"qa-affd00ffd2d2","displayName":"QA affd00ffd2d2","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.178759303Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3ab96c65-8e29-448d-8934-c3745d0f3035

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ab96c65-8e29-448d-8934-c3745d0f3035
Content-Type: application/json

--- request body ---
{"handle":"qa-8fb68ae8a9fb","displayName":"QA 8fb68ae8a9fb","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ab96c65-8e29-448d-8934-c3745d0f3035
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Location: /v1/accounts/qa-8fb68ae8a9fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2f775307-57d8-4647-9b06-3c3a10946a89","handle":"qa-8fb68ae8a9fb","displayName":"QA 8fb68ae8a9fb","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.213875778Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d5a01c3b-15fb-43b0-968a-8a9725ef3a04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5a01c3b-15fb-43b0-968a-8a9725ef3a04
Content-Type: application/json

--- request body ---
{"handle":"qa-8fa9aecb9027","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5a01c3b-15fb-43b0-968a-8a9725ef3a04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_608afad6-bcf7-4e0d-bcdf-1a357b0a2fae"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-8ee03f7f-42c1-48f5-b878-61d72c363394

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ee03f7f-42c1-48f5-b878-61d72c363394
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-affd00ffd2d2","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ee03f7f-42c1-48f5-b878-61d72c363394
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
Location: /v1/conversations/cnv_7fc275fc-bd5e-4ba7-b3a4-113396df34f4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7fc275fc-bd5e-4ba7-b3a4-113396df34f4","subject":"Error contract","status":"open","region":"eu","participants":["qa-8fa9aecb9027","qa-affd00ffd2d2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.272218958Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-283df6e3-be03-4307-8046-bdcf9c7d1f83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-283df6e3-be03-4307-8046-bdcf9c7d1f83
Content-Type: application/json

--- request body ---
{"handle":"qa-8fb68ae8a9fb","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-283df6e3-be03-4307-8046-bdcf9c7d1f83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2f775307-57d8-4647-9b06-3c3a10946a89"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_7fc275fc-bd5e-4ba7-b3a4-113396df34f4
correlation: qa-7aeca4ac-3430-4705-a4e3-b1769ccd517d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aeca4ac-3430-4705-a4e3-b1769ccd517d
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7aeca4ac-3430-4705-a4e3-b1769ccd517d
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_7fc275fc-bd5e-4ba7-b3a4-113396df34f4","correlationId":"qa-7aeca4ac-3430-4705-a4e3-b1769ccd517d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-469b0ba9-7e4c-4ef9-8c63-6cfc5988c2ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-469b0ba9-7e4c-4ef9-8c63-6cfc5988c2ab
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-469b0ba9-7e4c-4ef9-8c63-6cfc5988c2ab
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
correlation: qa-6ed8fff2-4923-4757-95c3-83810b8eb89b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ed8fff2-4923-4757-95c3-83810b8eb89b
Content-Type: application/json

--- request body ---
{"handle":"qa-8fb68ae8a9fb","password":"****"}

--- response: 401 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ed8fff2-4923-4757-95c3-83810b8eb89b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6ed8fff2-4923-4757-95c3-83810b8eb89b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a34d520a-bec3-410b-b1c0-b41eaca1beba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a34d520a-bec3-410b-b1c0-b41eaca1beba
Content-Type: application/json

--- request body ---
{"handle":"qa-affd00ffd2d2","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a34d520a-bec3-410b-b1c0-b41eaca1beba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27b50e94-056f-4ed3-8507-b5f97d554507"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7c1775cd-811b-488d-ac93-5fd655f7ba07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c1775cd-811b-488d-ac93-5fd655f7ba07
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7c1775cd-811b-488d-ac93-5fd655f7ba07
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
correlation: qa-b7a3255c-e703-4edf-9b28-132c71571655

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7a3255c-e703-4edf-9b28-132c71571655
Content-Type: application/json

--- request body ---
{"handle":"qa-affd00ffd2d2","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7a3255c-e703-4edf-9b28-132c71571655
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b7a3255c-e703-4edf-9b28-132c71571655"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-495c936a-ae2e-419e-b805-1941eab0c9ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-495c936a-ae2e-419e-b805-1941eab0c9ac
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-495c936a-ae2e-419e-b805-1941eab0c9ac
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-810d20b3-72c6-48f9-94f8-cafc7b0a565d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-810d20b3-72c6-48f9-94f8-cafc7b0a565d
Content-Type: application/json

--- request body ---
{"handle":"qa-8fa9aecb9027","password":"****"}

--- response: 401 in 28 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-810d20b3-72c6-48f9-94f8-cafc7b0a565d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-810d20b3-72c6-48f9-94f8-cafc7b0a565d"}
```
