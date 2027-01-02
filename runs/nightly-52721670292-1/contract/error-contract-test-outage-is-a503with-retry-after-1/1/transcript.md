# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 378 | `qa-824a9e4d-8a3e-452a-84b7-a35b213df61a` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-c689a8cc-3f36-4449-891f-c8115eb12000` |
| 3 | `POST /v1/auth/token` | 200 | 70 | `qa-18467e7b-cf7c-48d3-b19f-634f4fd1e0a6` |
| 4 | `POST /v1/conversations` | 201 | 53 | `qa-6aacf739-0056-4748-8e9f-444f6d352637` |
| 5 | `POST /v1/accounts` | 503 | 27 | `qa-b6b705a6-172d-45a9-a73b-27178653ed39` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-540ed4d1-f4fc-4d87-8d89-1c9507681632` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-d2b52fd5-9257-481f-a574-35e42e79bed5` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-6672202d-9e70-4301-923f-8ff0aebdd4a7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-273f691a-3c6b-4613-9cb1-af6ad92c8c89` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-3e40a8be-e1be-4dae-9a44-fac8d099123f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-824a9e4d-8a3e-452a-84b7-a35b213df61a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-824a9e4d-8a3e-452a-84b7-a35b213df61a
Content-Type: application/json

--- request body ---
{"handle":"qa-fd030de20b4f","displayName":"QA fd030de20b4f","password":"****","region":"eu"}

--- response: 201 in 378 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-824a9e4d-8a3e-452a-84b7-a35b213df61a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-fd030de20b4f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14020416-ef03-4c87-bd68-014f4450e1d5","handle":"qa-fd030de20b4f","displayName":"QA fd030de20b4f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.390458928Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c689a8cc-3f36-4449-891f-c8115eb12000

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c689a8cc-3f36-4449-891f-c8115eb12000
Content-Type: application/json

--- request body ---
{"handle":"qa-45b53883125e","displayName":"QA 45b53883125e","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c689a8cc-3f36-4449-891f-c8115eb12000
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-45b53883125e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e8725c6-8945-4436-a341-db225a70105d","handle":"qa-45b53883125e","displayName":"QA 45b53883125e","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.791943239Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-18467e7b-cf7c-48d3-b19f-634f4fd1e0a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18467e7b-cf7c-48d3-b19f-634f4fd1e0a6
Content-Type: application/json

--- request body ---
{"handle":"qa-fd030de20b4f","password":"****"}

--- response: 200 in 70 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-18467e7b-cf7c-48d3-b19f-634f4fd1e0a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14020416-ef03-4c87-bd68-014f4450e1d5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6aacf739-0056-4748-8e9f-444f6d352637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aacf739-0056-4748-8e9f-444f6d352637
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-45b53883125e","subject":"Error contract","message":"Hi"}

--- response: 201 in 53 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6aacf739-0056-4748-8e9f-444f6d352637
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
Location: /v1/conversations/cnv_9c2a28d8-65c2-499c-bff6-d57f1b873016
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9c2a28d8-65c2-499c-bff6-d57f1b873016","subject":"Error contract","status":"open","region":"eu","participants":["qa-fd030de20b4f","qa-45b53883125e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.011901296Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-b6b705a6-172d-45a9-a73b-27178653ed39

--- request headers ---
Accept: application/json
X-Fault-Key: dbb4784c-7635-46fb-b778-d4df5a05742e
X-Fault: unavailable-once
X-Correlation-Id: qa-b6b705a6-172d-45a9-a73b-27178653ed39
Content-Type: application/json

--- request body ---
{"handle":"qa-487840f7d00d","displayName":"QA 487840f7d00d","password":"****","region":"eu"}

--- response: 503 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6b705a6-172d-45a9-a73b-27178653ed39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-b6b705a6-172d-45a9-a73b-27178653ed39"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-540ed4d1-f4fc-4d87-8d89-1c9507681632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-540ed4d1-f4fc-4d87-8d89-1c9507681632
Content-Type: application/json

--- request body ---
{"handle":"qa-45b53883125e","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-540ed4d1-f4fc-4d87-8d89-1c9507681632
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8725c6-8945-4436-a341-db225a70105d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d2b52fd5-9257-481f-a574-35e42e79bed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2b52fd5-9257-481f-a574-35e42e79bed5
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d2b52fd5-9257-481f-a574-35e42e79bed5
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-6672202d-9e70-4301-923f-8ff0aebdd4a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6672202d-9e70-4301-923f-8ff0aebdd4a7
Content-Type: application/json

--- request body ---
{"handle":"qa-45b53883125e","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6672202d-9e70-4301-923f-8ff0aebdd4a7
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6672202d-9e70-4301-923f-8ff0aebdd4a7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-273f691a-3c6b-4613-9cb1-af6ad92c8c89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-273f691a-3c6b-4613-9cb1-af6ad92c8c89
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-273f691a-3c6b-4613-9cb1-af6ad92c8c89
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-3e40a8be-e1be-4dae-9a44-fac8d099123f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e40a8be-e1be-4dae-9a44-fac8d099123f
Content-Type: application/json

--- request body ---
{"handle":"qa-fd030de20b4f","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e40a8be-e1be-4dae-9a44-fac8d099123f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3e40a8be-e1be-4dae-9a44-fac8d099123f"}
```
