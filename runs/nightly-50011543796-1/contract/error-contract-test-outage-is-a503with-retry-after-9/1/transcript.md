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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-335005f6-1d97-4c9e-9122-5a2537f5aa11` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-15ed94ff-f314-4d1e-9ce5-be8a94142826` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-8c892f68-ed0d-4799-a205-3273da694344` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-65585f6e-e057-4259-856f-fed1822d4ac1` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 13 | `qa-75423b68-eef7-4668-9717-ecdd749a8703` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-cb128ff6-5245-4780-a20d-fde49c3ddc21` |
| 7 | `DELETE /v1/accounts/me` | 204 | 47 | `qa-e98e4a3a-08f6-4dd8-8f4d-064cdfe047a2` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-5bf530ca-0456-4fbe-baeb-5053a4e19796` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-718f1471-476b-4292-8733-b262a6811c75` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-3364a60d-10b8-454f-94c4-4d580a6509d8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-335005f6-1d97-4c9e-9122-5a2537f5aa11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-335005f6-1d97-4c9e-9122-5a2537f5aa11
Content-Type: application/json

--- request body ---
{"handle":"qa-c6a68c23b510","displayName":"QA c6a68c23b510","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-335005f6-1d97-4c9e-9122-5a2537f5aa11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Location: /v1/accounts/qa-c6a68c23b510
X-Served-Region: eu
Content-Length: 181

{"id":"acc_993ece78-ba42-4c94-b531-2617c1b2bf29","handle":"qa-c6a68c23b510","displayName":"QA c6a68c23b510","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.335840049Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-15ed94ff-f314-4d1e-9ce5-be8a94142826

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15ed94ff-f314-4d1e-9ce5-be8a94142826
Content-Type: application/json

--- request body ---
{"handle":"qa-4906516c3654","displayName":"QA 4906516c3654","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-15ed94ff-f314-4d1e-9ce5-be8a94142826
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Location: /v1/accounts/qa-4906516c3654
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55c3118c-e09d-4e1b-b3af-055276646ba3","handle":"qa-4906516c3654","displayName":"QA 4906516c3654","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.389358641Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8c892f68-ed0d-4799-a205-3273da694344

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c892f68-ed0d-4799-a205-3273da694344
Content-Type: application/json

--- request body ---
{"handle":"qa-c6a68c23b510","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c892f68-ed0d-4799-a205-3273da694344
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_993ece78-ba42-4c94-b531-2617c1b2bf29"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-65585f6e-e057-4259-856f-fed1822d4ac1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65585f6e-e057-4259-856f-fed1822d4ac1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4906516c3654","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-65585f6e-e057-4259-856f-fed1822d4ac1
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
Location: /v1/conversations/cnv_02d06a92-cdfb-40ed-8a93-c5880fd79f0e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_02d06a92-cdfb-40ed-8a93-c5880fd79f0e","subject":"Error contract","status":"open","region":"eu","participants":["qa-c6a68c23b510","qa-4906516c3654"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.511416346Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_02d06a92-cdfb-40ed-8a93-c5880fd79f0e/messages
correlation: qa-75423b68-eef7-4668-9717-ecdd749a8703

--- request headers ---
Accept: application/json
X-Fault-Key: d900dd27-8fe9-428a-8329-5edb4e583d06
X-Fault: unavailable-once
X-Correlation-Id: qa-75423b68-eef7-4668-9717-ecdd749a8703
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75423b68-eef7-4668-9717-ecdd749a8703
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_02d06a92-cdfb-40ed-8a93-c5880fd79f0e/messages","correlationId":"qa-75423b68-eef7-4668-9717-ecdd749a8703"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cb128ff6-5245-4780-a20d-fde49c3ddc21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb128ff6-5245-4780-a20d-fde49c3ddc21
Content-Type: application/json

--- request body ---
{"handle":"qa-4906516c3654","password":"****"}

--- response: 200 in 54 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb128ff6-5245-4780-a20d-fde49c3ddc21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55c3118c-e09d-4e1b-b3af-055276646ba3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e98e4a3a-08f6-4dd8-8f4d-064cdfe047a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e98e4a3a-08f6-4dd8-8f4d-064cdfe047a2
Content-Type: application/json

--- response: 204 in 47 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e98e4a3a-08f6-4dd8-8f4d-064cdfe047a2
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
correlation: qa-5bf530ca-0456-4fbe-baeb-5053a4e19796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bf530ca-0456-4fbe-baeb-5053a4e19796
Content-Type: application/json

--- request body ---
{"handle":"qa-4906516c3654","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bf530ca-0456-4fbe-baeb-5053a4e19796
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5bf530ca-0456-4fbe-baeb-5053a4e19796"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-718f1471-476b-4292-8733-b262a6811c75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-718f1471-476b-4292-8733-b262a6811c75
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-718f1471-476b-4292-8733-b262a6811c75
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
correlation: qa-3364a60d-10b8-454f-94c4-4d580a6509d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3364a60d-10b8-454f-94c4-4d580a6509d8
Content-Type: application/json

--- request body ---
{"handle":"qa-c6a68c23b510","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3364a60d-10b8-454f-94c4-4d580a6509d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3364a60d-10b8-454f-94c4-4d580a6509d8"}
```
