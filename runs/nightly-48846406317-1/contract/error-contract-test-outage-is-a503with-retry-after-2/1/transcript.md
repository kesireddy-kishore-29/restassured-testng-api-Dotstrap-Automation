# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-ed9b171e-2ab5-4a56-bf4f-f82b0c01d67c` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-fc098d27-b6af-4663-a853-08c2c31c7f50` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-bcc674ca-cc04-43ed-bc0c-970ad89e0ceb` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-faf2c2fc-7b42-4c14-9c19-038aa6562edd` |
| 5 | `GET /v1/accounts/me` | 503 | 16 | `qa-dbe495c9-2419-44cb-8fd6-854360161426` |
| 6 | `POST /v1/auth/token` | 200 | 53 | `qa-89b74816-35f2-4ba2-837c-9eb2d784afed` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6a00c49d-a149-45b9-8cf0-4b9ff35a4aec` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-cc5f0e22-b36e-4245-a5e9-01e764a6b88a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 54 | `qa-922354e1-2983-4bc3-b17c-04ccf5d31fbc` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-29b1f1f8-3873-42e0-a20c-55394ae4a151` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ed9b171e-2ab5-4a56-bf4f-f82b0c01d67c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed9b171e-2ab5-4a56-bf4f-f82b0c01d67c
Content-Type: application/json

--- request body ---
{"handle":"qa-3b4e9ed30f18","displayName":"QA 3b4e9ed30f18","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed9b171e-2ab5-4a56-bf4f-f82b0c01d67c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Location: /v1/accounts/qa-3b4e9ed30f18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2213400a-cd17-42fc-be15-259d6de20b27","handle":"qa-3b4e9ed30f18","displayName":"QA 3b4e9ed30f18","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.773986845Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fc098d27-b6af-4663-a853-08c2c31c7f50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc098d27-b6af-4663-a853-08c2c31c7f50
Content-Type: application/json

--- request body ---
{"handle":"qa-557c41534f9c","displayName":"QA 557c41534f9c","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc098d27-b6af-4663-a853-08c2c31c7f50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Location: /v1/accounts/qa-557c41534f9c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c3a89707-bf56-4bda-832f-ae2d1ad3a0a3","handle":"qa-557c41534f9c","displayName":"QA 557c41534f9c","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.839895250Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bcc674ca-cc04-43ed-bc0c-970ad89e0ceb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcc674ca-cc04-43ed-bc0c-970ad89e0ceb
Content-Type: application/json

--- request body ---
{"handle":"qa-3b4e9ed30f18","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcc674ca-cc04-43ed-bc0c-970ad89e0ceb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2213400a-cd17-42fc-be15-259d6de20b27"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-faf2c2fc-7b42-4c14-9c19-038aa6562edd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faf2c2fc-7b42-4c14-9c19-038aa6562edd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-557c41534f9c","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-faf2c2fc-7b42-4c14-9c19-038aa6562edd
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
Location: /v1/conversations/cnv_41b18a6e-38a6-45b4-9cb5-88174f8590ce
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_41b18a6e-38a6-45b4-9cb5-88174f8590ce","subject":"Error contract","status":"open","region":"eu","participants":["qa-3b4e9ed30f18","qa-557c41534f9c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.946851302Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-dbe495c9-2419-44cb-8fd6-854360161426

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4cc7319a-9432-4820-b603-1f88702c969d
X-Correlation-Id: qa-dbe495c9-2419-44cb-8fd6-854360161426
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbe495c9-2419-44cb-8fd6-854360161426
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-dbe495c9-2419-44cb-8fd6-854360161426"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-89b74816-35f2-4ba2-837c-9eb2d784afed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89b74816-35f2-4ba2-837c-9eb2d784afed
Content-Type: application/json

--- request body ---
{"handle":"qa-557c41534f9c","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-89b74816-35f2-4ba2-837c-9eb2d784afed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c3a89707-bf56-4bda-832f-ae2d1ad3a0a3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a00c49d-a149-45b9-8cf0-4b9ff35a4aec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a00c49d-a149-45b9-8cf0-4b9ff35a4aec
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a00c49d-a149-45b9-8cf0-4b9ff35a4aec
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
correlation: qa-cc5f0e22-b36e-4245-a5e9-01e764a6b88a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc5f0e22-b36e-4245-a5e9-01e764a6b88a
Content-Type: application/json

--- request body ---
{"handle":"qa-557c41534f9c","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc5f0e22-b36e-4245-a5e9-01e764a6b88a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc5f0e22-b36e-4245-a5e9-01e764a6b88a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-922354e1-2983-4bc3-b17c-04ccf5d31fbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-922354e1-2983-4bc3-b17c-04ccf5d31fbc
Content-Type: application/json

--- response: 204 in 54 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-922354e1-2983-4bc3-b17c-04ccf5d31fbc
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-29b1f1f8-3873-42e0-a20c-55394ae4a151

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29b1f1f8-3873-42e0-a20c-55394ae4a151
Content-Type: application/json

--- request body ---
{"handle":"qa-3b4e9ed30f18","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29b1f1f8-3873-42e0-a20c-55394ae4a151
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-29b1f1f8-3873-42e0-a20c-55394ae4a151"}
```
