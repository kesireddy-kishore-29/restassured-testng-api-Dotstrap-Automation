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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-f04c4009-9d7f-4220-b465-df66cee96edc` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-bb3cabd6-107a-404f-856b-a96a5ac96ef2` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-296791ed-df5f-4441-95d0-22522e359699` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-1ac01443-7544-46b9-b03b-f9666983c872` |
| 5 | `POST /v1/conversations` | 415 | 16 | `qa-b0d07a66-7dfe-4183-b058-9b824b1e0d13` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-77609dae-2eaa-4aea-8a6a-6f07326b7a85` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-7519dc01-5f98-426c-9218-3194d43df721` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-8db87e56-0e87-47cf-be1b-3e8afa0e2970` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-28ecce7a-abe1-43a5-8144-c690bf7c7fd4` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-06e3b02d-53ba-40ca-8382-98135b081376` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f04c4009-9d7f-4220-b465-df66cee96edc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f04c4009-9d7f-4220-b465-df66cee96edc
Content-Type: application/json

--- request body ---
{"handle":"qa-32a6fb48f942","displayName":"QA 32a6fb48f942","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f04c4009-9d7f-4220-b465-df66cee96edc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Location: /v1/accounts/qa-32a6fb48f942
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1219d4e0-0d3e-4a5b-8fba-f7cb4517148b","handle":"qa-32a6fb48f942","displayName":"QA 32a6fb48f942","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.569262777Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bb3cabd6-107a-404f-856b-a96a5ac96ef2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb3cabd6-107a-404f-856b-a96a5ac96ef2
Content-Type: application/json

--- request body ---
{"handle":"qa-a56ff1384af0","displayName":"QA a56ff1384af0","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb3cabd6-107a-404f-856b-a96a5ac96ef2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Location: /v1/accounts/qa-a56ff1384af0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03ee7a8c-f085-4fd9-a97e-cf0211461d9f","handle":"qa-a56ff1384af0","displayName":"QA a56ff1384af0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.635011847Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-296791ed-df5f-4441-95d0-22522e359699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-296791ed-df5f-4441-95d0-22522e359699
Content-Type: application/json

--- request body ---
{"handle":"qa-32a6fb48f942","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-296791ed-df5f-4441-95d0-22522e359699
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1219d4e0-0d3e-4a5b-8fba-f7cb4517148b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1ac01443-7544-46b9-b03b-f9666983c872

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ac01443-7544-46b9-b03b-f9666983c872
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a56ff1384af0","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ac01443-7544-46b9-b03b-f9666983c872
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
Location: /v1/conversations/cnv_a2adc07b-680a-4aac-8fdb-10d68579a90f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a2adc07b-680a-4aac-8fdb-10d68579a90f","subject":"Error contract","status":"open","region":"eu","participants":["qa-32a6fb48f942","qa-a56ff1384af0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.677494710Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b0d07a66-7dfe-4183-b058-9b824b1e0d13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0d07a66-7dfe-4183-b058-9b824b1e0d13
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0d07a66-7dfe-4183-b058-9b824b1e0d13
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-b0d07a66-7dfe-4183-b058-9b824b1e0d13"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-77609dae-2eaa-4aea-8a6a-6f07326b7a85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77609dae-2eaa-4aea-8a6a-6f07326b7a85
Content-Type: application/json

--- request body ---
{"handle":"qa-a56ff1384af0","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-77609dae-2eaa-4aea-8a6a-6f07326b7a85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03ee7a8c-f085-4fd9-a97e-cf0211461d9f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7519dc01-5f98-426c-9218-3194d43df721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7519dc01-5f98-426c-9218-3194d43df721
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7519dc01-5f98-426c-9218-3194d43df721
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
correlation: qa-8db87e56-0e87-47cf-be1b-3e8afa0e2970

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8db87e56-0e87-47cf-be1b-3e8afa0e2970
Content-Type: application/json

--- request body ---
{"handle":"qa-a56ff1384af0","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8db87e56-0e87-47cf-be1b-3e8afa0e2970
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8db87e56-0e87-47cf-be1b-3e8afa0e2970"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28ecce7a-abe1-43a5-8144-c690bf7c7fd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28ecce7a-abe1-43a5-8144-c690bf7c7fd4
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28ecce7a-abe1-43a5-8144-c690bf7c7fd4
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
correlation: qa-06e3b02d-53ba-40ca-8382-98135b081376

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06e3b02d-53ba-40ca-8382-98135b081376
Content-Type: application/json

--- request body ---
{"handle":"qa-32a6fb48f942","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06e3b02d-53ba-40ca-8382-98135b081376
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06e3b02d-53ba-40ca-8382-98135b081376"}
```
