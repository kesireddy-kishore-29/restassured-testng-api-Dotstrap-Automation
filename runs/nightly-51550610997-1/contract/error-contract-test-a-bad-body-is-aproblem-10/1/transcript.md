# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-2507a3b7-c11d-41f5-ada0-043368af64ba` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-d6f515b1-723c-4c0f-b6b0-5211a0172e70` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-95201b5a-ecde-404b-baa8-d1c956346203` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-798592e0-e4cc-480d-888d-e296f9ff0ca2` |
| 5 | `POST /v1/conversations` | 415 | 13 | `qa-5d860ca8-84c0-4c13-a2de-10315a95251b` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-a19a1309-03c2-4f5d-89e6-ca55a7f76210` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-04d612fc-8fac-4e7b-aa37-fc78de213bd8` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-c8354788-2012-4fb0-8308-06826ded3f14` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-fc7f1f09-4f41-4b35-b631-457268f6ce3f` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-c51532d4-9894-4ebe-aa22-a78d13d1af03` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2507a3b7-c11d-41f5-ada0-043368af64ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2507a3b7-c11d-41f5-ada0-043368af64ba
Content-Type: application/json

--- request body ---
{"handle":"qa-cdae6d57744a","displayName":"QA cdae6d57744a","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2507a3b7-c11d-41f5-ada0-043368af64ba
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
Location: /v1/accounts/qa-cdae6d57744a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d19052c3-ea45-4333-9d91-09523b1354a6","handle":"qa-cdae6d57744a","displayName":"QA cdae6d57744a","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.227695644Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d6f515b1-723c-4c0f-b6b0-5211a0172e70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6f515b1-723c-4c0f-b6b0-5211a0172e70
Content-Type: application/json

--- request body ---
{"handle":"qa-3fa28d49cb57","displayName":"QA 3fa28d49cb57","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6f515b1-723c-4c0f-b6b0-5211a0172e70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Location: /v1/accounts/qa-3fa28d49cb57
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f996e689-eeb5-4a7b-b2e0-c94083f10296","handle":"qa-3fa28d49cb57","displayName":"QA 3fa28d49cb57","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.259233942Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-95201b5a-ecde-404b-baa8-d1c956346203

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95201b5a-ecde-404b-baa8-d1c956346203
Content-Type: application/json

--- request body ---
{"handle":"qa-cdae6d57744a","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-95201b5a-ecde-404b-baa8-d1c956346203
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d19052c3-ea45-4333-9d91-09523b1354a6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-798592e0-e4cc-480d-888d-e296f9ff0ca2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-798592e0-e4cc-480d-888d-e296f9ff0ca2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3fa28d49cb57","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-798592e0-e4cc-480d-888d-e296f9ff0ca2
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
Location: /v1/conversations/cnv_4809a2c3-1b65-4b5f-94fe-6f3f3e9d3b38
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4809a2c3-1b65-4b5f-94fe-6f3f3e9d3b38","subject":"Error contract","status":"open","region":"eu","participants":["qa-cdae6d57744a","qa-3fa28d49cb57"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.355662051Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5d860ca8-84c0-4c13-a2de-10315a95251b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d860ca8-84c0-4c13-a2de-10315a95251b
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d860ca8-84c0-4c13-a2de-10315a95251b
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-5d860ca8-84c0-4c13-a2de-10315a95251b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a19a1309-03c2-4f5d-89e6-ca55a7f76210

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a19a1309-03c2-4f5d-89e6-ca55a7f76210
Content-Type: application/json

--- request body ---
{"handle":"qa-3fa28d49cb57","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a19a1309-03c2-4f5d-89e6-ca55a7f76210
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f996e689-eeb5-4a7b-b2e0-c94083f10296"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-04d612fc-8fac-4e7b-aa37-fc78de213bd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04d612fc-8fac-4e7b-aa37-fc78de213bd8
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-04d612fc-8fac-4e7b-aa37-fc78de213bd8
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
correlation: qa-c8354788-2012-4fb0-8308-06826ded3f14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8354788-2012-4fb0-8308-06826ded3f14
Content-Type: application/json

--- request body ---
{"handle":"qa-3fa28d49cb57","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8354788-2012-4fb0-8308-06826ded3f14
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c8354788-2012-4fb0-8308-06826ded3f14"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fc7f1f09-4f41-4b35-b631-457268f6ce3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc7f1f09-4f41-4b35-b631-457268f6ce3f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fc7f1f09-4f41-4b35-b631-457268f6ce3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c51532d4-9894-4ebe-aa22-a78d13d1af03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c51532d4-9894-4ebe-aa22-a78d13d1af03
Content-Type: application/json

--- request body ---
{"handle":"qa-cdae6d57744a","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c51532d4-9894-4ebe-aa22-a78d13d1af03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c51532d4-9894-4ebe-aa22-a78d13d1af03"}
```
