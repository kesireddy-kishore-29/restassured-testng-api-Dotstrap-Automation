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
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-b9b55bf4-00c7-4cd9-a577-f8a44a985036` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-256c7b62-f289-433e-be82-e478ed31f1ad` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-bf0321d8-9aca-4af3-8eb0-ff27d48aaecd` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-5336bf98-d83d-4e3f-940c-6b598555c9be` |
| 5 | `POST /v1/accounts` | 415 | 21 | `qa-bec9d1c7-b5b5-4cb5-adae-cf11abd3b07d` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-4e371832-6f0f-4a7a-9800-5d37af4f72fd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-728f5f92-9ca5-417f-95b6-eb531499e767` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-9baf528a-f379-4d51-bdbd-9a75ef16c43d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-dae0afca-bc20-46b0-9ee9-2fdb6be83ac1` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-6cf76278-3ae5-40ad-8996-a050ab902535` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b9b55bf4-00c7-4cd9-a577-f8a44a985036

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9b55bf4-00c7-4cd9-a577-f8a44a985036
Content-Type: application/json

--- request body ---
{"handle":"qa-4c46ae1a76f1","displayName":"QA 4c46ae1a76f1","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9b55bf4-00c7-4cd9-a577-f8a44a985036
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
Location: /v1/accounts/qa-4c46ae1a76f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_56cd2db8-8d02-4134-88cf-27bccbb6e511","handle":"qa-4c46ae1a76f1","displayName":"QA 4c46ae1a76f1","region":"eu","role":"user","createdAt":"2026-12-07T11:44:50.959054128Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-256c7b62-f289-433e-be82-e478ed31f1ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-256c7b62-f289-433e-be82-e478ed31f1ad
Content-Type: application/json

--- request body ---
{"handle":"qa-11dfeb662761","displayName":"QA 11dfeb662761","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-256c7b62-f289-433e-be82-e478ed31f1ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-11dfeb662761
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b517c383-a675-4832-9085-22414067c65a","handle":"qa-11dfeb662761","displayName":"QA 11dfeb662761","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.037399832Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bf0321d8-9aca-4af3-8eb0-ff27d48aaecd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf0321d8-9aca-4af3-8eb0-ff27d48aaecd
Content-Type: application/json

--- request body ---
{"handle":"qa-4c46ae1a76f1","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf0321d8-9aca-4af3-8eb0-ff27d48aaecd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56cd2db8-8d02-4134-88cf-27bccbb6e511"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5336bf98-d83d-4e3f-940c-6b598555c9be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5336bf98-d83d-4e3f-940c-6b598555c9be
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-11dfeb662761","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-5336bf98-d83d-4e3f-940c-6b598555c9be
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
Location: /v1/conversations/cnv_7313ce6b-5a7d-4ffa-b593-208e819cab2a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7313ce6b-5a7d-4ffa-b593-208e819cab2a","subject":"Error contract","status":"open","region":"eu","participants":["qa-4c46ae1a76f1","qa-11dfeb662761"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.135840245Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-bec9d1c7-b5b5-4cb5-adae-cf11abd3b07d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bec9d1c7-b5b5-4cb5-adae-cf11abd3b07d
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bec9d1c7-b5b5-4cb5-adae-cf11abd3b07d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 7
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-bec9d1c7-b5b5-4cb5-adae-cf11abd3b07d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4e371832-6f0f-4a7a-9800-5d37af4f72fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e371832-6f0f-4a7a-9800-5d37af4f72fd
Content-Type: application/json

--- request body ---
{"handle":"qa-11dfeb662761","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e371832-6f0f-4a7a-9800-5d37af4f72fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b517c383-a675-4832-9085-22414067c65a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-728f5f92-9ca5-417f-95b6-eb531499e767

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-728f5f92-9ca5-417f-95b6-eb531499e767
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-728f5f92-9ca5-417f-95b6-eb531499e767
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
correlation: qa-9baf528a-f379-4d51-bdbd-9a75ef16c43d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9baf528a-f379-4d51-bdbd-9a75ef16c43d
Content-Type: application/json

--- request body ---
{"handle":"qa-11dfeb662761","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9baf528a-f379-4d51-bdbd-9a75ef16c43d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9baf528a-f379-4d51-bdbd-9a75ef16c43d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dae0afca-bc20-46b0-9ee9-2fdb6be83ac1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dae0afca-bc20-46b0-9ee9-2fdb6be83ac1
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dae0afca-bc20-46b0-9ee9-2fdb6be83ac1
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
correlation: qa-6cf76278-3ae5-40ad-8996-a050ab902535

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cf76278-3ae5-40ad-8996-a050ab902535
Content-Type: application/json

--- request body ---
{"handle":"qa-4c46ae1a76f1","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6cf76278-3ae5-40ad-8996-a050ab902535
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6cf76278-3ae5-40ad-8996-a050ab902535"}
```
