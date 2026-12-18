# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-f914a6e0-444d-44a0-86b0-291912e273d6` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-f72981f6-0605-440f-9e75-cf6ffc0114fe` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-5354baf2-f4cc-49a9-8e7b-c2372557cee9` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-1754f9e3-acfb-491b-a0fd-4e7728ad0760` |
| 5 | `POST /v1/auth/token` | 422 | 52 | `qa-c71f659c-208b-4b07-9f37-4f76925b33b6` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-441f4356-bc63-4c0b-a2f5-f9722dbc2737` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-67bf79d8-4fe0-4b05-9ee1-4a70a9b66712` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-7dfe342b-81e2-492b-9c69-9ebf1e73391e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 90 | `qa-6fd700cf-6adc-4cbd-a113-eb0da182093d` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-e02e8e92-ed00-45db-a624-89ac142dd3a3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f914a6e0-444d-44a0-86b0-291912e273d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f914a6e0-444d-44a0-86b0-291912e273d6
Content-Type: application/json

--- request body ---
{"handle":"qa-cf254d07bfaf","displayName":"QA cf254d07bfaf","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-f914a6e0-444d-44a0-86b0-291912e273d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-cf254d07bfaf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76c93b85-f084-4c1a-8a93-da52eaeef235","handle":"qa-cf254d07bfaf","displayName":"QA cf254d07bfaf","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.294335515Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f72981f6-0605-440f-9e75-cf6ffc0114fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f72981f6-0605-440f-9e75-cf6ffc0114fe
Content-Type: application/json

--- request body ---
{"handle":"qa-a6dfd7d96c0d","displayName":"QA a6dfd7d96c0d","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-f72981f6-0605-440f-9e75-cf6ffc0114fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-a6dfd7d96c0d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a0e7ad1-42ca-4729-aefb-ef112ea9cb38","handle":"qa-a6dfd7d96c0d","displayName":"QA a6dfd7d96c0d","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.365077635Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5354baf2-f4cc-49a9-8e7b-c2372557cee9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5354baf2-f4cc-49a9-8e7b-c2372557cee9
Content-Type: application/json

--- request body ---
{"handle":"qa-cf254d07bfaf","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5354baf2-f4cc-49a9-8e7b-c2372557cee9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76c93b85-f084-4c1a-8a93-da52eaeef235"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1754f9e3-acfb-491b-a0fd-4e7728ad0760

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1754f9e3-acfb-491b-a0fd-4e7728ad0760
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a6dfd7d96c0d","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-1754f9e3-acfb-491b-a0fd-4e7728ad0760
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
Location: /v1/conversations/cnv_0106702a-e240-4ab3-8c0c-a4697f4b75b9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0106702a-e240-4ab3-8c0c-a4697f4b75b9","subject":"Error contract","status":"open","region":"eu","participants":["qa-cf254d07bfaf","qa-a6dfd7d96c0d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.504459461Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c71f659c-208b-4b07-9f37-4f76925b33b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c71f659c-208b-4b07-9f37-4f76925b33b6
Content-Type: application/json

--- request body ---
{"handle":"qa-cf254d07bfaf","password":"****","ttlSeconds":0}

--- response: 422 in 52 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c71f659c-208b-4b07-9f37-4f76925b33b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-c71f659c-208b-4b07-9f37-4f76925b33b6","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-441f4356-bc63-4c0b-a2f5-f9722dbc2737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-441f4356-bc63-4c0b-a2f5-f9722dbc2737
Content-Type: application/json

--- request body ---
{"handle":"qa-a6dfd7d96c0d","password":"****"}

--- response: 200 in 65 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-441f4356-bc63-4c0b-a2f5-f9722dbc2737
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a0e7ad1-42ca-4729-aefb-ef112ea9cb38"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67bf79d8-4fe0-4b05-9ee1-4a70a9b66712

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67bf79d8-4fe0-4b05-9ee1-4a70a9b66712
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-67bf79d8-4fe0-4b05-9ee1-4a70a9b66712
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
correlation: qa-7dfe342b-81e2-492b-9c69-9ebf1e73391e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dfe342b-81e2-492b-9c69-9ebf1e73391e
Content-Type: application/json

--- request body ---
{"handle":"qa-a6dfd7d96c0d","password":"****"}

--- response: 401 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7dfe342b-81e2-492b-9c69-9ebf1e73391e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7dfe342b-81e2-492b-9c69-9ebf1e73391e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6fd700cf-6adc-4cbd-a113-eb0da182093d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fd700cf-6adc-4cbd-a113-eb0da182093d
Content-Type: application/json

--- response: 204 in 90 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6fd700cf-6adc-4cbd-a113-eb0da182093d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e02e8e92-ed00-45db-a624-89ac142dd3a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e02e8e92-ed00-45db-a624-89ac142dd3a3
Content-Type: application/json

--- request body ---
{"handle":"qa-cf254d07bfaf","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e02e8e92-ed00-45db-a624-89ac142dd3a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e02e8e92-ed00-45db-a624-89ac142dd3a3"}
```
