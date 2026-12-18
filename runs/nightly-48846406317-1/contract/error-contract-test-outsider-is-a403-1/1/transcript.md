# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-f84a8c22-43b6-4894-a096-faffeb28c554` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-f3c89fcd-ab2e-4bba-9c1b-1bd91b057bb6` |
| 3 | `POST /v1/accounts` | 201 | 20 | `qa-b43bb35e-a5b6-4172-be29-0964c7da00c7` |
| 4 | `POST /v1/auth/token` | 200 | 46 | `qa-a40861bd-f3ec-4462-8d4d-b15263ea5f88` |
| 5 | `POST /v1/conversations` | 201 | 14 | `qa-dc2a90af-949e-4cf8-9cf7-9f61ca53216b` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-d6a79ca9-8acb-47e8-8b35-cc183b80d769` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 11 | `qa-b4c7a465-4ccb-4f97-a0ed-fca82074c6a0` |
| 8 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-e43e9e6e-3bf0-47d1-b859-3a72d0fd0bce` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-34c8f37e-aed5-422d-80dc-aa4ac0b22481` |
| 10 | `POST /v1/auth/token` | 200 | 28 | `qa-928a1e5e-7c4a-42e7-84a2-148b8176b82a` |
| 11 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-91ba8393-5fe8-438a-bda8-9243754742c7` |
| 12 | `POST /v1/auth/token` | 401 | 21 | `qa-7ce76b6f-5526-452f-b56c-2f3ccd9a0ad0` |
| 13 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-601eab07-853e-48e0-8377-0ba1a903024f` |
| 14 | `POST /v1/auth/token` | 401 | 46 | `qa-21d90bea-82b2-436e-84c4-6e9ac1babf84` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f84a8c22-43b6-4894-a096-faffeb28c554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f84a8c22-43b6-4894-a096-faffeb28c554
Content-Type: application/json

--- request body ---
{"handle":"qa-a046c567bce1","displayName":"QA a046c567bce1","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f84a8c22-43b6-4894-a096-faffeb28c554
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
Location: /v1/accounts/qa-a046c567bce1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d0e5dc4a-8a4e-41d1-a3ae-ba2c6c29621c","handle":"qa-a046c567bce1","displayName":"QA a046c567bce1","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.039207489Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f3c89fcd-ab2e-4bba-9c1b-1bd91b057bb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3c89fcd-ab2e-4bba-9c1b-1bd91b057bb6
Content-Type: application/json

--- request body ---
{"handle":"qa-be5f194e3b75","displayName":"QA be5f194e3b75","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3c89fcd-ab2e-4bba-9c1b-1bd91b057bb6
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
Location: /v1/accounts/qa-be5f194e3b75
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c1b92d54-9a24-4664-8b20-a19034c4e4b6","handle":"qa-be5f194e3b75","displayName":"QA be5f194e3b75","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.089829233Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-b43bb35e-a5b6-4172-be29-0964c7da00c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b43bb35e-a5b6-4172-be29-0964c7da00c7
Content-Type: application/json

--- request body ---
{"handle":"qa-3c858f025e6b","displayName":"QA 3c858f025e6b","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b43bb35e-a5b6-4172-be29-0964c7da00c7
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
Location: /v1/accounts/qa-3c858f025e6b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c6afea7-571a-42b3-87f4-017c2f7547c4","handle":"qa-3c858f025e6b","displayName":"QA 3c858f025e6b","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.122004417Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a40861bd-f3ec-4462-8d4d-b15263ea5f88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a40861bd-f3ec-4462-8d4d-b15263ea5f88
Content-Type: application/json

--- request body ---
{"handle":"qa-a046c567bce1","password":"****"}

--- response: 200 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a40861bd-f3ec-4462-8d4d-b15263ea5f88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d0e5dc4a-8a4e-41d1-a3ae-ba2c6c29621c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-dc2a90af-949e-4cf8-9cf7-9f61ca53216b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc2a90af-949e-4cf8-9cf7-9f61ca53216b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-be5f194e3b75","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc2a90af-949e-4cf8-9cf7-9f61ca53216b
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
Location: /v1/conversations/cnv_32e5274f-6a52-4c3f-bf11-3dcd21507cdf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_32e5274f-6a52-4c3f-bf11-3dcd21507cdf","subject":"Error contract","status":"open","region":"eu","participants":["qa-a046c567bce1","qa-be5f194e3b75"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.223757503Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d6a79ca9-8acb-47e8-8b35-cc183b80d769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6a79ca9-8acb-47e8-8b35-cc183b80d769
Content-Type: application/json

--- request body ---
{"handle":"qa-3c858f025e6b","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6a79ca9-8acb-47e8-8b35-cc183b80d769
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c6afea7-571a-42b3-87f4-017c2f7547c4"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_32e5274f-6a52-4c3f-bf11-3dcd21507cdf/messages
correlation: qa-b4c7a465-4ccb-4f97-a0ed-fca82074c6a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4c7a465-4ccb-4f97-a0ed-fca82074c6a0
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4c7a465-4ccb-4f97-a0ed-fca82074c6a0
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_32e5274f-6a52-4c3f-bf11-3dcd21507cdf/messages","correlationId":"qa-b4c7a465-4ccb-4f97-a0ed-fca82074c6a0"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e43e9e6e-3bf0-47d1-b859-3a72d0fd0bce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e43e9e6e-3bf0-47d1-b859-3a72d0fd0bce
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e43e9e6e-3bf0-47d1-b859-3a72d0fd0bce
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
correlation: qa-34c8f37e-aed5-422d-80dc-aa4ac0b22481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34c8f37e-aed5-422d-80dc-aa4ac0b22481
Content-Type: application/json

--- request body ---
{"handle":"qa-3c858f025e6b","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34c8f37e-aed5-422d-80dc-aa4ac0b22481
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34c8f37e-aed5-422d-80dc-aa4ac0b22481"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-928a1e5e-7c4a-42e7-84a2-148b8176b82a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-928a1e5e-7c4a-42e7-84a2-148b8176b82a
Content-Type: application/json

--- request body ---
{"handle":"qa-be5f194e3b75","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-928a1e5e-7c4a-42e7-84a2-148b8176b82a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1b92d54-9a24-4664-8b20-a19034c4e4b6"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-91ba8393-5fe8-438a-bda8-9243754742c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91ba8393-5fe8-438a-bda8-9243754742c7
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-91ba8393-5fe8-438a-bda8-9243754742c7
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
correlation: qa-7ce76b6f-5526-452f-b56c-2f3ccd9a0ad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ce76b6f-5526-452f-b56c-2f3ccd9a0ad0
Content-Type: application/json

--- request body ---
{"handle":"qa-be5f194e3b75","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ce76b6f-5526-452f-b56c-2f3ccd9a0ad0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ce76b6f-5526-452f-b56c-2f3ccd9a0ad0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-601eab07-853e-48e0-8377-0ba1a903024f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-601eab07-853e-48e0-8377-0ba1a903024f
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-601eab07-853e-48e0-8377-0ba1a903024f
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
correlation: qa-21d90bea-82b2-436e-84c4-6e9ac1babf84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21d90bea-82b2-436e-84c4-6e9ac1babf84
Content-Type: application/json

--- request body ---
{"handle":"qa-a046c567bce1","password":"****"}

--- response: 401 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21d90bea-82b2-436e-84c4-6e9ac1babf84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21d90bea-82b2-436e-84c4-6e9ac1babf84"}
```
