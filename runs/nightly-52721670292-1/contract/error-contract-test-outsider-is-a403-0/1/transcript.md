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
| 1 | `POST /v1/accounts` | 201 | 406 | `qa-6882514d-8415-449d-b2b1-7aea2255d79b` |
| 2 | `POST /v1/accounts` | 201 | 80 | `qa-ab04b4b2-71bc-4a76-ab1b-44acbfb33974` |
| 3 | `POST /v1/accounts` | 201 | 60 | `qa-a58224f6-4c62-4310-a64b-eb4d660f168e` |
| 4 | `POST /v1/auth/token` | 200 | 21 | `qa-a1adf787-72b3-4a4f-a144-dc071ea99710` |
| 5 | `POST /v1/conversations` | 201 | 52 | `qa-4d19c752-d236-49af-842d-1409f5df4b8a` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-f4960e86-d52d-43de-b0c0-f58cce8f16b2` |
| 7 | `GET /v1/conversations/{id}` | 403 | 13 | `qa-0748bc53-0140-4565-99ce-f2de559c7037` |
| 8 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-cb7d9651-9140-4023-8b89-7b953ddfda09` |
| 9 | `POST /v1/auth/token` | 401 | 27 | `qa-3749b2a9-941b-457e-86fe-fccb2555b546` |
| 10 | `POST /v1/auth/token` | 200 | 27 | `qa-47a77798-2bfd-4735-859a-7090c0ef7744` |
| 11 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-ae17cdc3-60c7-44dd-b19f-b86c2d50bd98` |
| 12 | `POST /v1/auth/token` | 401 | 38 | `qa-f8fd5ece-ab5c-4242-b003-5d63bcbf3129` |
| 13 | `DELETE /v1/accounts/me` | 204 | 77 | `qa-6ec44625-05e3-4e6b-852c-e64657676efa` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-9b95b04b-90c8-477f-a180-1146ece962d4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6882514d-8415-449d-b2b1-7aea2255d79b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6882514d-8415-449d-b2b1-7aea2255d79b
Content-Type: application/json

--- request body ---
{"handle":"qa-30f21fac016a","displayName":"QA 30f21fac016a","password":"****","region":"eu"}

--- response: 201 in 406 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6882514d-8415-449d-b2b1-7aea2255d79b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-30f21fac016a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d0a635bf-9c45-49a7-a4a6-2e88d9514dc3","handle":"qa-30f21fac016a","displayName":"QA 30f21fac016a","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.376073986Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ab04b4b2-71bc-4a76-ab1b-44acbfb33974

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab04b4b2-71bc-4a76-ab1b-44acbfb33974
Content-Type: application/json

--- request body ---
{"handle":"qa-7ed4ab1a0aae","displayName":"QA 7ed4ab1a0aae","password":"****","region":"eu"}

--- response: 201 in 80 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab04b4b2-71bc-4a76-ab1b-44acbfb33974
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-7ed4ab1a0aae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cff58db7-92a3-4d96-81d8-a0fe18aa92fd","handle":"qa-7ed4ab1a0aae","displayName":"QA 7ed4ab1a0aae","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.826618939Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-a58224f6-4c62-4310-a64b-eb4d660f168e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a58224f6-4c62-4310-a64b-eb4d660f168e
Content-Type: application/json

--- request body ---
{"handle":"qa-c5624b9268e5","displayName":"QA c5624b9268e5","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a58224f6-4c62-4310-a64b-eb4d660f168e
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
Location: /v1/accounts/qa-c5624b9268e5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_330d805e-0dc9-4e32-96ea-aa2f6eb532ac","handle":"qa-c5624b9268e5","displayName":"QA c5624b9268e5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.906109923Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a1adf787-72b3-4a4f-a144-dc071ea99710

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1adf787-72b3-4a4f-a144-dc071ea99710
Content-Type: application/json

--- request body ---
{"handle":"qa-30f21fac016a","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1adf787-72b3-4a4f-a144-dc071ea99710
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d0a635bf-9c45-49a7-a4a6-2e88d9514dc3"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4d19c752-d236-49af-842d-1409f5df4b8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d19c752-d236-49af-842d-1409f5df4b8a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7ed4ab1a0aae","subject":"Error contract","message":"Hi"}

--- response: 201 in 52 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d19c752-d236-49af-842d-1409f5df4b8a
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
Location: /v1/conversations/cnv_54c2c8ba-9d45-4036-b047-56ffc199695a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_54c2c8ba-9d45-4036-b047-56ffc199695a","subject":"Error contract","status":"open","region":"eu","participants":["qa-30f21fac016a","qa-7ed4ab1a0aae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.009591918Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f4960e86-d52d-43de-b0c0-f58cce8f16b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4960e86-d52d-43de-b0c0-f58cce8f16b2
Content-Type: application/json

--- request body ---
{"handle":"qa-c5624b9268e5","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4960e86-d52d-43de-b0c0-f58cce8f16b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_330d805e-0dc9-4e32-96ea-aa2f6eb532ac"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_54c2c8ba-9d45-4036-b047-56ffc199695a
correlation: qa-0748bc53-0140-4565-99ce-f2de559c7037

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0748bc53-0140-4565-99ce-f2de559c7037
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0748bc53-0140-4565-99ce-f2de559c7037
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_54c2c8ba-9d45-4036-b047-56ffc199695a","correlationId":"qa-0748bc53-0140-4565-99ce-f2de559c7037"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb7d9651-9140-4023-8b89-7b953ddfda09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb7d9651-9140-4023-8b89-7b953ddfda09
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb7d9651-9140-4023-8b89-7b953ddfda09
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
correlation: qa-3749b2a9-941b-457e-86fe-fccb2555b546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3749b2a9-941b-457e-86fe-fccb2555b546
Content-Type: application/json

--- request body ---
{"handle":"qa-c5624b9268e5","password":"****"}

--- response: 401 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3749b2a9-941b-457e-86fe-fccb2555b546
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3749b2a9-941b-457e-86fe-fccb2555b546"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-47a77798-2bfd-4735-859a-7090c0ef7744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47a77798-2bfd-4735-859a-7090c0ef7744
Content-Type: application/json

--- request body ---
{"handle":"qa-7ed4ab1a0aae","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-47a77798-2bfd-4735-859a-7090c0ef7744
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cff58db7-92a3-4d96-81d8-a0fe18aa92fd"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ae17cdc3-60c7-44dd-b19f-b86c2d50bd98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae17cdc3-60c7-44dd-b19f-b86c2d50bd98
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ae17cdc3-60c7-44dd-b19f-b86c2d50bd98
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
correlation: qa-f8fd5ece-ab5c-4242-b003-5d63bcbf3129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8fd5ece-ab5c-4242-b003-5d63bcbf3129
Content-Type: application/json

--- request body ---
{"handle":"qa-7ed4ab1a0aae","password":"****"}

--- response: 401 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8fd5ece-ab5c-4242-b003-5d63bcbf3129
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8fd5ece-ab5c-4242-b003-5d63bcbf3129"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ec44625-05e3-4e6b-852c-e64657676efa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ec44625-05e3-4e6b-852c-e64657676efa
Content-Type: application/json

--- response: 204 in 77 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ec44625-05e3-4e6b-852c-e64657676efa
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
correlation: qa-9b95b04b-90c8-477f-a180-1146ece962d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b95b04b-90c8-477f-a180-1146ece962d4
Content-Type: application/json

--- request body ---
{"handle":"qa-30f21fac016a","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b95b04b-90c8-477f-a180-1146ece962d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b95b04b-90c8-477f-a180-1146ece962d4"}
```
