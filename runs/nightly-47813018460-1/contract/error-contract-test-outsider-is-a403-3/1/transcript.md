# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 63 | `qa-328ceaa5-97e6-4d51-a069-bb534e895b6c` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-14ebfa2b-3035-47cb-b07e-cca4acced0fb` |
| 3 | `POST /v1/accounts` | 201 | 33 | `qa-3e4e1c16-b28f-4f72-8ab1-80237e079cde` |
| 4 | `POST /v1/auth/token` | 200 | 46 | `qa-85657460-bb26-453b-ab68-26fa8f177048` |
| 5 | `POST /v1/conversations` | 201 | 21 | `qa-ab979447-8b39-417b-816e-c530adae3194` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-390bffe6-edf7-400d-bd72-771cab03cd32` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 14 | `qa-030055f4-f194-4844-a95f-88560ae3b93c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-10b6f3d3-bf22-41aa-a7cf-3daabefbcdd2` |
| 9 | `POST /v1/auth/token` | 401 | 34 | `qa-e6fc7a6d-1ba7-4583-89ad-10ebdcc440d6` |
| 10 | `POST /v1/auth/token` | 200 | 84 | `qa-f9b7dcdb-4472-4f27-aa77-ecef651c3e2f` |
| 11 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-d2517aa9-5564-4aa7-b171-ccc87da41817` |
| 12 | `POST /v1/auth/token` | 401 | 30 | `qa-40deee27-ca6c-45c5-b949-d1427d3b28d3` |
| 13 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-9eed573c-a98a-4e42-a0f0-0d329d21fb34` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-6b841153-3171-441f-8b01-304475612eda` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-328ceaa5-97e6-4d51-a069-bb534e895b6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-328ceaa5-97e6-4d51-a069-bb534e895b6c
Content-Type: application/json

--- request body ---
{"handle":"qa-4378f23af3a8","displayName":"QA 4378f23af3a8","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-328ceaa5-97e6-4d51-a069-bb534e895b6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Location: /v1/accounts/qa-4378f23af3a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_273d2daf-bbe9-4b96-8df1-026deafa6ef5","handle":"qa-4378f23af3a8","displayName":"QA 4378f23af3a8","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.494025248Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-14ebfa2b-3035-47cb-b07e-cca4acced0fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14ebfa2b-3035-47cb-b07e-cca4acced0fb
Content-Type: application/json

--- request body ---
{"handle":"qa-7a71dadece3c","displayName":"QA 7a71dadece3c","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-14ebfa2b-3035-47cb-b07e-cca4acced0fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Location: /v1/accounts/qa-7a71dadece3c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a889fe0-cfd1-4439-b97a-5cb036727586","handle":"qa-7a71dadece3c","displayName":"QA 7a71dadece3c","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.566481388Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3e4e1c16-b28f-4f72-8ab1-80237e079cde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e4e1c16-b28f-4f72-8ab1-80237e079cde
Content-Type: application/json

--- request body ---
{"handle":"qa-6488e4608ab9","displayName":"QA 6488e4608ab9","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e4e1c16-b28f-4f72-8ab1-80237e079cde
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
Location: /v1/accounts/qa-6488e4608ab9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_75a536bc-7b7c-44b7-97e1-02c62e24ceec","handle":"qa-6488e4608ab9","displayName":"QA 6488e4608ab9","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.616603961Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-85657460-bb26-453b-ab68-26fa8f177048

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85657460-bb26-453b-ab68-26fa8f177048
Content-Type: application/json

--- request body ---
{"handle":"qa-4378f23af3a8","password":"****"}

--- response: 200 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-85657460-bb26-453b-ab68-26fa8f177048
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_273d2daf-bbe9-4b96-8df1-026deafa6ef5"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ab979447-8b39-417b-816e-c530adae3194

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab979447-8b39-417b-816e-c530adae3194
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7a71dadece3c","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab979447-8b39-417b-816e-c530adae3194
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
Location: /v1/conversations/cnv_c3bf95c1-bca7-4760-92b3-f7b5d756ac35
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c3bf95c1-bca7-4760-92b3-f7b5d756ac35","subject":"Error contract","status":"open","region":"eu","participants":["qa-4378f23af3a8","qa-7a71dadece3c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.717361658Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-390bffe6-edf7-400d-bd72-771cab03cd32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-390bffe6-edf7-400d-bd72-771cab03cd32
Content-Type: application/json

--- request body ---
{"handle":"qa-6488e4608ab9","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-390bffe6-edf7-400d-bd72-771cab03cd32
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_75a536bc-7b7c-44b7-97e1-02c62e24ceec"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_c3bf95c1-bca7-4760-92b3-f7b5d756ac35/read
correlation: qa-030055f4-f194-4844-a95f-88560ae3b93c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-030055f4-f194-4844-a95f-88560ae3b93c
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-030055f4-f194-4844-a95f-88560ae3b93c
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c3bf95c1-bca7-4760-92b3-f7b5d756ac35/read","correlationId":"qa-030055f4-f194-4844-a95f-88560ae3b93c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10b6f3d3-bf22-41aa-a7cf-3daabefbcdd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10b6f3d3-bf22-41aa-a7cf-3daabefbcdd2
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-10b6f3d3-bf22-41aa-a7cf-3daabefbcdd2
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
correlation: qa-e6fc7a6d-1ba7-4583-89ad-10ebdcc440d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6fc7a6d-1ba7-4583-89ad-10ebdcc440d6
Content-Type: application/json

--- request body ---
{"handle":"qa-6488e4608ab9","password":"****"}

--- response: 401 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e6fc7a6d-1ba7-4583-89ad-10ebdcc440d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e6fc7a6d-1ba7-4583-89ad-10ebdcc440d6"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f9b7dcdb-4472-4f27-aa77-ecef651c3e2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9b7dcdb-4472-4f27-aa77-ecef651c3e2f
Content-Type: application/json

--- request body ---
{"handle":"qa-7a71dadece3c","password":"****"}

--- response: 200 in 84 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9b7dcdb-4472-4f27-aa77-ecef651c3e2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a889fe0-cfd1-4439-b97a-5cb036727586"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d2517aa9-5564-4aa7-b171-ccc87da41817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2517aa9-5564-4aa7-b171-ccc87da41817
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d2517aa9-5564-4aa7-b171-ccc87da41817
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
correlation: qa-40deee27-ca6c-45c5-b949-d1427d3b28d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40deee27-ca6c-45c5-b949-d1427d3b28d3
Content-Type: application/json

--- request body ---
{"handle":"qa-7a71dadece3c","password":"****"}

--- response: 401 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40deee27-ca6c-45c5-b949-d1427d3b28d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40deee27-ca6c-45c5-b949-d1427d3b28d3"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9eed573c-a98a-4e42-a0f0-0d329d21fb34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9eed573c-a98a-4e42-a0f0-0d329d21fb34
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9eed573c-a98a-4e42-a0f0-0d329d21fb34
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
correlation: qa-6b841153-3171-441f-8b01-304475612eda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b841153-3171-441f-8b01-304475612eda
Content-Type: application/json

--- request body ---
{"handle":"qa-4378f23af3a8","password":"****"}

--- response: 401 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b841153-3171-441f-8b01-304475612eda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b841153-3171-441f-8b01-304475612eda"}
```
