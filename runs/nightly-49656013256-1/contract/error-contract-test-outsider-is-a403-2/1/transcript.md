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
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-dd797594-9886-4d50-b31e-94c533f4f019` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-55b59e57-0b1d-4734-ae85-a29afbe3f31c` |
| 3 | `POST /v1/accounts` | 201 | 48 | `qa-1aaca1e1-3f30-40fe-a21c-f1df353f2f0f` |
| 4 | `POST /v1/auth/token` | 200 | 50 | `qa-be78afa2-ada5-45d7-b7d6-a3e09a46b385` |
| 5 | `POST /v1/conversations` | 201 | 27 | `qa-7b73f0db-0409-47e5-be16-3de22c0b6442` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-a6286ca0-a3f1-49f2-9bb7-87c1e6167006` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 12 | `qa-139738d5-9aca-4778-b75c-17cbfe819447` |
| 8 | `DELETE /v1/accounts/me` | 204 | 54 | `qa-cdb71908-5290-4cb9-b86e-f96827d0d32b` |
| 9 | `POST /v1/auth/token` | 401 | 38 | `qa-54682fc6-3d0a-42aa-a4b6-84074163ebce` |
| 10 | `POST /v1/auth/token` | 200 | 56 | `qa-76cf2412-3ace-4075-9358-16aab885bfff` |
| 11 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-c6e6e4ba-4276-45aa-9558-77967e702013` |
| 12 | `POST /v1/auth/token` | 401 | 37 | `qa-0f105867-77cd-4c5c-818e-7d30e3cfe00e` |
| 13 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-f70e476a-495b-4866-b048-f16f3255218f` |
| 14 | `POST /v1/auth/token` | 401 | 18 | `qa-d63b50df-4899-4622-9a33-645822eb52ea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dd797594-9886-4d50-b31e-94c533f4f019

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd797594-9886-4d50-b31e-94c533f4f019
Content-Type: application/json

--- request body ---
{"handle":"qa-a42fc2930fb1","displayName":"QA a42fc2930fb1","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd797594-9886-4d50-b31e-94c533f4f019
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-a42fc2930fb1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_21c9dab7-c825-4b27-91ac-819d2c512746","handle":"qa-a42fc2930fb1","displayName":"QA a42fc2930fb1","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.857859511Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-55b59e57-0b1d-4734-ae85-a29afbe3f31c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55b59e57-0b1d-4734-ae85-a29afbe3f31c
Content-Type: application/json

--- request body ---
{"handle":"qa-fd61da7d8045","displayName":"QA fd61da7d8045","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-55b59e57-0b1d-4734-ae85-a29afbe3f31c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Location: /v1/accounts/qa-fd61da7d8045
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ceae11d0-471c-461e-b1ee-e801b4486b47","handle":"qa-fd61da7d8045","displayName":"QA fd61da7d8045","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.920193184Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-1aaca1e1-3f30-40fe-a21c-f1df353f2f0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1aaca1e1-3f30-40fe-a21c-f1df353f2f0f
Content-Type: application/json

--- request body ---
{"handle":"qa-c59f6807f913","displayName":"QA c59f6807f913","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-1aaca1e1-3f30-40fe-a21c-f1df353f2f0f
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
Location: /v1/accounts/qa-c59f6807f913
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77b2f247-e7ec-4eaa-ac3f-e87fce35e4af","handle":"qa-c59f6807f913","displayName":"QA c59f6807f913","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.990772206Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-be78afa2-ada5-45d7-b7d6-a3e09a46b385

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be78afa2-ada5-45d7-b7d6-a3e09a46b385
Content-Type: application/json

--- request body ---
{"handle":"qa-a42fc2930fb1","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-be78afa2-ada5-45d7-b7d6-a3e09a46b385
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_21c9dab7-c825-4b27-91ac-819d2c512746"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7b73f0db-0409-47e5-be16-3de22c0b6442

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b73f0db-0409-47e5-be16-3de22c0b6442
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fd61da7d8045","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b73f0db-0409-47e5-be16-3de22c0b6442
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
Location: /v1/conversations/cnv_0ff24017-1757-49c3-8ea5-b7d447d14793
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0ff24017-1757-49c3-8ea5-b7d447d14793","subject":"Error contract","status":"open","region":"eu","participants":["qa-a42fc2930fb1","qa-fd61da7d8045"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.110514851Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a6286ca0-a3f1-49f2-9bb7-87c1e6167006

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6286ca0-a3f1-49f2-9bb7-87c1e6167006
Content-Type: application/json

--- request body ---
{"handle":"qa-c59f6807f913","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6286ca0-a3f1-49f2-9bb7-87c1e6167006
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77b2f247-e7ec-4eaa-ac3f-e87fce35e4af"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_0ff24017-1757-49c3-8ea5-b7d447d14793/messages
correlation: qa-139738d5-9aca-4778-b75c-17cbfe819447

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-139738d5-9aca-4778-b75c-17cbfe819447
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-139738d5-9aca-4778-b75c-17cbfe819447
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_0ff24017-1757-49c3-8ea5-b7d447d14793/messages","correlationId":"qa-139738d5-9aca-4778-b75c-17cbfe819447"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cdb71908-5290-4cb9-b86e-f96827d0d32b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdb71908-5290-4cb9-b86e-f96827d0d32b
Content-Type: application/json

--- response: 204 in 54 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cdb71908-5290-4cb9-b86e-f96827d0d32b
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
correlation: qa-54682fc6-3d0a-42aa-a4b6-84074163ebce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54682fc6-3d0a-42aa-a4b6-84074163ebce
Content-Type: application/json

--- request body ---
{"handle":"qa-c59f6807f913","password":"****"}

--- response: 401 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54682fc6-3d0a-42aa-a4b6-84074163ebce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-54682fc6-3d0a-42aa-a4b6-84074163ebce"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-76cf2412-3ace-4075-9358-16aab885bfff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76cf2412-3ace-4075-9358-16aab885bfff
Content-Type: application/json

--- request body ---
{"handle":"qa-fd61da7d8045","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-76cf2412-3ace-4075-9358-16aab885bfff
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceae11d0-471c-461e-b1ee-e801b4486b47"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c6e6e4ba-4276-45aa-9558-77967e702013

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6e6e4ba-4276-45aa-9558-77967e702013
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c6e6e4ba-4276-45aa-9558-77967e702013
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
correlation: qa-0f105867-77cd-4c5c-818e-7d30e3cfe00e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f105867-77cd-4c5c-818e-7d30e3cfe00e
Content-Type: application/json

--- request body ---
{"handle":"qa-fd61da7d8045","password":"****"}

--- response: 401 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f105867-77cd-4c5c-818e-7d30e3cfe00e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f105867-77cd-4c5c-818e-7d30e3cfe00e"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f70e476a-495b-4866-b048-f16f3255218f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f70e476a-495b-4866-b048-f16f3255218f
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f70e476a-495b-4866-b048-f16f3255218f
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
correlation: qa-d63b50df-4899-4622-9a33-645822eb52ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d63b50df-4899-4622-9a33-645822eb52ea
Content-Type: application/json

--- request body ---
{"handle":"qa-a42fc2930fb1","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d63b50df-4899-4622-9a33-645822eb52ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d63b50df-4899-4622-9a33-645822eb52ea"}
```
