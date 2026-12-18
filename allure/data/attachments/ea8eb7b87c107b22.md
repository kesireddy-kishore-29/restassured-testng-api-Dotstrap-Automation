# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-2fdedbd9-d30f-4922-8461-dc8e5460f611` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-7b93f72a-566e-447e-bec5-d01c61ed00b5` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-7903fde8-dcc7-4b96-a9d0-5aa309d0113c` |
| 4 | `POST /v1/conversations` | 201 | 3 | `qa-7e30cd9e-2fa5-422e-bb9b-36ee71136311` |
| 5 | `POST /v1/conversations` | 422 | 3 | `qa-3954f3a8-b6b1-4321-9ced-672a2bc297c2` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-a6c4b350-b651-46ac-8620-c0950150626b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-366bbaf5-c401-421d-a713-d4662ea1ef01` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-b19eefe3-7fb6-445c-aa53-e5cbebaebdea` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-d84240ed-f25f-4d3b-b37c-300130c2f871` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-fef0aab4-9518-4731-a3b0-dd62c88ef6e2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2fdedbd9-d30f-4922-8461-dc8e5460f611

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fdedbd9-d30f-4922-8461-dc8e5460f611
Content-Type: application/json

--- request body ---
{"handle":"qa-4e4cedbfdaf6","displayName":"QA 4e4cedbfdaf6","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fdedbd9-d30f-4922-8461-dc8e5460f611
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Location: /v1/accounts/qa-4e4cedbfdaf6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac97bfd8-c3ef-4a79-a774-233352f4b504","handle":"qa-4e4cedbfdaf6","displayName":"QA 4e4cedbfdaf6","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.238597085Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7b93f72a-566e-447e-bec5-d01c61ed00b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b93f72a-566e-447e-bec5-d01c61ed00b5
Content-Type: application/json

--- request body ---
{"handle":"qa-e796a1395110","displayName":"QA e796a1395110","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b93f72a-566e-447e-bec5-d01c61ed00b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Location: /v1/accounts/qa-e796a1395110
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6d807848-bf12-4117-87b3-046999d410f3","handle":"qa-e796a1395110","displayName":"QA e796a1395110","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.287781747Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7903fde8-dcc7-4b96-a9d0-5aa309d0113c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7903fde8-dcc7-4b96-a9d0-5aa309d0113c
Content-Type: application/json

--- request body ---
{"handle":"qa-4e4cedbfdaf6","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7903fde8-dcc7-4b96-a9d0-5aa309d0113c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac97bfd8-c3ef-4a79-a774-233352f4b504"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7e30cd9e-2fa5-422e-bb9b-36ee71136311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e30cd9e-2fa5-422e-bb9b-36ee71136311
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e796a1395110","subject":"Error contract","message":"Hi"}

--- response: 201 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e30cd9e-2fa5-422e-bb9b-36ee71136311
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
Location: /v1/conversations/cnv_6d6f2d9c-f37b-4beb-add8-5d5cb720a177
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6d6f2d9c-f37b-4beb-add8-5d5cb720a177","subject":"Error contract","status":"open","region":"eu","participants":["qa-4e4cedbfdaf6","qa-e796a1395110"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.327752534Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3954f3a8-b6b1-4321-9ced-672a2bc297c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3954f3a8-b6b1-4321-9ced-672a2bc297c2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e796a1395110","subject":" ","message":"Hi"}

--- response: 422 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3954f3a8-b6b1-4321-9ced-672a2bc297c2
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-3954f3a8-b6b1-4321-9ced-672a2bc297c2","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a6c4b350-b651-46ac-8620-c0950150626b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6c4b350-b651-46ac-8620-c0950150626b
Content-Type: application/json

--- request body ---
{"handle":"qa-e796a1395110","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6c4b350-b651-46ac-8620-c0950150626b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6d807848-bf12-4117-87b3-046999d410f3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-366bbaf5-c401-421d-a713-d4662ea1ef01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-366bbaf5-c401-421d-a713-d4662ea1ef01
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-366bbaf5-c401-421d-a713-d4662ea1ef01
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
correlation: qa-b19eefe3-7fb6-445c-aa53-e5cbebaebdea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b19eefe3-7fb6-445c-aa53-e5cbebaebdea
Content-Type: application/json

--- request body ---
{"handle":"qa-e796a1395110","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b19eefe3-7fb6-445c-aa53-e5cbebaebdea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b19eefe3-7fb6-445c-aa53-e5cbebaebdea"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d84240ed-f25f-4d3b-b37c-300130c2f871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d84240ed-f25f-4d3b-b37c-300130c2f871
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d84240ed-f25f-4d3b-b37c-300130c2f871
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
correlation: qa-fef0aab4-9518-4731-a3b0-dd62c88ef6e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fef0aab4-9518-4731-a3b0-dd62c88ef6e2
Content-Type: application/json

--- request body ---
{"handle":"qa-4e4cedbfdaf6","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fef0aab4-9518-4731-a3b0-dd62c88ef6e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fef0aab4-9518-4731-a3b0-dd62c88ef6e2"}
```
