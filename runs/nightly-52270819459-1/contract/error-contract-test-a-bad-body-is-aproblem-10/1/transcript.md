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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-95fc8bb4-0be2-4277-a8fd-5fb9f69a74ee` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-13d9de7a-4dcf-495e-83fe-c9ab85926381` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-413b8eb6-5d41-4def-9e99-066481a88092` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-7de11ab0-2cdb-4b25-a9a8-ebd202036ee4` |
| 5 | `POST /v1/conversations` | 415 | 9 | `qa-fb8bf4f0-f36a-4930-9dff-3652dfa2b3e9` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-26b7de8f-dc24-49da-8b43-e7abf22ee956` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f7221f20-5be7-4fc1-af8a-01868ab86096` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-2c66a3f1-1483-4604-882f-7e4cc323630a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-bc9c186a-d752-4958-bc94-148a40eba964` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-21062c4b-9bde-43cb-80d1-24719536bcd5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-95fc8bb4-0be2-4277-a8fd-5fb9f69a74ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95fc8bb4-0be2-4277-a8fd-5fb9f69a74ee
Content-Type: application/json

--- request body ---
{"handle":"qa-467fd3ec65e3","displayName":"QA 467fd3ec65e3","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-95fc8bb4-0be2-4277-a8fd-5fb9f69a74ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-467fd3ec65e3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf4a9e92-b5f8-4ed9-ab31-3e443ebf2117","handle":"qa-467fd3ec65e3","displayName":"QA 467fd3ec65e3","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.322590704Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-13d9de7a-4dcf-495e-83fe-c9ab85926381

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13d9de7a-4dcf-495e-83fe-c9ab85926381
Content-Type: application/json

--- request body ---
{"handle":"qa-aa3a032d0e67","displayName":"QA aa3a032d0e67","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-13d9de7a-4dcf-495e-83fe-c9ab85926381
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Location: /v1/accounts/qa-aa3a032d0e67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0a07a80c-f28d-4c2c-8641-3c86013a3ef0","handle":"qa-aa3a032d0e67","displayName":"QA aa3a032d0e67","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.378924614Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-413b8eb6-5d41-4def-9e99-066481a88092

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-413b8eb6-5d41-4def-9e99-066481a88092
Content-Type: application/json

--- request body ---
{"handle":"qa-467fd3ec65e3","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-413b8eb6-5d41-4def-9e99-066481a88092
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf4a9e92-b5f8-4ed9-ab31-3e443ebf2117"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7de11ab0-2cdb-4b25-a9a8-ebd202036ee4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7de11ab0-2cdb-4b25-a9a8-ebd202036ee4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-aa3a032d0e67","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7de11ab0-2cdb-4b25-a9a8-ebd202036ee4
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
Location: /v1/conversations/cnv_fdbee124-367c-4e07-9dca-0ec90ad3d172
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fdbee124-367c-4e07-9dca-0ec90ad3d172","subject":"Error contract","status":"open","region":"eu","participants":["qa-467fd3ec65e3","qa-aa3a032d0e67"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.493279376Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-fb8bf4f0-f36a-4930-9dff-3652dfa2b3e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb8bf4f0-f36a-4930-9dff-3652dfa2b3e9
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb8bf4f0-f36a-4930-9dff-3652dfa2b3e9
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-fb8bf4f0-f36a-4930-9dff-3652dfa2b3e9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-26b7de8f-dc24-49da-8b43-e7abf22ee956

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b7de8f-dc24-49da-8b43-e7abf22ee956
Content-Type: application/json

--- request body ---
{"handle":"qa-aa3a032d0e67","password":"****"}

--- response: 200 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-26b7de8f-dc24-49da-8b43-e7abf22ee956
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0a07a80c-f28d-4c2c-8641-3c86013a3ef0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7221f20-5be7-4fc1-af8a-01868ab86096

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7221f20-5be7-4fc1-af8a-01868ab86096
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7221f20-5be7-4fc1-af8a-01868ab86096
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
correlation: qa-2c66a3f1-1483-4604-882f-7e4cc323630a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c66a3f1-1483-4604-882f-7e4cc323630a
Content-Type: application/json

--- request body ---
{"handle":"qa-aa3a032d0e67","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c66a3f1-1483-4604-882f-7e4cc323630a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c66a3f1-1483-4604-882f-7e4cc323630a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc9c186a-d752-4958-bc94-148a40eba964

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc9c186a-d752-4958-bc94-148a40eba964
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc9c186a-d752-4958-bc94-148a40eba964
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
correlation: qa-21062c4b-9bde-43cb-80d1-24719536bcd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21062c4b-9bde-43cb-80d1-24719536bcd5
Content-Type: application/json

--- request body ---
{"handle":"qa-467fd3ec65e3","password":"****"}

--- response: 401 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21062c4b-9bde-43cb-80d1-24719536bcd5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21062c4b-9bde-43cb-80d1-24719536bcd5"}
```
