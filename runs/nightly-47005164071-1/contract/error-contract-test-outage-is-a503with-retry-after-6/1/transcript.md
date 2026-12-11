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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-e17360c0-b5e0-4056-a6ce-f4725180be6b` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-f80d34c3-77ad-4b3f-99b0-2ac9d63cc6a9` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-f550fa54-0298-4a97-bf88-b298409c3240` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-46217edb-6ba9-4521-a08d-2de439be02d2` |
| 5 | `POST /v1/conversations` | 503 | 4 | `qa-fc1f3330-8b2a-4530-97b9-5abc186aa832` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-f4968016-8e1f-43fa-9747-4efb68dea49b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-50d20554-b1e9-479a-bf1b-b9c86dc6d6e5` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-2702ef3f-3581-4c0e-9a37-98e6cac17dd2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-9e60e91f-15cb-4f3e-93cb-cbee0095e4e1` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-56e2bd9b-df82-4e8a-b858-5a19d394ae4f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e17360c0-b5e0-4056-a6ce-f4725180be6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e17360c0-b5e0-4056-a6ce-f4725180be6b
Content-Type: application/json

--- request body ---
{"handle":"qa-13607a982e99","displayName":"QA 13607a982e99","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e17360c0-b5e0-4056-a6ce-f4725180be6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 9
Location: /v1/accounts/qa-13607a982e99
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f724e669-9d3b-420d-9fb6-080d4bfda4aa","handle":"qa-13607a982e99","displayName":"QA 13607a982e99","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.065240464Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f80d34c3-77ad-4b3f-99b0-2ac9d63cc6a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f80d34c3-77ad-4b3f-99b0-2ac9d63cc6a9
Content-Type: application/json

--- request body ---
{"handle":"qa-f0caff3c7db9","displayName":"QA f0caff3c7db9","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f80d34c3-77ad-4b3f-99b0-2ac9d63cc6a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Location: /v1/accounts/qa-f0caff3c7db9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4426662e-ba2f-4604-8bf3-6266b9372e8c","handle":"qa-f0caff3c7db9","displayName":"QA f0caff3c7db9","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.115824598Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f550fa54-0298-4a97-bf88-b298409c3240

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f550fa54-0298-4a97-bf88-b298409c3240
Content-Type: application/json

--- request body ---
{"handle":"qa-13607a982e99","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f550fa54-0298-4a97-bf88-b298409c3240
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f724e669-9d3b-420d-9fb6-080d4bfda4aa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-46217edb-6ba9-4521-a08d-2de439be02d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46217edb-6ba9-4521-a08d-2de439be02d2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f0caff3c7db9","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-46217edb-6ba9-4521-a08d-2de439be02d2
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
Location: /v1/conversations/cnv_076b0445-2dd9-40cd-a2c4-6549e519c85d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_076b0445-2dd9-40cd-a2c4-6549e519c85d","subject":"Error contract","status":"open","region":"eu","participants":["qa-13607a982e99","qa-f0caff3c7db9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.167169954Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-fc1f3330-8b2a-4530-97b9-5abc186aa832

--- request headers ---
Accept: application/json
X-Fault-Key: 26ecfbab-f5aa-4798-913f-0f841f537fc3
X-Fault: unavailable-once
X-Correlation-Id: qa-fc1f3330-8b2a-4530-97b9-5abc186aa832
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-13607a982e99","subject":"Probe","message":"Hi"}

--- response: 503 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc1f3330-8b2a-4530-97b9-5abc186aa832
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-fc1f3330-8b2a-4530-97b9-5abc186aa832"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f4968016-8e1f-43fa-9747-4efb68dea49b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4968016-8e1f-43fa-9747-4efb68dea49b
Content-Type: application/json

--- request body ---
{"handle":"qa-f0caff3c7db9","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4968016-8e1f-43fa-9747-4efb68dea49b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4426662e-ba2f-4604-8bf3-6266b9372e8c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50d20554-b1e9-479a-bf1b-b9c86dc6d6e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50d20554-b1e9-479a-bf1b-b9c86dc6d6e5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50d20554-b1e9-479a-bf1b-b9c86dc6d6e5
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
correlation: qa-2702ef3f-3581-4c0e-9a37-98e6cac17dd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2702ef3f-3581-4c0e-9a37-98e6cac17dd2
Content-Type: application/json

--- request body ---
{"handle":"qa-f0caff3c7db9","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2702ef3f-3581-4c0e-9a37-98e6cac17dd2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2702ef3f-3581-4c0e-9a37-98e6cac17dd2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e60e91f-15cb-4f3e-93cb-cbee0095e4e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e60e91f-15cb-4f3e-93cb-cbee0095e4e1
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e60e91f-15cb-4f3e-93cb-cbee0095e4e1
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
correlation: qa-56e2bd9b-df82-4e8a-b858-5a19d394ae4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56e2bd9b-df82-4e8a-b858-5a19d394ae4f
Content-Type: application/json

--- request body ---
{"handle":"qa-13607a982e99","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56e2bd9b-df82-4e8a-b858-5a19d394ae4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-56e2bd9b-df82-4e8a-b858-5a19d394ae4f"}
```
