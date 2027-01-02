# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-b686ded7-46c5-46d9-916c-738867896ec8` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-41f45416-d600-4c51-b91c-9ce204007684` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-ebdedbd0-2872-483b-8122-f27a91dda7c4` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-820dca03-7fa8-4513-b9b0-64ed8f35ae45` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 25 | `qa-a3f93a08-293b-43e9-a45b-9184c1aee34f` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-0d674923-16e3-40b0-b6ba-cbdacb97cde0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-e184b7e6-57cc-4335-8f89-528571904bee` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-8e831729-41fd-42bf-af24-8d3edfb15f8b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-87e5873c-9fb4-40eb-8ba3-3febba35d989` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-f9d5023b-602d-4143-92c0-acb4268e8580` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b686ded7-46c5-46d9-916c-738867896ec8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b686ded7-46c5-46d9-916c-738867896ec8
Content-Type: application/json

--- request body ---
{"handle":"qa-c507bf6536b0","displayName":"QA c507bf6536b0","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b686ded7-46c5-46d9-916c-738867896ec8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 8
Location: /v1/accounts/qa-c507bf6536b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77e913e3-8496-43a8-b723-d9c13dda7337","handle":"qa-c507bf6536b0","displayName":"QA c507bf6536b0","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.710856273Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-41f45416-d600-4c51-b91c-9ce204007684

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41f45416-d600-4c51-b91c-9ce204007684
Content-Type: application/json

--- request body ---
{"handle":"qa-aa32142523bc","displayName":"QA aa32142523bc","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-41f45416-d600-4c51-b91c-9ce204007684
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Location: /v1/accounts/qa-aa32142523bc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fc52e083-d19a-4a7d-89f6-c2352262ed00","handle":"qa-aa32142523bc","displayName":"QA aa32142523bc","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.764278036Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ebdedbd0-2872-483b-8122-f27a91dda7c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebdedbd0-2872-483b-8122-f27a91dda7c4
Content-Type: application/json

--- request body ---
{"handle":"qa-c507bf6536b0","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebdedbd0-2872-483b-8122-f27a91dda7c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77e913e3-8496-43a8-b723-d9c13dda7337"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-820dca03-7fa8-4513-b9b0-64ed8f35ae45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-820dca03-7fa8-4513-b9b0-64ed8f35ae45
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-aa32142523bc","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-820dca03-7fa8-4513-b9b0-64ed8f35ae45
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
Location: /v1/conversations/cnv_dbccec11-eca0-4573-96d0-a921297633cc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dbccec11-eca0-4573-96d0-a921297633cc","subject":"Error contract","status":"open","region":"eu","participants":["qa-c507bf6536b0","qa-aa32142523bc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.864855950Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_dbccec11-eca0-4573-96d0-a921297633cc/close
correlation: qa-a3f93a08-293b-43e9-a45b-9184c1aee34f

--- request headers ---
Accept: application/json
X-Fault-Key: 9249344e-75f2-4c9a-8f95-7be07053fe8f
X-Fault: unavailable-once
X-Correlation-Id: qa-a3f93a08-293b-43e9-a45b-9184c1aee34f
Content-Type: application/json

--- response: 503 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3f93a08-293b-43e9-a45b-9184c1aee34f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_dbccec11-eca0-4573-96d0-a921297633cc/close","correlationId":"qa-a3f93a08-293b-43e9-a45b-9184c1aee34f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0d674923-16e3-40b0-b6ba-cbdacb97cde0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d674923-16e3-40b0-b6ba-cbdacb97cde0
Content-Type: application/json

--- request body ---
{"handle":"qa-aa32142523bc","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d674923-16e3-40b0-b6ba-cbdacb97cde0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc52e083-d19a-4a7d-89f6-c2352262ed00"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e184b7e6-57cc-4335-8f89-528571904bee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e184b7e6-57cc-4335-8f89-528571904bee
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e184b7e6-57cc-4335-8f89-528571904bee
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
correlation: qa-8e831729-41fd-42bf-af24-8d3edfb15f8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e831729-41fd-42bf-af24-8d3edfb15f8b
Content-Type: application/json

--- request body ---
{"handle":"qa-aa32142523bc","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e831729-41fd-42bf-af24-8d3edfb15f8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e831729-41fd-42bf-af24-8d3edfb15f8b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87e5873c-9fb4-40eb-8ba3-3febba35d989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87e5873c-9fb4-40eb-8ba3-3febba35d989
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87e5873c-9fb4-40eb-8ba3-3febba35d989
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
correlation: qa-f9d5023b-602d-4143-92c0-acb4268e8580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9d5023b-602d-4143-92c0-acb4268e8580
Content-Type: application/json

--- request body ---
{"handle":"qa-c507bf6536b0","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9d5023b-602d-4143-92c0-acb4268e8580
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f9d5023b-602d-4143-92c0-acb4268e8580"}
```
