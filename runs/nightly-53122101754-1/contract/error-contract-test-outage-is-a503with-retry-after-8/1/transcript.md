# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-3ad4f5f0-4610-4357-9512-aeec7f7416bb` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-b8499e6b-f64e-4441-90dc-399124390187` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-e1e37bae-24bd-43dc-ab55-788f7e4702c4` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-97f650e9-2def-4bdb-ad3a-2bf566260130` |
| 5 | `GET /v1/conversations/{id}` | 503 | 6 | `qa-7fd1168f-24d6-471b-ad7b-8d46709130ca` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-71b75e90-532c-4276-8dd7-353ff3ff50ee` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-8fe83cac-31e8-4713-a7cf-9a5e5fc4df67` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-88c242bf-42fd-4761-8b9e-7f715aefa532` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f5a8928e-4673-4169-b6f4-72a4fefe7dc4` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-04212ff0-7245-4e40-a024-4aebc07c24e0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3ad4f5f0-4610-4357-9512-aeec7f7416bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ad4f5f0-4610-4357-9512-aeec7f7416bb
Content-Type: application/json

--- request body ---
{"handle":"qa-7d050e7c2c54","displayName":"QA 7d050e7c2c54","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ad4f5f0-4610-4357-9512-aeec7f7416bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Location: /v1/accounts/qa-7d050e7c2c54
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d36ef6ae-1973-48ef-8cea-7dfcd55310e2","handle":"qa-7d050e7c2c54","displayName":"QA 7d050e7c2c54","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.383225038Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b8499e6b-f64e-4441-90dc-399124390187

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8499e6b-f64e-4441-90dc-399124390187
Content-Type: application/json

--- request body ---
{"handle":"qa-b3c3637f1aab","displayName":"QA b3c3637f1aab","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8499e6b-f64e-4441-90dc-399124390187
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Location: /v1/accounts/qa-b3c3637f1aab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b4e6e82-efdd-42af-a31a-6b07476b2054","handle":"qa-b3c3637f1aab","displayName":"QA b3c3637f1aab","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.426641772Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1e37bae-24bd-43dc-ab55-788f7e4702c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1e37bae-24bd-43dc-ab55-788f7e4702c4
Content-Type: application/json

--- request body ---
{"handle":"qa-7d050e7c2c54","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1e37bae-24bd-43dc-ab55-788f7e4702c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d36ef6ae-1973-48ef-8cea-7dfcd55310e2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-97f650e9-2def-4bdb-ad3a-2bf566260130

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97f650e9-2def-4bdb-ad3a-2bf566260130
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b3c3637f1aab","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-97f650e9-2def-4bdb-ad3a-2bf566260130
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
Location: /v1/conversations/cnv_e7e34413-0224-449a-8b0e-e7f9ed0bc5c1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e7e34413-0224-449a-8b0e-e7f9ed0bc5c1","subject":"Error contract","status":"open","region":"eu","participants":["qa-7d050e7c2c54","qa-b3c3637f1aab"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.503530777Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_e7e34413-0224-449a-8b0e-e7f9ed0bc5c1
correlation: qa-7fd1168f-24d6-471b-ad7b-8d46709130ca

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 55733291-1dcf-43a3-becb-97dce98f3fc1
X-Correlation-Id: qa-7fd1168f-24d6-471b-ad7b-8d46709130ca
Content-Type: application/json

--- response: 503 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7fd1168f-24d6-471b-ad7b-8d46709130ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_e7e34413-0224-449a-8b0e-e7f9ed0bc5c1","correlationId":"qa-7fd1168f-24d6-471b-ad7b-8d46709130ca"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-71b75e90-532c-4276-8dd7-353ff3ff50ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71b75e90-532c-4276-8dd7-353ff3ff50ee
Content-Type: application/json

--- request body ---
{"handle":"qa-b3c3637f1aab","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-71b75e90-532c-4276-8dd7-353ff3ff50ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b4e6e82-efdd-42af-a31a-6b07476b2054"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8fe83cac-31e8-4713-a7cf-9a5e5fc4df67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fe83cac-31e8-4713-a7cf-9a5e5fc4df67
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8fe83cac-31e8-4713-a7cf-9a5e5fc4df67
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
correlation: qa-88c242bf-42fd-4761-8b9e-7f715aefa532

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88c242bf-42fd-4761-8b9e-7f715aefa532
Content-Type: application/json

--- request body ---
{"handle":"qa-b3c3637f1aab","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88c242bf-42fd-4761-8b9e-7f715aefa532
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88c242bf-42fd-4761-8b9e-7f715aefa532"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f5a8928e-4673-4169-b6f4-72a4fefe7dc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5a8928e-4673-4169-b6f4-72a4fefe7dc4
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f5a8928e-4673-4169-b6f4-72a4fefe7dc4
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
correlation: qa-04212ff0-7245-4e40-a024-4aebc07c24e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04212ff0-7245-4e40-a024-4aebc07c24e0
Content-Type: application/json

--- request body ---
{"handle":"qa-7d050e7c2c54","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04212ff0-7245-4e40-a024-4aebc07c24e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-04212ff0-7245-4e40-a024-4aebc07c24e0"}
```
