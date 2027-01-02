# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 517 | `qa-aa10ca92-f9da-455a-b619-048e21852582` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-21e38a8b-a5dc-4963-ba0a-f864bac9838c` |
| 3 | `POST /v1/accounts` | 201 | 24 | `qa-3696dfbc-bfa5-44a2-8d3a-e2247f573032` |
| 4 | `POST /v1/auth/token` | 200 | 65 | `qa-a2c4ab7e-bb36-48b2-93d8-89063a4fc2f1` |
| 5 | `POST /v1/conversations` | 201 | 79 | `qa-31c47748-789f-441b-bf64-7ca4f80f6b57` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-f952ee6b-f786-4b35-b05b-6411ed020827` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 18 | `qa-43177568-fede-4280-84e6-9d225c53c040` |
| 8 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-2b46ab82-b51d-41e7-8d8c-bd7973676b0a` |
| 9 | `POST /v1/auth/token` | 401 | 36 | `qa-b5e60063-e211-456e-8d4c-9ee0ea18bf7d` |
| 10 | `POST /v1/auth/token` | 200 | 42 | `qa-aceed104-b125-4482-8f3f-423a3a08fde8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-c26097a2-4c11-4379-9cac-4e159256fb87` |
| 12 | `POST /v1/auth/token` | 401 | 32 | `qa-df29455d-ac92-4886-a7c7-eec9027abe7b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-2a03c476-a1f4-445e-91bc-42bbcef5e135` |
| 14 | `POST /v1/auth/token` | 401 | 31 | `qa-95e756d5-9949-4130-9548-37504fc33d4a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aa10ca92-f9da-455a-b619-048e21852582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa10ca92-f9da-455a-b619-048e21852582
Content-Type: application/json

--- request body ---
{"handle":"qa-179d55da6112","displayName":"QA 179d55da6112","password":"****","region":"eu"}

--- response: 201 in 517 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa10ca92-f9da-455a-b619-048e21852582
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-179d55da6112
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac92890f-5e07-4010-bd9e-c75ccf321f52","handle":"qa-179d55da6112","displayName":"QA 179d55da6112","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.706618880Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-21e38a8b-a5dc-4963-ba0a-f864bac9838c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21e38a8b-a5dc-4963-ba0a-f864bac9838c
Content-Type: application/json

--- request body ---
{"handle":"qa-ae627f98eaa3","displayName":"QA ae627f98eaa3","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-21e38a8b-a5dc-4963-ba0a-f864bac9838c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-ae627f98eaa3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9f7a02b-8c17-4c99-b9c6-a4310d41d4b8","handle":"qa-ae627f98eaa3","displayName":"QA ae627f98eaa3","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.218406527Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3696dfbc-bfa5-44a2-8d3a-e2247f573032

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3696dfbc-bfa5-44a2-8d3a-e2247f573032
Content-Type: application/json

--- request body ---
{"handle":"qa-08110220fd59","displayName":"QA 08110220fd59","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3696dfbc-bfa5-44a2-8d3a-e2247f573032
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-08110220fd59
X-Served-Region: eu
Content-Length: 181

{"id":"acc_022b288a-af65-4de4-91dd-2c6b5982927a","handle":"qa-08110220fd59","displayName":"QA 08110220fd59","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.287706122Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a2c4ab7e-bb36-48b2-93d8-89063a4fc2f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2c4ab7e-bb36-48b2-93d8-89063a4fc2f1
Content-Type: application/json

--- request body ---
{"handle":"qa-179d55da6112","password":"****"}

--- response: 200 in 65 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2c4ab7e-bb36-48b2-93d8-89063a4fc2f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac92890f-5e07-4010-bd9e-c75ccf321f52"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-31c47748-789f-441b-bf64-7ca4f80f6b57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31c47748-789f-441b-bf64-7ca4f80f6b57
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ae627f98eaa3","subject":"Error contract","message":"Hi"}

--- response: 201 in 79 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-31c47748-789f-441b-bf64-7ca4f80f6b57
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
Location: /v1/conversations/cnv_005f62e3-685b-4a8b-a6c8-a1360fd1982b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_005f62e3-685b-4a8b-a6c8-a1360fd1982b","subject":"Error contract","status":"open","region":"eu","participants":["qa-179d55da6112","qa-ae627f98eaa3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.471828161Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f952ee6b-f786-4b35-b05b-6411ed020827

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f952ee6b-f786-4b35-b05b-6411ed020827
Content-Type: application/json

--- request body ---
{"handle":"qa-08110220fd59","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f952ee6b-f786-4b35-b05b-6411ed020827
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_022b288a-af65-4de4-91dd-2c6b5982927a"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_005f62e3-685b-4a8b-a6c8-a1360fd1982b/messages
correlation: qa-43177568-fede-4280-84e6-9d225c53c040

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43177568-fede-4280-84e6-9d225c53c040
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43177568-fede-4280-84e6-9d225c53c040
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_005f62e3-685b-4a8b-a6c8-a1360fd1982b/messages","correlationId":"qa-43177568-fede-4280-84e6-9d225c53c040"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b46ab82-b51d-41e7-8d8c-bd7973676b0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b46ab82-b51d-41e7-8d8c-bd7973676b0a
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b46ab82-b51d-41e7-8d8c-bd7973676b0a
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
correlation: qa-b5e60063-e211-456e-8d4c-9ee0ea18bf7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5e60063-e211-456e-8d4c-9ee0ea18bf7d
Content-Type: application/json

--- request body ---
{"handle":"qa-08110220fd59","password":"****"}

--- response: 401 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5e60063-e211-456e-8d4c-9ee0ea18bf7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5e60063-e211-456e-8d4c-9ee0ea18bf7d"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-aceed104-b125-4482-8f3f-423a3a08fde8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aceed104-b125-4482-8f3f-423a3a08fde8
Content-Type: application/json

--- request body ---
{"handle":"qa-ae627f98eaa3","password":"****"}

--- response: 200 in 42 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-aceed104-b125-4482-8f3f-423a3a08fde8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9f7a02b-8c17-4c99-b9c6-a4310d41d4b8"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c26097a2-4c11-4379-9cac-4e159256fb87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c26097a2-4c11-4379-9cac-4e159256fb87
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c26097a2-4c11-4379-9cac-4e159256fb87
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
correlation: qa-df29455d-ac92-4886-a7c7-eec9027abe7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df29455d-ac92-4886-a7c7-eec9027abe7b
Content-Type: application/json

--- request body ---
{"handle":"qa-ae627f98eaa3","password":"****"}

--- response: 401 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df29455d-ac92-4886-a7c7-eec9027abe7b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df29455d-ac92-4886-a7c7-eec9027abe7b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2a03c476-a1f4-445e-91bc-42bbcef5e135

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a03c476-a1f4-445e-91bc-42bbcef5e135
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2a03c476-a1f4-445e-91bc-42bbcef5e135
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
correlation: qa-95e756d5-9949-4130-9548-37504fc33d4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95e756d5-9949-4130-9548-37504fc33d4a
Content-Type: application/json

--- request body ---
{"handle":"qa-179d55da6112","password":"****"}

--- response: 401 in 31 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95e756d5-9949-4130-9548-37504fc33d4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-95e756d5-9949-4130-9548-37504fc33d4a"}
```
