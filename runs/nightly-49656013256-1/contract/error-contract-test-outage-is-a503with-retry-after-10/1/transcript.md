# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-7d338ec9-21d4-4a94-b514-5af147b0a7e2` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-8ce697c8-f92f-4d2b-adf6-def23ecf1d6a` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-de5545e1-1203-4933-b882-6c5918db7114` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-ba356164-d5cd-49a8-b1ef-5dc47baf8b5d` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 20 | `qa-55121940-c276-4503-83f4-fda56f947819` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-630f3bb9-3e0c-4b2e-9787-59acc457cafe` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-8ffe1616-d9cb-48b2-8a6c-29650cd654e2` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-666396e8-52e6-4e5b-a1c4-70452986fc82` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-1cd109c8-bdcd-46f9-8ef3-8752bf5d82a5` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-91fdfef1-388e-418e-9873-e9c9a35dd7a5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7d338ec9-21d4-4a94-b514-5af147b0a7e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d338ec9-21d4-4a94-b514-5af147b0a7e2
Content-Type: application/json

--- request body ---
{"handle":"qa-1f4a8bbc1e26","displayName":"QA 1f4a8bbc1e26","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d338ec9-21d4-4a94-b514-5af147b0a7e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Location: /v1/accounts/qa-1f4a8bbc1e26
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ab3549a-47a5-4e2d-93f0-f61b97e50794","handle":"qa-1f4a8bbc1e26","displayName":"QA 1f4a8bbc1e26","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.090690738Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8ce697c8-f92f-4d2b-adf6-def23ecf1d6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ce697c8-f92f-4d2b-adf6-def23ecf1d6a
Content-Type: application/json

--- request body ---
{"handle":"qa-589ac4dbe352","displayName":"QA 589ac4dbe352","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ce697c8-f92f-4d2b-adf6-def23ecf1d6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Location: /v1/accounts/qa-589ac4dbe352
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b120262-bff9-43b0-8d8f-9baded3b5033","handle":"qa-589ac4dbe352","displayName":"QA 589ac4dbe352","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.151768005Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-de5545e1-1203-4933-b882-6c5918db7114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de5545e1-1203-4933-b882-6c5918db7114
Content-Type: application/json

--- request body ---
{"handle":"qa-1f4a8bbc1e26","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-de5545e1-1203-4933-b882-6c5918db7114
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ab3549a-47a5-4e2d-93f0-f61b97e50794"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ba356164-d5cd-49a8-b1ef-5dc47baf8b5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba356164-d5cd-49a8-b1ef-5dc47baf8b5d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-589ac4dbe352","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba356164-d5cd-49a8-b1ef-5dc47baf8b5d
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
Location: /v1/conversations/cnv_3bc2fdce-6c66-4b2a-ab37-f6874c125c15
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3bc2fdce-6c66-4b2a-ab37-f6874c125c15","subject":"Error contract","status":"open","region":"eu","participants":["qa-1f4a8bbc1e26","qa-589ac4dbe352"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.226558263Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_3bc2fdce-6c66-4b2a-ab37-f6874c125c15/messages
correlation: qa-55121940-c276-4503-83f4-fda56f947819

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 04398718-2a04-488b-8899-b3c147ace860
X-Correlation-Id: qa-55121940-c276-4503-83f4-fda56f947819
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55121940-c276-4503-83f4-fda56f947819
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_3bc2fdce-6c66-4b2a-ab37-f6874c125c15/messages","correlationId":"qa-55121940-c276-4503-83f4-fda56f947819"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-630f3bb9-3e0c-4b2e-9787-59acc457cafe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-630f3bb9-3e0c-4b2e-9787-59acc457cafe
Content-Type: application/json

--- request body ---
{"handle":"qa-589ac4dbe352","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-630f3bb9-3e0c-4b2e-9787-59acc457cafe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b120262-bff9-43b0-8d8f-9baded3b5033"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ffe1616-d9cb-48b2-8a6c-29650cd654e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ffe1616-d9cb-48b2-8a6c-29650cd654e2
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ffe1616-d9cb-48b2-8a6c-29650cd654e2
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
correlation: qa-666396e8-52e6-4e5b-a1c4-70452986fc82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-666396e8-52e6-4e5b-a1c4-70452986fc82
Content-Type: application/json

--- request body ---
{"handle":"qa-589ac4dbe352","password":"****"}

--- response: 401 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-666396e8-52e6-4e5b-a1c4-70452986fc82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-666396e8-52e6-4e5b-a1c4-70452986fc82"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1cd109c8-bdcd-46f9-8ef3-8752bf5d82a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cd109c8-bdcd-46f9-8ef3-8752bf5d82a5
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1cd109c8-bdcd-46f9-8ef3-8752bf5d82a5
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
correlation: qa-91fdfef1-388e-418e-9873-e9c9a35dd7a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91fdfef1-388e-418e-9873-e9c9a35dd7a5
Content-Type: application/json

--- request body ---
{"handle":"qa-1f4a8bbc1e26","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91fdfef1-388e-418e-9873-e9c9a35dd7a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91fdfef1-388e-418e-9873-e9c9a35dd7a5"}
```
