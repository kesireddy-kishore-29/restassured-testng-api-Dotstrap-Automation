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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-25fd7cfc-a475-449d-b776-ab386dd56af4` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-7c508d30-3998-462e-a917-bd350ac6ab41` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-b8bf44c3-da9a-418d-875b-095d51ebe784` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-93d68074-2bfe-477b-8541-f7c65113dda8` |
| 5 | `POST /v1/accounts` | 503 | 11 | `qa-9a096961-446f-447c-a840-2f05b26f0a1d` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-e45e66dc-22a8-478b-a4de-d85e2c6aa43b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-50e871f3-1459-475e-8633-062ff1228d3c` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-272fc7c0-cb38-4309-8d51-97b65a4118be` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-03bf0de5-540b-4e41-bc9f-7e6e26ff2473` |
| 10 | `POST /v1/auth/token` | 401 | 33 | `qa-f889fc6c-e469-4a39-87c3-b9d5c7a9ee70` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-25fd7cfc-a475-449d-b776-ab386dd56af4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25fd7cfc-a475-449d-b776-ab386dd56af4
Content-Type: application/json

--- request body ---
{"handle":"qa-dcb83067551f","displayName":"QA dcb83067551f","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-25fd7cfc-a475-449d-b776-ab386dd56af4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-dcb83067551f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29c4e6bd-7e6d-4c9f-a15f-4946046bb667","handle":"qa-dcb83067551f","displayName":"QA dcb83067551f","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.917117693Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7c508d30-3998-462e-a917-bd350ac6ab41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c508d30-3998-462e-a917-bd350ac6ab41
Content-Type: application/json

--- request body ---
{"handle":"qa-b23e10c56cbc","displayName":"QA b23e10c56cbc","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c508d30-3998-462e-a917-bd350ac6ab41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Location: /v1/accounts/qa-b23e10c56cbc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8e61d982-0707-45cb-9aa6-3f11246c52bd","handle":"qa-b23e10c56cbc","displayName":"QA b23e10c56cbc","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.958238664Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b8bf44c3-da9a-418d-875b-095d51ebe784

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8bf44c3-da9a-418d-875b-095d51ebe784
Content-Type: application/json

--- request body ---
{"handle":"qa-dcb83067551f","password":"****"}

--- response: 200 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8bf44c3-da9a-418d-875b-095d51ebe784
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29c4e6bd-7e6d-4c9f-a15f-4946046bb667"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-93d68074-2bfe-477b-8541-f7c65113dda8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93d68074-2bfe-477b-8541-f7c65113dda8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b23e10c56cbc","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-93d68074-2bfe-477b-8541-f7c65113dda8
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
Location: /v1/conversations/cnv_e99ebcb2-f14b-439c-9ae9-14b47bdf3f49
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e99ebcb2-f14b-439c-9ae9-14b47bdf3f49","subject":"Error contract","status":"open","region":"eu","participants":["qa-dcb83067551f","qa-b23e10c56cbc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.045184587Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-9a096961-446f-447c-a840-2f05b26f0a1d

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 2112ecb8-450f-4491-905e-70ec029411aa
X-Correlation-Id: qa-9a096961-446f-447c-a840-2f05b26f0a1d
Content-Type: application/json

--- request body ---
{"handle":"qa-bdedd79dcdc1","displayName":"QA bdedd79dcdc1","password":"****","region":"eu"}

--- response: 503 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a096961-446f-447c-a840-2f05b26f0a1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-9a096961-446f-447c-a840-2f05b26f0a1d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e45e66dc-22a8-478b-a4de-d85e2c6aa43b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e45e66dc-22a8-478b-a4de-d85e2c6aa43b
Content-Type: application/json

--- request body ---
{"handle":"qa-b23e10c56cbc","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e45e66dc-22a8-478b-a4de-d85e2c6aa43b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8e61d982-0707-45cb-9aa6-3f11246c52bd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50e871f3-1459-475e-8633-062ff1228d3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50e871f3-1459-475e-8633-062ff1228d3c
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50e871f3-1459-475e-8633-062ff1228d3c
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
correlation: qa-272fc7c0-cb38-4309-8d51-97b65a4118be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272fc7c0-cb38-4309-8d51-97b65a4118be
Content-Type: application/json

--- request body ---
{"handle":"qa-b23e10c56cbc","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-272fc7c0-cb38-4309-8d51-97b65a4118be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-272fc7c0-cb38-4309-8d51-97b65a4118be"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-03bf0de5-540b-4e41-bc9f-7e6e26ff2473

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03bf0de5-540b-4e41-bc9f-7e6e26ff2473
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-03bf0de5-540b-4e41-bc9f-7e6e26ff2473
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
correlation: qa-f889fc6c-e469-4a39-87c3-b9d5c7a9ee70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f889fc6c-e469-4a39-87c3-b9d5c7a9ee70
Content-Type: application/json

--- request body ---
{"handle":"qa-dcb83067551f","password":"****"}

--- response: 401 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f889fc6c-e469-4a39-87c3-b9d5c7a9ee70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f889fc6c-e469-4a39-87c3-b9d5c7a9ee70"}
```
