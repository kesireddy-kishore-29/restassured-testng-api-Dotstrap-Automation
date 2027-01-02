# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-308bccae-0c10-4fb8-b5bf-760ec8d28f4e` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-3c31d762-b6e9-4105-81b0-d94ff5b78b6e` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-ab4d0166-c7c4-4756-82ad-adf1e202a57c` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-4016dc0c-7069-457c-a7d3-a3560a16fb31` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 33 | `qa-01d36dc1-fec5-4f4f-bbc4-b1df396fc180` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-f7da5a89-cf1e-4655-b95d-30feb2c40d7f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-d759dbbe-eeec-4a93-8823-1424edb8e86f` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-ef7a6461-6f16-43de-b888-dc66888ab914` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-f79cff7e-91d5-4036-80d5-1dd02cddfb91` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-c6fac55a-7694-4759-ae28-83715b9710e9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-308bccae-0c10-4fb8-b5bf-760ec8d28f4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-308bccae-0c10-4fb8-b5bf-760ec8d28f4e
Content-Type: application/json

--- request body ---
{"handle":"qa-c7dedd5505e4","displayName":"QA c7dedd5505e4","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-308bccae-0c10-4fb8-b5bf-760ec8d28f4e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 9
Location: /v1/accounts/qa-c7dedd5505e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c6b07977-482a-4240-bbd0-34acedf49208","handle":"qa-c7dedd5505e4","displayName":"QA c7dedd5505e4","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.097540551Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c31d762-b6e9-4105-81b0-d94ff5b78b6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c31d762-b6e9-4105-81b0-d94ff5b78b6e
Content-Type: application/json

--- request body ---
{"handle":"qa-fa967b7d38cc","displayName":"QA fa967b7d38cc","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c31d762-b6e9-4105-81b0-d94ff5b78b6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 9
Location: /v1/accounts/qa-fa967b7d38cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_760affa1-19c3-49f7-93b0-b28c4fc89f57","handle":"qa-fa967b7d38cc","displayName":"QA fa967b7d38cc","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.148869609Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ab4d0166-c7c4-4756-82ad-adf1e202a57c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab4d0166-c7c4-4756-82ad-adf1e202a57c
Content-Type: application/json

--- request body ---
{"handle":"qa-c7dedd5505e4","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab4d0166-c7c4-4756-82ad-adf1e202a57c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c6b07977-482a-4240-bbd0-34acedf49208"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4016dc0c-7069-457c-a7d3-a3560a16fb31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4016dc0c-7069-457c-a7d3-a3560a16fb31
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fa967b7d38cc","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4016dc0c-7069-457c-a7d3-a3560a16fb31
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
Location: /v1/conversations/cnv_96dd6981-7521-408d-afd7-b1c2187f9abf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_96dd6981-7521-408d-afd7-b1c2187f9abf","subject":"Error contract","status":"open","region":"eu","participants":["qa-c7dedd5505e4","qa-fa967b7d38cc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.231949095Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-c7dedd5505e4
correlation: qa-01d36dc1-fec5-4f4f-bbc4-b1df396fc180

--- request headers ---
Accept: application/json
X-Fault-Key: 5afcebe6-130f-427c-b669-831f65d703e8
X-Fault: unavailable-once
X-Correlation-Id: qa-01d36dc1-fec5-4f4f-bbc4-b1df396fc180
Content-Type: application/json

--- response: 503 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01d36dc1-fec5-4f4f-bbc4-b1df396fc180
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-c7dedd5505e4","correlationId":"qa-01d36dc1-fec5-4f4f-bbc4-b1df396fc180"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f7da5a89-cf1e-4655-b95d-30feb2c40d7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7da5a89-cf1e-4655-b95d-30feb2c40d7f
Content-Type: application/json

--- request body ---
{"handle":"qa-fa967b7d38cc","password":"****"}

--- response: 200 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7da5a89-cf1e-4655-b95d-30feb2c40d7f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_760affa1-19c3-49f7-93b0-b28c4fc89f57"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d759dbbe-eeec-4a93-8823-1424edb8e86f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d759dbbe-eeec-4a93-8823-1424edb8e86f
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d759dbbe-eeec-4a93-8823-1424edb8e86f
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
correlation: qa-ef7a6461-6f16-43de-b888-dc66888ab914

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef7a6461-6f16-43de-b888-dc66888ab914
Content-Type: application/json

--- request body ---
{"handle":"qa-fa967b7d38cc","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef7a6461-6f16-43de-b888-dc66888ab914
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef7a6461-6f16-43de-b888-dc66888ab914"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f79cff7e-91d5-4036-80d5-1dd02cddfb91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f79cff7e-91d5-4036-80d5-1dd02cddfb91
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f79cff7e-91d5-4036-80d5-1dd02cddfb91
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
correlation: qa-c6fac55a-7694-4759-ae28-83715b9710e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6fac55a-7694-4759-ae28-83715b9710e9
Content-Type: application/json

--- request body ---
{"handle":"qa-c7dedd5505e4","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6fac55a-7694-4759-ae28-83715b9710e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c6fac55a-7694-4759-ae28-83715b9710e9"}
```
