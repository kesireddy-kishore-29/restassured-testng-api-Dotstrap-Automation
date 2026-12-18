# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 85 | `qa-a8c79741-bd74-4425-9d16-f2072c3a0e02` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-b01b5271-c690-4805-acb2-e523d902b6e8` |
| 3 | `POST /v1/auth/token` | 200 | 60 | `qa-3f72c7af-df51-46f2-b017-48656b958e89` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-a77fe576-3a80-42da-aa58-df841ca864c8` |
| 5 | `POST /v1/accounts` | 415 | 13 | `qa-adb7b094-13d7-4798-a90b-b3f8675d1d05` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-71b67d9d-5d30-44d6-820c-8d1fdf909a3b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-a5c8fda3-6fd3-490f-9d4b-647559e1a2c5` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-c45d9ea9-9593-4a67-8e76-b731b5579630` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-55dc1566-fc21-4259-a18d-fb9a7333d5c5` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-72db63c9-6663-4bd4-bffe-cba37606679b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a8c79741-bd74-4425-9d16-f2072c3a0e02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8c79741-bd74-4425-9d16-f2072c3a0e02
Content-Type: application/json

--- request body ---
{"handle":"qa-af48df0cd32c","displayName":"QA af48df0cd32c","password":"****","region":"eu"}

--- response: 201 in 85 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8c79741-bd74-4425-9d16-f2072c3a0e02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 7
Location: /v1/accounts/qa-af48df0cd32c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a98b019f-a4a4-469d-bca1-b8befa56d89b","handle":"qa-af48df0cd32c","displayName":"QA af48df0cd32c","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.063267701Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b01b5271-c690-4805-acb2-e523d902b6e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b01b5271-c690-4805-acb2-e523d902b6e8
Content-Type: application/json

--- request body ---
{"handle":"qa-1c317a11ba32","displayName":"QA 1c317a11ba32","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b01b5271-c690-4805-acb2-e523d902b6e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 7
Location: /v1/accounts/qa-1c317a11ba32
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c9e75516-482d-48cf-aabf-2c6604a57a46","handle":"qa-1c317a11ba32","displayName":"QA 1c317a11ba32","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.130994004Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3f72c7af-df51-46f2-b017-48656b958e89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f72c7af-df51-46f2-b017-48656b958e89
Content-Type: application/json

--- request body ---
{"handle":"qa-af48df0cd32c","password":"****"}

--- response: 200 in 60 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f72c7af-df51-46f2-b017-48656b958e89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a98b019f-a4a4-469d-bca1-b8befa56d89b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a77fe576-3a80-42da-aa58-df841ca864c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a77fe576-3a80-42da-aa58-df841ca864c8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1c317a11ba32","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a77fe576-3a80-42da-aa58-df841ca864c8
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
Location: /v1/conversations/cnv_db6c8fc5-49ae-4f77-a885-e2472b5a91d5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_db6c8fc5-49ae-4f77-a885-e2472b5a91d5","subject":"Error contract","status":"open","region":"eu","participants":["qa-af48df0cd32c","qa-1c317a11ba32"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.290165217Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-adb7b094-13d7-4798-a90b-b3f8675d1d05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adb7b094-13d7-4798-a90b-b3f8675d1d05
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-adb7b094-13d7-4798-a90b-b3f8675d1d05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 7
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-adb7b094-13d7-4798-a90b-b3f8675d1d05"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-71b67d9d-5d30-44d6-820c-8d1fdf909a3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71b67d9d-5d30-44d6-820c-8d1fdf909a3b
Content-Type: application/json

--- request body ---
{"handle":"qa-1c317a11ba32","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-71b67d9d-5d30-44d6-820c-8d1fdf909a3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c9e75516-482d-48cf-aabf-2c6604a57a46"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a5c8fda3-6fd3-490f-9d4b-647559e1a2c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5c8fda3-6fd3-490f-9d4b-647559e1a2c5
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a5c8fda3-6fd3-490f-9d4b-647559e1a2c5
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
correlation: qa-c45d9ea9-9593-4a67-8e76-b731b5579630

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c45d9ea9-9593-4a67-8e76-b731b5579630
Content-Type: application/json

--- request body ---
{"handle":"qa-1c317a11ba32","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c45d9ea9-9593-4a67-8e76-b731b5579630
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c45d9ea9-9593-4a67-8e76-b731b5579630"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-55dc1566-fc21-4259-a18d-fb9a7333d5c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55dc1566-fc21-4259-a18d-fb9a7333d5c5
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-55dc1566-fc21-4259-a18d-fb9a7333d5c5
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
correlation: qa-72db63c9-6663-4bd4-bffe-cba37606679b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72db63c9-6663-4bd4-bffe-cba37606679b
Content-Type: application/json

--- request body ---
{"handle":"qa-af48df0cd32c","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72db63c9-6663-4bd4-bffe-cba37606679b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72db63c9-6663-4bd4-bffe-cba37606679b"}
```
