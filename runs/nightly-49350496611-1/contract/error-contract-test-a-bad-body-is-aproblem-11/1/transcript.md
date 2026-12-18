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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-2c3220f9-5faf-4114-a872-9e65c272ddd0` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-236e64d5-1474-4954-91d7-5776b1de4803` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-df59a3c5-f01f-4714-9e92-5c93728d373b` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-2aadf325-af4e-4f70-ad2b-7646b87fee29` |
| 5 | `POST /v1/conversations` | 422 | 19 | `qa-dcde9a73-e775-4fd9-862e-e5b43b3e4e93` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-a129bcc5-4300-4db4-a2c7-9c958f2d90b0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-3596d4f0-29af-41e4-938b-81047f5aa7b9` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-9f50c0dc-b8fd-4304-a351-fbf15249f2a2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-af5cf39f-62b4-43d3-a7cd-5bde7a9c4f10` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-c6c10980-df0d-4238-997b-d6be47e69d06` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2c3220f9-5faf-4114-a872-9e65c272ddd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c3220f9-5faf-4114-a872-9e65c272ddd0
Content-Type: application/json

--- request body ---
{"handle":"qa-56e4cd05d979","displayName":"QA 56e4cd05d979","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c3220f9-5faf-4114-a872-9e65c272ddd0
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
Location: /v1/accounts/qa-56e4cd05d979
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a072091d-752b-45d0-822b-6eee22784102","handle":"qa-56e4cd05d979","displayName":"QA 56e4cd05d979","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.436115174Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-236e64d5-1474-4954-91d7-5776b1de4803

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-236e64d5-1474-4954-91d7-5776b1de4803
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2c4439ca12","displayName":"QA cd2c4439ca12","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-236e64d5-1474-4954-91d7-5776b1de4803
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Location: /v1/accounts/qa-cd2c4439ca12
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e94fef9-33dc-4c76-85cf-861a43b643bd","handle":"qa-cd2c4439ca12","displayName":"QA cd2c4439ca12","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.470271849Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-df59a3c5-f01f-4714-9e92-5c93728d373b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df59a3c5-f01f-4714-9e92-5c93728d373b
Content-Type: application/json

--- request body ---
{"handle":"qa-56e4cd05d979","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-df59a3c5-f01f-4714-9e92-5c93728d373b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a072091d-752b-45d0-822b-6eee22784102"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2aadf325-af4e-4f70-ad2b-7646b87fee29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2aadf325-af4e-4f70-ad2b-7646b87fee29
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd2c4439ca12","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2aadf325-af4e-4f70-ad2b-7646b87fee29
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
Location: /v1/conversations/cnv_1741cf26-cf69-4582-9680-dbda10df379b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1741cf26-cf69-4582-9680-dbda10df379b","subject":"Error contract","status":"open","region":"eu","participants":["qa-56e4cd05d979","qa-cd2c4439ca12"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.533648565Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-dcde9a73-e775-4fd9-862e-e5b43b3e4e93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcde9a73-e775-4fd9-862e-e5b43b3e4e93
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd2c4439ca12","subject":" ","message":"Hi"}

--- response: 422 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dcde9a73-e775-4fd9-862e-e5b43b3e4e93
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-dcde9a73-e775-4fd9-862e-e5b43b3e4e93","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a129bcc5-4300-4db4-a2c7-9c958f2d90b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a129bcc5-4300-4db4-a2c7-9c958f2d90b0
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2c4439ca12","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a129bcc5-4300-4db4-a2c7-9c958f2d90b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e94fef9-33dc-4c76-85cf-861a43b643bd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3596d4f0-29af-41e4-938b-81047f5aa7b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3596d4f0-29af-41e4-938b-81047f5aa7b9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3596d4f0-29af-41e4-938b-81047f5aa7b9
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
correlation: qa-9f50c0dc-b8fd-4304-a351-fbf15249f2a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f50c0dc-b8fd-4304-a351-fbf15249f2a2
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2c4439ca12","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f50c0dc-b8fd-4304-a351-fbf15249f2a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f50c0dc-b8fd-4304-a351-fbf15249f2a2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af5cf39f-62b4-43d3-a7cd-5bde7a9c4f10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af5cf39f-62b4-43d3-a7cd-5bde7a9c4f10
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af5cf39f-62b4-43d3-a7cd-5bde7a9c4f10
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
correlation: qa-c6c10980-df0d-4238-997b-d6be47e69d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6c10980-df0d-4238-997b-d6be47e69d06
Content-Type: application/json

--- request body ---
{"handle":"qa-56e4cd05d979","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6c10980-df0d-4238-997b-d6be47e69d06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c6c10980-df0d-4238-997b-d6be47e69d06"}
```
