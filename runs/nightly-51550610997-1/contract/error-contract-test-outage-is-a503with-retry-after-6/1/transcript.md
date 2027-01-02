# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-f0b477bc-7795-4262-9b0b-058c2a0c9180` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-5780e21e-cd1e-47bb-8c95-9e349fc0ade1` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-62b641e8-cbce-44d7-8852-c3d251ba48f4` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-3c4686c9-b03f-4b3b-8e4e-823656fe29e6` |
| 5 | `POST /v1/conversations` | 503 | 41 | `qa-b0e273c1-7521-4b07-a5fc-ab235d821cc3` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-6774a27e-aac5-456e-b735-fed8f3784ed9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d74ac1af-46fa-4813-ad2a-ac3cac0a6ed1` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-19d951a6-dd3a-49b0-bd57-fcabb35b60b8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-ba5722aa-c342-4dce-80da-e610b87f6f16` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-735a0d7b-cc47-48b4-b3e9-0587850519d3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f0b477bc-7795-4262-9b0b-058c2a0c9180

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0b477bc-7795-4262-9b0b-058c2a0c9180
Content-Type: application/json

--- request body ---
{"handle":"qa-79cca2543af2","displayName":"QA 79cca2543af2","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0b477bc-7795-4262-9b0b-058c2a0c9180
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Location: /v1/accounts/qa-79cca2543af2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d8fed3de-8f58-42b7-b1ca-3bc5806eea6e","handle":"qa-79cca2543af2","displayName":"QA 79cca2543af2","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.590451731Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5780e21e-cd1e-47bb-8c95-9e349fc0ade1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5780e21e-cd1e-47bb-8c95-9e349fc0ade1
Content-Type: application/json

--- request body ---
{"handle":"qa-a89b0557d22b","displayName":"QA a89b0557d22b","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5780e21e-cd1e-47bb-8c95-9e349fc0ade1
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
Location: /v1/accounts/qa-a89b0557d22b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bdd9bdc1-3f74-43f7-be92-a84baae80145","handle":"qa-a89b0557d22b","displayName":"QA a89b0557d22b","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.642544593Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-62b641e8-cbce-44d7-8852-c3d251ba48f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62b641e8-cbce-44d7-8852-c3d251ba48f4
Content-Type: application/json

--- request body ---
{"handle":"qa-79cca2543af2","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-62b641e8-cbce-44d7-8852-c3d251ba48f4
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d8fed3de-8f58-42b7-b1ca-3bc5806eea6e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3c4686c9-b03f-4b3b-8e4e-823656fe29e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c4686c9-b03f-4b3b-8e4e-823656fe29e6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a89b0557d22b","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c4686c9-b03f-4b3b-8e4e-823656fe29e6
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
Location: /v1/conversations/cnv_ee263765-3bcc-453d-a47b-be89dacc3145
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ee263765-3bcc-453d-a47b-be89dacc3145","subject":"Error contract","status":"open","region":"eu","participants":["qa-79cca2543af2","qa-a89b0557d22b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.754804720Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b0e273c1-7521-4b07-a5fc-ab235d821cc3

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 503fa588-6b9c-4e29-a685-424f603d47a7
X-Correlation-Id: qa-b0e273c1-7521-4b07-a5fc-ab235d821cc3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-79cca2543af2","subject":"Probe","message":"Hi"}

--- response: 503 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0e273c1-7521-4b07-a5fc-ab235d821cc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-b0e273c1-7521-4b07-a5fc-ab235d821cc3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6774a27e-aac5-456e-b735-fed8f3784ed9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6774a27e-aac5-456e-b735-fed8f3784ed9
Content-Type: application/json

--- request body ---
{"handle":"qa-a89b0557d22b","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6774a27e-aac5-456e-b735-fed8f3784ed9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bdd9bdc1-3f74-43f7-be92-a84baae80145"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d74ac1af-46fa-4813-ad2a-ac3cac0a6ed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d74ac1af-46fa-4813-ad2a-ac3cac0a6ed1
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d74ac1af-46fa-4813-ad2a-ac3cac0a6ed1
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
correlation: qa-19d951a6-dd3a-49b0-bd57-fcabb35b60b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19d951a6-dd3a-49b0-bd57-fcabb35b60b8
Content-Type: application/json

--- request body ---
{"handle":"qa-a89b0557d22b","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19d951a6-dd3a-49b0-bd57-fcabb35b60b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19d951a6-dd3a-49b0-bd57-fcabb35b60b8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba5722aa-c342-4dce-80da-e610b87f6f16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba5722aa-c342-4dce-80da-e610b87f6f16
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba5722aa-c342-4dce-80da-e610b87f6f16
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
correlation: qa-735a0d7b-cc47-48b4-b3e9-0587850519d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-735a0d7b-cc47-48b4-b3e9-0587850519d3
Content-Type: application/json

--- request body ---
{"handle":"qa-79cca2543af2","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-735a0d7b-cc47-48b4-b3e9-0587850519d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-735a0d7b-cc47-48b4-b3e9-0587850519d3"}
```
