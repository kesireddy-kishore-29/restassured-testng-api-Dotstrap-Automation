# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-941d3895-80a4-4fde-b71e-7687dd0267ac` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-fa0fa3c9-0e20-4b8d-bd91-dc71234de237` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-2f570aad-bbf4-4e16-bb40-cdaf06631cec` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-210047ee-b311-4435-9814-30ec7d63e053` |
| 5 | `GET /v1/credits/balance` | 503 | 13 | `qa-f550fb4c-70a5-4c92-b5be-3b2ad08b2ec4` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-857268e4-03ce-4992-8dd4-b703adc86e82` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-25290f11-0fe2-4c13-89e6-baa46ae6d474` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-e93431f7-5d66-413a-aec0-f611deb70e11` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-3d2eaa1a-736d-48f7-9248-2aa1a63b065c` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-11473200-1e2c-47fa-95e4-be1d101564f3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-941d3895-80a4-4fde-b71e-7687dd0267ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-941d3895-80a4-4fde-b71e-7687dd0267ac
Content-Type: application/json

--- request body ---
{"handle":"qa-ac806991a1fa","displayName":"QA ac806991a1fa","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-941d3895-80a4-4fde-b71e-7687dd0267ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Location: /v1/accounts/qa-ac806991a1fa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_37553af1-840f-4c24-926f-04e679577bbe","handle":"qa-ac806991a1fa","displayName":"QA ac806991a1fa","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.477893235Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fa0fa3c9-0e20-4b8d-bd91-dc71234de237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa0fa3c9-0e20-4b8d-bd91-dc71234de237
Content-Type: application/json

--- request body ---
{"handle":"qa-efa74628ef02","displayName":"QA efa74628ef02","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa0fa3c9-0e20-4b8d-bd91-dc71234de237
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
Location: /v1/accounts/qa-efa74628ef02
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01faba63-b301-4c7c-8e56-9e8162f13157","handle":"qa-efa74628ef02","displayName":"QA efa74628ef02","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.510844644Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2f570aad-bbf4-4e16-bb40-cdaf06631cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f570aad-bbf4-4e16-bb40-cdaf06631cec
Content-Type: application/json

--- request body ---
{"handle":"qa-ac806991a1fa","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f570aad-bbf4-4e16-bb40-cdaf06631cec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_37553af1-840f-4c24-926f-04e679577bbe"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-210047ee-b311-4435-9814-30ec7d63e053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-210047ee-b311-4435-9814-30ec7d63e053
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-efa74628ef02","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-210047ee-b311-4435-9814-30ec7d63e053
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
Location: /v1/conversations/cnv_c8e8be90-7f0d-457b-90a1-b99e2a94b47b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8e8be90-7f0d-457b-90a1-b99e2a94b47b","subject":"Error contract","status":"open","region":"eu","participants":["qa-ac806991a1fa","qa-efa74628ef02"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.591488599Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f550fb4c-70a5-4c92-b5be-3b2ad08b2ec4

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: fa516633-2623-42bb-87ff-d7c801b74e48
X-Correlation-Id: qa-f550fb4c-70a5-4c92-b5be-3b2ad08b2ec4
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f550fb4c-70a5-4c92-b5be-3b2ad08b2ec4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-f550fb4c-70a5-4c92-b5be-3b2ad08b2ec4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-857268e4-03ce-4992-8dd4-b703adc86e82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-857268e4-03ce-4992-8dd4-b703adc86e82
Content-Type: application/json

--- request body ---
{"handle":"qa-efa74628ef02","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-857268e4-03ce-4992-8dd4-b703adc86e82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01faba63-b301-4c7c-8e56-9e8162f13157"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25290f11-0fe2-4c13-89e6-baa46ae6d474

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25290f11-0fe2-4c13-89e6-baa46ae6d474
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25290f11-0fe2-4c13-89e6-baa46ae6d474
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
correlation: qa-e93431f7-5d66-413a-aec0-f611deb70e11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e93431f7-5d66-413a-aec0-f611deb70e11
Content-Type: application/json

--- request body ---
{"handle":"qa-efa74628ef02","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e93431f7-5d66-413a-aec0-f611deb70e11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e93431f7-5d66-413a-aec0-f611deb70e11"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d2eaa1a-736d-48f7-9248-2aa1a63b065c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d2eaa1a-736d-48f7-9248-2aa1a63b065c
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d2eaa1a-736d-48f7-9248-2aa1a63b065c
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
correlation: qa-11473200-1e2c-47fa-95e4-be1d101564f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11473200-1e2c-47fa-95e4-be1d101564f3
Content-Type: application/json

--- request body ---
{"handle":"qa-ac806991a1fa","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11473200-1e2c-47fa-95e4-be1d101564f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-11473200-1e2c-47fa-95e4-be1d101564f3"}
```
