# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-975e49de-b902-4094-bbd7-e2ba7458429c` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-a4017866-c8e8-49de-99fd-156c50820727` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-24ca4dc3-38fc-4a3e-a85e-7118d7667422` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-e604521e-1567-4278-92df-ecac94807f2c` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 19 | `qa-384f6159-7615-4dd5-89f7-619ca4dc7ea5` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-b0e7774f-06fe-43d9-961f-7b7d0b58c8b1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-852a90f0-86e9-4cce-a305-979adc1da273` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-fea3fb48-0c42-4206-b981-b95cad5f6cd1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-972d72a8-7fc4-4038-b1a0-a8d274271da6` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-76603105-15f6-4e4e-9095-df6265b1c627` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-975e49de-b902-4094-bbd7-e2ba7458429c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-975e49de-b902-4094-bbd7-e2ba7458429c
Content-Type: application/json

--- request body ---
{"handle":"qa-e21e57c61a70","displayName":"QA e21e57c61a70","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-975e49de-b902-4094-bbd7-e2ba7458429c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-e21e57c61a70
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5127f82d-3c2b-4571-b2bf-7b74c057ac99","handle":"qa-e21e57c61a70","displayName":"QA e21e57c61a70","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.358343424Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a4017866-c8e8-49de-99fd-156c50820727

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4017866-c8e8-49de-99fd-156c50820727
Content-Type: application/json

--- request body ---
{"handle":"qa-5d055b4cb249","displayName":"QA 5d055b4cb249","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4017866-c8e8-49de-99fd-156c50820727
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Location: /v1/accounts/qa-5d055b4cb249
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1282d9f3-7edb-40d6-883f-95415f7b4919","handle":"qa-5d055b4cb249","displayName":"QA 5d055b4cb249","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.408134572Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-24ca4dc3-38fc-4a3e-a85e-7118d7667422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24ca4dc3-38fc-4a3e-a85e-7118d7667422
Content-Type: application/json

--- request body ---
{"handle":"qa-e21e57c61a70","password":"****"}

--- response: 200 in 47 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-24ca4dc3-38fc-4a3e-a85e-7118d7667422
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5127f82d-3c2b-4571-b2bf-7b74c057ac99"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e604521e-1567-4278-92df-ecac94807f2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e604521e-1567-4278-92df-ecac94807f2c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5d055b4cb249","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e604521e-1567-4278-92df-ecac94807f2c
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
Location: /v1/conversations/cnv_97a4cce4-355b-4fe5-9d03-b9425f809ede
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_97a4cce4-355b-4fe5-9d03-b9425f809ede","subject":"Error contract","status":"open","region":"eu","participants":["qa-e21e57c61a70","qa-5d055b4cb249"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.490520573Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_97a4cce4-355b-4fe5-9d03-b9425f809ede/messages
correlation: qa-384f6159-7615-4dd5-89f7-619ca4dc7ea5

--- request headers ---
Accept: application/json
X-Fault-Key: f64b84c6-d0eb-40c2-aaec-54da7898566f
X-Fault: unavailable-once
X-Correlation-Id: qa-384f6159-7615-4dd5-89f7-619ca4dc7ea5
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-384f6159-7615-4dd5-89f7-619ca4dc7ea5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_97a4cce4-355b-4fe5-9d03-b9425f809ede/messages","correlationId":"qa-384f6159-7615-4dd5-89f7-619ca4dc7ea5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b0e7774f-06fe-43d9-961f-7b7d0b58c8b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0e7774f-06fe-43d9-961f-7b7d0b58c8b1
Content-Type: application/json

--- request body ---
{"handle":"qa-5d055b4cb249","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0e7774f-06fe-43d9-961f-7b7d0b58c8b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1282d9f3-7edb-40d6-883f-95415f7b4919"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-852a90f0-86e9-4cce-a305-979adc1da273

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-852a90f0-86e9-4cce-a305-979adc1da273
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-852a90f0-86e9-4cce-a305-979adc1da273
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
correlation: qa-fea3fb48-0c42-4206-b981-b95cad5f6cd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fea3fb48-0c42-4206-b981-b95cad5f6cd1
Content-Type: application/json

--- request body ---
{"handle":"qa-5d055b4cb249","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fea3fb48-0c42-4206-b981-b95cad5f6cd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fea3fb48-0c42-4206-b981-b95cad5f6cd1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-972d72a8-7fc4-4038-b1a0-a8d274271da6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-972d72a8-7fc4-4038-b1a0-a8d274271da6
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-972d72a8-7fc4-4038-b1a0-a8d274271da6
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
correlation: qa-76603105-15f6-4e4e-9095-df6265b1c627

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76603105-15f6-4e4e-9095-df6265b1c627
Content-Type: application/json

--- request body ---
{"handle":"qa-e21e57c61a70","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76603105-15f6-4e4e-9095-df6265b1c627
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-76603105-15f6-4e4e-9095-df6265b1c627"}
```
