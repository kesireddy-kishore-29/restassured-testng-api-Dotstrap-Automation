# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-acf93d2a-4afe-439f-8a8a-b225abe850c6` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-21143b11-822e-42b8-a6a7-55f7606d4422` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-fbdb0926-78a6-43a6-ab75-1e5b5c69200e` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-cd480278-ef31-40d0-8b7b-17bd89d6399d` |
| 5 | `DELETE /v1/accounts/me` | 503 | 51 | `qa-0db77863-83ad-4bdb-a504-7e3038c77d82` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-6d245514-5f25-47b6-9a6b-57c891c25b57` |
| 7 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-45325ffb-1b73-44f3-883a-d78619587a29` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-280a3ea3-5cf7-4431-9b6e-9f822e719bf7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-540418a3-a970-47bc-8c05-46b93367c829` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-ceb7eb91-e2bb-4dbc-b434-11a559f5ea9e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-acf93d2a-4afe-439f-8a8a-b225abe850c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acf93d2a-4afe-439f-8a8a-b225abe850c6
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec33ddede71","displayName":"QA 0ec33ddede71","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-acf93d2a-4afe-439f-8a8a-b225abe850c6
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
Location: /v1/accounts/qa-0ec33ddede71
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab4e816a-9901-4b44-80c8-aa853b51cacd","handle":"qa-0ec33ddede71","displayName":"QA 0ec33ddede71","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.563452180Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-21143b11-822e-42b8-a6a7-55f7606d4422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21143b11-822e-42b8-a6a7-55f7606d4422
Content-Type: application/json

--- request body ---
{"handle":"qa-130567188c5f","displayName":"QA 130567188c5f","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-21143b11-822e-42b8-a6a7-55f7606d4422
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Location: /v1/accounts/qa-130567188c5f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7e4dd9e9-e88f-42e0-92f5-f5ccde9fdd76","handle":"qa-130567188c5f","displayName":"QA 130567188c5f","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.636906749Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fbdb0926-78a6-43a6-ab75-1e5b5c69200e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbdb0926-78a6-43a6-ab75-1e5b5c69200e
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec33ddede71","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbdb0926-78a6-43a6-ab75-1e5b5c69200e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab4e816a-9901-4b44-80c8-aa853b51cacd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cd480278-ef31-40d0-8b7b-17bd89d6399d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd480278-ef31-40d0-8b7b-17bd89d6399d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-130567188c5f","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd480278-ef31-40d0-8b7b-17bd89d6399d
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
Location: /v1/conversations/cnv_dd07a2e3-ad59-4871-98a8-7662e0b05aff
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dd07a2e3-ad59-4871-98a8-7662e0b05aff","subject":"Error contract","status":"open","region":"eu","participants":["qa-0ec33ddede71","qa-130567188c5f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.754802777Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0db77863-83ad-4bdb-a504-7e3038c77d82

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 131d09b3-adc8-4b44-939f-47e8106f33ca
X-Correlation-Id: qa-0db77863-83ad-4bdb-a504-7e3038c77d82
Content-Type: application/json

--- response: 503 in 51 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0db77863-83ad-4bdb-a504-7e3038c77d82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-0db77863-83ad-4bdb-a504-7e3038c77d82"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6d245514-5f25-47b6-9a6b-57c891c25b57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d245514-5f25-47b6-9a6b-57c891c25b57
Content-Type: application/json

--- request body ---
{"handle":"qa-130567188c5f","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d245514-5f25-47b6-9a6b-57c891c25b57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e4dd9e9-e88f-42e0-92f5-f5ccde9fdd76"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45325ffb-1b73-44f3-883a-d78619587a29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45325ffb-1b73-44f3-883a-d78619587a29
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45325ffb-1b73-44f3-883a-d78619587a29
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
correlation: qa-280a3ea3-5cf7-4431-9b6e-9f822e719bf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-280a3ea3-5cf7-4431-9b6e-9f822e719bf7
Content-Type: application/json

--- request body ---
{"handle":"qa-130567188c5f","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-280a3ea3-5cf7-4431-9b6e-9f822e719bf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-280a3ea3-5cf7-4431-9b6e-9f822e719bf7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-540418a3-a970-47bc-8c05-46b93367c829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-540418a3-a970-47bc-8c05-46b93367c829
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-540418a3-a970-47bc-8c05-46b93367c829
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
correlation: qa-ceb7eb91-e2bb-4dbc-b434-11a559f5ea9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceb7eb91-e2bb-4dbc-b434-11a559f5ea9e
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec33ddede71","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceb7eb91-e2bb-4dbc-b434-11a559f5ea9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ceb7eb91-e2bb-4dbc-b434-11a559f5ea9e"}
```
