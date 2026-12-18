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
| 1 | `POST /v1/accounts` | 201 | 520 | `qa-470e1017-c592-4a9b-80df-37fd361e4c3c` |
| 2 | `POST /v1/accounts` | 201 | 60 | `qa-71cc696a-490e-4a62-99c5-d8d5600d8425` |
| 3 | `POST /v1/accounts` | 201 | 70 | `qa-9cefcf3a-4764-4be0-a3bf-ef03c17ad46a` |
| 4 | `POST /v1/auth/token` | 200 | 70 | `qa-36cbd2f7-17bc-45db-82d8-2af7f3305c8e` |
| 5 | `POST /v1/conversations` | 201 | 41 | `qa-a29a571c-5952-4dca-8976-b0e96de60f91` |
| 6 | `POST /v1/auth/token` | 200 | 79 | `qa-fe6ce17f-1b5c-4d71-8517-aaab94f6a430` |
| 7 | `GET /v1/conversations/{id}` | 403 | 42 | `qa-71e43645-63fc-4be2-aef1-a8b372a615f7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-cf39d7ed-3e9f-45f4-9465-4b7629c4fd49` |
| 9 | `POST /v1/auth/token` | 401 | 34 | `qa-bb1e92e0-3b38-4c14-8656-4e7d71b84060` |
| 10 | `POST /v1/auth/token` | 200 | 77 | `qa-37aee9bf-2131-4862-bc5d-1828e746300b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-fa8347a5-2f4e-4105-81f7-41baf1963940` |
| 12 | `POST /v1/auth/token` | 401 | 36 | `qa-08f26a47-1fab-4e01-85eb-b8b1943ddb17` |
| 13 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-d22fb4c3-8297-440e-ad6e-0728e148fa85` |
| 14 | `POST /v1/auth/token` | 401 | 30 | `qa-b8bdfdaa-c52c-45f5-957c-e7f436880403` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-470e1017-c592-4a9b-80df-37fd361e4c3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-470e1017-c592-4a9b-80df-37fd361e4c3c
Content-Type: application/json

--- request body ---
{"handle":"qa-6a18b829eefd","displayName":"QA 6a18b829eefd","password":"****","region":"eu"}

--- response: 201 in 520 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-470e1017-c592-4a9b-80df-37fd361e4c3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-6a18b829eefd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_187b1622-1ff2-46d3-a06d-5648c51c8050","handle":"qa-6a18b829eefd","displayName":"QA 6a18b829eefd","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.110861580Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-71cc696a-490e-4a62-99c5-d8d5600d8425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71cc696a-490e-4a62-99c5-d8d5600d8425
Content-Type: application/json

--- request body ---
{"handle":"qa-6a5190d55124","displayName":"QA 6a5190d55124","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-71cc696a-490e-4a62-99c5-d8d5600d8425
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-6a5190d55124
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a282fe1-a61b-4692-a7dc-95e4c4c314d8","handle":"qa-6a5190d55124","displayName":"QA 6a5190d55124","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.776085868Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-9cefcf3a-4764-4be0-a3bf-ef03c17ad46a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cefcf3a-4764-4be0-a3bf-ef03c17ad46a
Content-Type: application/json

--- request body ---
{"handle":"qa-27067116e60a","displayName":"QA 27067116e60a","password":"****","region":"eu"}

--- response: 201 in 70 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cefcf3a-4764-4be0-a3bf-ef03c17ad46a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Location: /v1/accounts/qa-27067116e60a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_74b17514-7257-45aa-ab83-d81cc79c09a2","handle":"qa-27067116e60a","displayName":"QA 27067116e60a","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.884802724Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-36cbd2f7-17bc-45db-82d8-2af7f3305c8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36cbd2f7-17bc-45db-82d8-2af7f3305c8e
Content-Type: application/json

--- request body ---
{"handle":"qa-6a18b829eefd","password":"****"}

--- response: 200 in 70 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-36cbd2f7-17bc-45db-82d8-2af7f3305c8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_187b1622-1ff2-46d3-a06d-5648c51c8050"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-a29a571c-5952-4dca-8976-b0e96de60f91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a29a571c-5952-4dca-8976-b0e96de60f91
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6a5190d55124","subject":"Error contract","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-a29a571c-5952-4dca-8976-b0e96de60f91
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
Location: /v1/conversations/cnv_599d4c84-d8bc-4da7-8652-98f6845fe745
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_599d4c84-d8bc-4da7-8652-98f6845fe745","subject":"Error contract","status":"open","region":"eu","participants":["qa-6a18b829eefd","qa-6a5190d55124"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.053843726Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fe6ce17f-1b5c-4d71-8517-aaab94f6a430

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe6ce17f-1b5c-4d71-8517-aaab94f6a430
Content-Type: application/json

--- request body ---
{"handle":"qa-27067116e60a","password":"****"}

--- response: 200 in 79 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe6ce17f-1b5c-4d71-8517-aaab94f6a430
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_74b17514-7257-45aa-ab83-d81cc79c09a2"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_599d4c84-d8bc-4da7-8652-98f6845fe745
correlation: qa-71e43645-63fc-4be2-aef1-a8b372a615f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71e43645-63fc-4be2-aef1-a8b372a615f7
Content-Type: application/json

--- response: 403 in 42 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71e43645-63fc-4be2-aef1-a8b372a615f7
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_599d4c84-d8bc-4da7-8652-98f6845fe745","correlationId":"qa-71e43645-63fc-4be2-aef1-a8b372a615f7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf39d7ed-3e9f-45f4-9465-4b7629c4fd49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf39d7ed-3e9f-45f4-9465-4b7629c4fd49
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf39d7ed-3e9f-45f4-9465-4b7629c4fd49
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
correlation: qa-bb1e92e0-3b38-4c14-8656-4e7d71b84060

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb1e92e0-3b38-4c14-8656-4e7d71b84060
Content-Type: application/json

--- request body ---
{"handle":"qa-27067116e60a","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb1e92e0-3b38-4c14-8656-4e7d71b84060
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bb1e92e0-3b38-4c14-8656-4e7d71b84060"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-37aee9bf-2131-4862-bc5d-1828e746300b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37aee9bf-2131-4862-bc5d-1828e746300b
Content-Type: application/json

--- request body ---
{"handle":"qa-6a5190d55124","password":"****"}

--- response: 200 in 77 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-37aee9bf-2131-4862-bc5d-1828e746300b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a282fe1-a61b-4692-a7dc-95e4c4c314d8"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa8347a5-2f4e-4105-81f7-41baf1963940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa8347a5-2f4e-4105-81f7-41baf1963940
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa8347a5-2f4e-4105-81f7-41baf1963940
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
correlation: qa-08f26a47-1fab-4e01-85eb-b8b1943ddb17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08f26a47-1fab-4e01-85eb-b8b1943ddb17
Content-Type: application/json

--- request body ---
{"handle":"qa-6a5190d55124","password":"****"}

--- response: 401 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08f26a47-1fab-4e01-85eb-b8b1943ddb17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-08f26a47-1fab-4e01-85eb-b8b1943ddb17"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d22fb4c3-8297-440e-ad6e-0728e148fa85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d22fb4c3-8297-440e-ad6e-0728e148fa85
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d22fb4c3-8297-440e-ad6e-0728e148fa85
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
correlation: qa-b8bdfdaa-c52c-45f5-957c-e7f436880403

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8bdfdaa-c52c-45f5-957c-e7f436880403
Content-Type: application/json

--- request body ---
{"handle":"qa-6a18b829eefd","password":"****"}

--- response: 401 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8bdfdaa-c52c-45f5-957c-e7f436880403
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8bdfdaa-c52c-45f5-957c-e7f436880403"}
```
