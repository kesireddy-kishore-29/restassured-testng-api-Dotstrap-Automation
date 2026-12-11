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
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-bf6f57b4-7c59-4d6d-9bbe-a742e6d0ac58` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-33067a40-0184-47c3-9240-7257b60d8792` |
| 3 | `POST /v1/accounts` | 201 | 18 | `qa-6dae3a20-dc71-43ff-8d92-7dcabd25e351` |
| 4 | `POST /v1/auth/token` | 200 | 50 | `qa-f41a36b3-ce69-474d-a0fc-323294a1aef0` |
| 5 | `POST /v1/conversations` | 201 | 21 | `qa-e303a277-df36-477e-9eb5-a795db95b920` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-11563f45-ff4c-4afe-b16c-331a60b31015` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 11 | `qa-4366c586-bb0e-4500-b2e5-cb6375d17a4a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-97c0b702-f4e6-44b9-a317-98f4ffb4f89b` |
| 9 | `POST /v1/auth/token` | 401 | 79 | `qa-c0e2fa05-d55b-4c41-b6c7-023d39c07164` |
| 10 | `POST /v1/auth/token` | 200 | 40 | `qa-1cc938d3-260f-470e-9b15-aff5372457f5` |
| 11 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-b698f268-15d7-4e4b-86cf-06bfcf024b8c` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-9be0ec09-4617-4aae-a568-adc4c8889ec4` |
| 13 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-b4105354-f416-466d-a539-29261410aad6` |
| 14 | `POST /v1/auth/token` | 401 | 28 | `qa-f90e3adb-6cc8-46d6-a8a2-dc6a6b24646d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bf6f57b4-7c59-4d6d-9bbe-a742e6d0ac58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf6f57b4-7c59-4d6d-9bbe-a742e6d0ac58
Content-Type: application/json

--- request body ---
{"handle":"qa-7c41a02550b4","displayName":"QA 7c41a02550b4","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf6f57b4-7c59-4d6d-9bbe-a742e6d0ac58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Location: /v1/accounts/qa-7c41a02550b4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e30b1d57-ceac-4943-8df2-fc4ffdad2b51","handle":"qa-7c41a02550b4","displayName":"QA 7c41a02550b4","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.045800451Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-33067a40-0184-47c3-9240-7257b60d8792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33067a40-0184-47c3-9240-7257b60d8792
Content-Type: application/json

--- request body ---
{"handle":"qa-7d48787db8d1","displayName":"QA 7d48787db8d1","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-33067a40-0184-47c3-9240-7257b60d8792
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
Location: /v1/accounts/qa-7d48787db8d1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_75ffcc16-8012-42fc-bddd-e3003bcccf50","handle":"qa-7d48787db8d1","displayName":"QA 7d48787db8d1","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.095465622Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-6dae3a20-dc71-43ff-8d92-7dcabd25e351

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dae3a20-dc71-43ff-8d92-7dcabd25e351
Content-Type: application/json

--- request body ---
{"handle":"qa-a0765f74571f","displayName":"QA a0765f74571f","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6dae3a20-dc71-43ff-8d92-7dcabd25e351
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
Location: /v1/accounts/qa-a0765f74571f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cefa5243-da5f-4801-a3e3-a2ad18e384e0","handle":"qa-a0765f74571f","displayName":"QA a0765f74571f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.141335020Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f41a36b3-ce69-474d-a0fc-323294a1aef0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f41a36b3-ce69-474d-a0fc-323294a1aef0
Content-Type: application/json

--- request body ---
{"handle":"qa-7c41a02550b4","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f41a36b3-ce69-474d-a0fc-323294a1aef0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e30b1d57-ceac-4943-8df2-fc4ffdad2b51"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e303a277-df36-477e-9eb5-a795db95b920

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e303a277-df36-477e-9eb5-a795db95b920
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7d48787db8d1","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e303a277-df36-477e-9eb5-a795db95b920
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
Location: /v1/conversations/cnv_de1b4862-9559-4df0-9d2c-961068eaad08
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_de1b4862-9559-4df0-9d2c-961068eaad08","subject":"Error contract","status":"open","region":"eu","participants":["qa-7c41a02550b4","qa-7d48787db8d1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.235373950Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-11563f45-ff4c-4afe-b16c-331a60b31015

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11563f45-ff4c-4afe-b16c-331a60b31015
Content-Type: application/json

--- request body ---
{"handle":"qa-a0765f74571f","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-11563f45-ff4c-4afe-b16c-331a60b31015
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cefa5243-da5f-4801-a3e3-a2ad18e384e0"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_de1b4862-9559-4df0-9d2c-961068eaad08/messages
correlation: qa-4366c586-bb0e-4500-b2e5-cb6375d17a4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4366c586-bb0e-4500-b2e5-cb6375d17a4a
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4366c586-bb0e-4500-b2e5-cb6375d17a4a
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_de1b4862-9559-4df0-9d2c-961068eaad08/messages","correlationId":"qa-4366c586-bb0e-4500-b2e5-cb6375d17a4a"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97c0b702-f4e6-44b9-a317-98f4ffb4f89b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c0b702-f4e6-44b9-a317-98f4ffb4f89b
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97c0b702-f4e6-44b9-a317-98f4ffb4f89b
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
correlation: qa-c0e2fa05-d55b-4c41-b6c7-023d39c07164

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0e2fa05-d55b-4c41-b6c7-023d39c07164
Content-Type: application/json

--- request body ---
{"handle":"qa-a0765f74571f","password":"****"}

--- response: 401 in 79 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0e2fa05-d55b-4c41-b6c7-023d39c07164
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0e2fa05-d55b-4c41-b6c7-023d39c07164"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1cc938d3-260f-470e-9b15-aff5372457f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cc938d3-260f-470e-9b15-aff5372457f5
Content-Type: application/json

--- request body ---
{"handle":"qa-7d48787db8d1","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cc938d3-260f-470e-9b15-aff5372457f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_75ffcc16-8012-42fc-bddd-e3003bcccf50"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b698f268-15d7-4e4b-86cf-06bfcf024b8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b698f268-15d7-4e4b-86cf-06bfcf024b8c
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b698f268-15d7-4e4b-86cf-06bfcf024b8c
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
correlation: qa-9be0ec09-4617-4aae-a568-adc4c8889ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be0ec09-4617-4aae-a568-adc4c8889ec4
Content-Type: application/json

--- request body ---
{"handle":"qa-7d48787db8d1","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9be0ec09-4617-4aae-a568-adc4c8889ec4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9be0ec09-4617-4aae-a568-adc4c8889ec4"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4105354-f416-466d-a539-29261410aad6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4105354-f416-466d-a539-29261410aad6
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4105354-f416-466d-a539-29261410aad6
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
correlation: qa-f90e3adb-6cc8-46d6-a8a2-dc6a6b24646d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f90e3adb-6cc8-46d6-a8a2-dc6a6b24646d
Content-Type: application/json

--- request body ---
{"handle":"qa-7c41a02550b4","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f90e3adb-6cc8-46d6-a8a2-dc6a6b24646d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f90e3adb-6cc8-46d6-a8a2-dc6a6b24646d"}
```
