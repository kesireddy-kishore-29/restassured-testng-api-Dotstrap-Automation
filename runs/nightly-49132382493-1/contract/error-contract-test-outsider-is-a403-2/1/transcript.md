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
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-5bc7da0a-bb4f-4594-8cbf-fbeab9637288` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-2b2f49d6-d3bf-4a6c-9c1d-ffe74dedaae6` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-c25d3fc8-d634-47f2-a6e6-013fbbfaa7e0` |
| 4 | `POST /v1/auth/token` | 200 | 12 | `qa-2fae3333-6cd9-4849-81a7-66f508dd022a` |
| 5 | `POST /v1/conversations` | 201 | 23 | `qa-9a48677e-89ad-4e5e-b356-1bd1b705ed8a` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-ad3c81cc-22d8-4757-84e4-0d18950aa243` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 14 | `qa-61294682-87cb-419d-b6c8-46a73bf93fda` |
| 8 | `DELETE /v1/accounts/me` | 204 | 55 | `qa-41391167-ab63-439f-9e9d-4bd57754cd78` |
| 9 | `POST /v1/auth/token` | 401 | 25 | `qa-b36f68be-3196-4ed8-a4df-1be383e9ddbe` |
| 10 | `POST /v1/auth/token` | 200 | 58 | `qa-570bfbaa-e42c-4e58-b024-3947d9d800eb` |
| 11 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-3cdb9f6e-0f56-43d6-a48c-d3acf9b8d527` |
| 12 | `POST /v1/auth/token` | 401 | 24 | `qa-3967746c-eca8-4544-b2dc-99c0bbd445a2` |
| 13 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-3758b846-1354-4192-957b-42a4c7935fd6` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-a99c1abe-66fd-4124-8aa8-7432f916ec6a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bc7da0a-bb4f-4594-8cbf-fbeab9637288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bc7da0a-bb4f-4594-8cbf-fbeab9637288
Content-Type: application/json

--- request body ---
{"handle":"qa-e3ea2310f800","displayName":"QA e3ea2310f800","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bc7da0a-bb4f-4594-8cbf-fbeab9637288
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
Location: /v1/accounts/qa-e3ea2310f800
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ca79dc1-1fdc-4688-91ca-5e7492bdf189","handle":"qa-e3ea2310f800","displayName":"QA e3ea2310f800","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.573786851Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2b2f49d6-d3bf-4a6c-9c1d-ffe74dedaae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b2f49d6-d3bf-4a6c-9c1d-ffe74dedaae6
Content-Type: application/json

--- request body ---
{"handle":"qa-9f4af2eac2c1","displayName":"QA 9f4af2eac2c1","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b2f49d6-d3bf-4a6c-9c1d-ffe74dedaae6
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
Location: /v1/accounts/qa-9f4af2eac2c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f55d8b3-533b-46a8-87dc-bd1157655607","handle":"qa-9f4af2eac2c1","displayName":"QA 9f4af2eac2c1","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.619515049Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c25d3fc8-d634-47f2-a6e6-013fbbfaa7e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c25d3fc8-d634-47f2-a6e6-013fbbfaa7e0
Content-Type: application/json

--- request body ---
{"handle":"qa-f962c0ab9203","displayName":"QA f962c0ab9203","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c25d3fc8-d634-47f2-a6e6-013fbbfaa7e0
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
Location: /v1/accounts/qa-f962c0ab9203
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6a577af-d359-4004-b334-037334b9798c","handle":"qa-f962c0ab9203","displayName":"QA f962c0ab9203","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.669186921Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-2fae3333-6cd9-4849-81a7-66f508dd022a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fae3333-6cd9-4849-81a7-66f508dd022a
Content-Type: application/json

--- request body ---
{"handle":"qa-e3ea2310f800","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fae3333-6cd9-4849-81a7-66f508dd022a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5ca79dc1-1fdc-4688-91ca-5e7492bdf189"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-9a48677e-89ad-4e5e-b356-1bd1b705ed8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a48677e-89ad-4e5e-b356-1bd1b705ed8a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9f4af2eac2c1","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a48677e-89ad-4e5e-b356-1bd1b705ed8a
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
Location: /v1/conversations/cnv_e1a9269b-1e74-4b9d-9f5c-40c8b8070da5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e1a9269b-1e74-4b9d-9f5c-40c8b8070da5","subject":"Error contract","status":"open","region":"eu","participants":["qa-e3ea2310f800","qa-9f4af2eac2c1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.717019206Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ad3c81cc-22d8-4757-84e4-0d18950aa243

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad3c81cc-22d8-4757-84e4-0d18950aa243
Content-Type: application/json

--- request body ---
{"handle":"qa-f962c0ab9203","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad3c81cc-22d8-4757-84e4-0d18950aa243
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6a577af-d359-4004-b334-037334b9798c"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_e1a9269b-1e74-4b9d-9f5c-40c8b8070da5/messages
correlation: qa-61294682-87cb-419d-b6c8-46a73bf93fda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61294682-87cb-419d-b6c8-46a73bf93fda
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-61294682-87cb-419d-b6c8-46a73bf93fda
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e1a9269b-1e74-4b9d-9f5c-40c8b8070da5/messages","correlationId":"qa-61294682-87cb-419d-b6c8-46a73bf93fda"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-41391167-ab63-439f-9e9d-4bd57754cd78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41391167-ab63-439f-9e9d-4bd57754cd78
Content-Type: application/json

--- response: 204 in 55 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-41391167-ab63-439f-9e9d-4bd57754cd78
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
correlation: qa-b36f68be-3196-4ed8-a4df-1be383e9ddbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b36f68be-3196-4ed8-a4df-1be383e9ddbe
Content-Type: application/json

--- request body ---
{"handle":"qa-f962c0ab9203","password":"****"}

--- response: 401 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b36f68be-3196-4ed8-a4df-1be383e9ddbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b36f68be-3196-4ed8-a4df-1be383e9ddbe"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-570bfbaa-e42c-4e58-b024-3947d9d800eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-570bfbaa-e42c-4e58-b024-3947d9d800eb
Content-Type: application/json

--- request body ---
{"handle":"qa-9f4af2eac2c1","password":"****"}

--- response: 200 in 58 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-570bfbaa-e42c-4e58-b024-3947d9d800eb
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f55d8b3-533b-46a8-87dc-bd1157655607"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3cdb9f6e-0f56-43d6-a48c-d3acf9b8d527

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cdb9f6e-0f56-43d6-a48c-d3acf9b8d527
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3cdb9f6e-0f56-43d6-a48c-d3acf9b8d527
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
correlation: qa-3967746c-eca8-4544-b2dc-99c0bbd445a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3967746c-eca8-4544-b2dc-99c0bbd445a2
Content-Type: application/json

--- request body ---
{"handle":"qa-9f4af2eac2c1","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3967746c-eca8-4544-b2dc-99c0bbd445a2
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3967746c-eca8-4544-b2dc-99c0bbd445a2"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3758b846-1354-4192-957b-42a4c7935fd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3758b846-1354-4192-957b-42a4c7935fd6
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3758b846-1354-4192-957b-42a4c7935fd6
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
correlation: qa-a99c1abe-66fd-4124-8aa8-7432f916ec6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a99c1abe-66fd-4124-8aa8-7432f916ec6a
Content-Type: application/json

--- request body ---
{"handle":"qa-e3ea2310f800","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a99c1abe-66fd-4124-8aa8-7432f916ec6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a99c1abe-66fd-4124-8aa8-7432f916ec6a"}
```
