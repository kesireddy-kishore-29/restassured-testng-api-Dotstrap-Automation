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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-edbf3fcc-fbea-440c-9228-680333b79b36` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-4ca48f77-876f-4cad-95d2-e00a54b33df2` |
| 3 | `POST /v1/accounts` | 201 | 33 | `qa-21de66d6-f75a-4eea-80d4-a5cfd3e51295` |
| 4 | `POST /v1/auth/token` | 200 | 46 | `qa-b3f7d2f9-f5a3-45aa-a3d6-861a288c6186` |
| 5 | `POST /v1/conversations` | 201 | 27 | `qa-6053cb1e-8ec0-4565-962d-be81c1ffc505` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-312799d2-30f4-4379-8de7-6d931df04ea5` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 12 | `qa-f7cd43e1-d35d-42dd-a47b-203536357f2a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-76fbecc3-9b46-427c-a9a3-f293ce664c41` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-50eea187-3ec3-4545-8f2c-0b452b08fcaf` |
| 10 | `POST /v1/auth/token` | 200 | 18 | `qa-8f36cc43-ab28-4e1d-9953-af170a3f3f56` |
| 11 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-efa14ce0-2b3c-41bb-a3d2-c8907ab6173e` |
| 12 | `POST /v1/auth/token` | 401 | 13 | `qa-b4da4b73-270e-4f43-8bb0-aae43908433b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-60ab7ef9-0060-4139-b7f7-c292fa376f23` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-cd3cc635-7e57-412f-bdb4-5f0bf2a3a7ec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-edbf3fcc-fbea-440c-9228-680333b79b36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edbf3fcc-fbea-440c-9228-680333b79b36
Content-Type: application/json

--- request body ---
{"handle":"qa-1c05e3c8bde3","displayName":"QA 1c05e3c8bde3","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-edbf3fcc-fbea-440c-9228-680333b79b36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 7
Location: /v1/accounts/qa-1c05e3c8bde3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d97dfc2f-4914-4bae-b951-78727cf16e7c","handle":"qa-1c05e3c8bde3","displayName":"QA 1c05e3c8bde3","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.656809399Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4ca48f77-876f-4cad-95d2-e00a54b33df2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ca48f77-876f-4cad-95d2-e00a54b33df2
Content-Type: application/json

--- request body ---
{"handle":"qa-744daccbc390","displayName":"QA 744daccbc390","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ca48f77-876f-4cad-95d2-e00a54b33df2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 7
Location: /v1/accounts/qa-744daccbc390
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5255821d-e583-4d7d-9602-dde1cf77f967","handle":"qa-744daccbc390","displayName":"QA 744daccbc390","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.738312826Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-21de66d6-f75a-4eea-80d4-a5cfd3e51295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21de66d6-f75a-4eea-80d4-a5cfd3e51295
Content-Type: application/json

--- request body ---
{"handle":"qa-7f3d91351821","displayName":"QA 7f3d91351821","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-21de66d6-f75a-4eea-80d4-a5cfd3e51295
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 7
Location: /v1/accounts/qa-7f3d91351821
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f86b1e23-7573-49b2-a972-aa870fd0573b","handle":"qa-7f3d91351821","displayName":"QA 7f3d91351821","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.773211320Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b3f7d2f9-f5a3-45aa-a3d6-861a288c6186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3f7d2f9-f5a3-45aa-a3d6-861a288c6186
Content-Type: application/json

--- request body ---
{"handle":"qa-1c05e3c8bde3","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3f7d2f9-f5a3-45aa-a3d6-861a288c6186
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d97dfc2f-4914-4bae-b951-78727cf16e7c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-6053cb1e-8ec0-4565-962d-be81c1ffc505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6053cb1e-8ec0-4565-962d-be81c1ffc505
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-744daccbc390","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6053cb1e-8ec0-4565-962d-be81c1ffc505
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
Location: /v1/conversations/cnv_804b5a8b-3de1-4759-9524-aa6bfc6e0c2f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_804b5a8b-3de1-4759-9524-aa6bfc6e0c2f","subject":"Error contract","status":"open","region":"eu","participants":["qa-1c05e3c8bde3","qa-744daccbc390"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.875961990Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-312799d2-30f4-4379-8de7-6d931df04ea5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-312799d2-30f4-4379-8de7-6d931df04ea5
Content-Type: application/json

--- request body ---
{"handle":"qa-7f3d91351821","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-312799d2-30f4-4379-8de7-6d931df04ea5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f86b1e23-7573-49b2-a972-aa870fd0573b"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_804b5a8b-3de1-4759-9524-aa6bfc6e0c2f/close
correlation: qa-f7cd43e1-d35d-42dd-a47b-203536357f2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7cd43e1-d35d-42dd-a47b-203536357f2a
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f7cd43e1-d35d-42dd-a47b-203536357f2a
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_804b5a8b-3de1-4759-9524-aa6bfc6e0c2f/close","correlationId":"qa-f7cd43e1-d35d-42dd-a47b-203536357f2a"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-76fbecc3-9b46-427c-a9a3-f293ce664c41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76fbecc3-9b46-427c-a9a3-f293ce664c41
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-76fbecc3-9b46-427c-a9a3-f293ce664c41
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
correlation: qa-50eea187-3ec3-4545-8f2c-0b452b08fcaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50eea187-3ec3-4545-8f2c-0b452b08fcaf
Content-Type: application/json

--- request body ---
{"handle":"qa-7f3d91351821","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50eea187-3ec3-4545-8f2c-0b452b08fcaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-50eea187-3ec3-4545-8f2c-0b452b08fcaf"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8f36cc43-ab28-4e1d-9953-af170a3f3f56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f36cc43-ab28-4e1d-9953-af170a3f3f56
Content-Type: application/json

--- request body ---
{"handle":"qa-744daccbc390","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f36cc43-ab28-4e1d-9953-af170a3f3f56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5255821d-e583-4d7d-9602-dde1cf77f967"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-efa14ce0-2b3c-41bb-a3d2-c8907ab6173e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efa14ce0-2b3c-41bb-a3d2-c8907ab6173e
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-efa14ce0-2b3c-41bb-a3d2-c8907ab6173e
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
correlation: qa-b4da4b73-270e-4f43-8bb0-aae43908433b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4da4b73-270e-4f43-8bb0-aae43908433b
Content-Type: application/json

--- request body ---
{"handle":"qa-744daccbc390","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4da4b73-270e-4f43-8bb0-aae43908433b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4da4b73-270e-4f43-8bb0-aae43908433b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-60ab7ef9-0060-4139-b7f7-c292fa376f23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60ab7ef9-0060-4139-b7f7-c292fa376f23
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-60ab7ef9-0060-4139-b7f7-c292fa376f23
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
correlation: qa-cd3cc635-7e57-412f-bdb4-5f0bf2a3a7ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd3cc635-7e57-412f-bdb4-5f0bf2a3a7ec
Content-Type: application/json

--- request body ---
{"handle":"qa-1c05e3c8bde3","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd3cc635-7e57-412f-bdb4-5f0bf2a3a7ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cd3cc635-7e57-412f-bdb4-5f0bf2a3a7ec"}
```
