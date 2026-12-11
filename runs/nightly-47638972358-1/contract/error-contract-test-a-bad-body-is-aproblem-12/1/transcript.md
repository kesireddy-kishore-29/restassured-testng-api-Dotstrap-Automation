# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-15d1d60a-b79d-4ae6-a537-35af0078e63d` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-b611f207-1f65-4607-b4ed-1b32f64c605e` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-8444a9aa-148f-4538-b05b-b50f7379dea5` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-719b2681-583b-4c1c-901f-4b0136de6d0d` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 17 | `qa-94525aa6-d8d5-4106-9e7f-367414c13bd5` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-1b601c64-5d69-439b-ba9c-11cb6c8fcd0e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-571852dc-5f25-45dc-8d4d-7c66419fbc85` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-aa7ab2f5-1e57-400d-acdc-bfa63fd120b4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-bb9b526d-b1c9-40ea-9cb4-6f8fb2d5edbe` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-e7a005e5-34bd-45ac-b1cd-d39eefe4fe96` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-15d1d60a-b79d-4ae6-a537-35af0078e63d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15d1d60a-b79d-4ae6-a537-35af0078e63d
Content-Type: application/json

--- request body ---
{"handle":"qa-b978dd4fecf2","displayName":"QA b978dd4fecf2","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-15d1d60a-b79d-4ae6-a537-35af0078e63d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Location: /v1/accounts/qa-b978dd4fecf2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f6330ef-a2d8-4be6-89ca-66000ad81b3c","handle":"qa-b978dd4fecf2","displayName":"QA b978dd4fecf2","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.048805875Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b611f207-1f65-4607-b4ed-1b32f64c605e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b611f207-1f65-4607-b4ed-1b32f64c605e
Content-Type: application/json

--- request body ---
{"handle":"qa-716f504b8b04","displayName":"QA 716f504b8b04","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b611f207-1f65-4607-b4ed-1b32f64c605e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Location: /v1/accounts/qa-716f504b8b04
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62e735ae-1b88-43c6-b0a6-95c1a4617e20","handle":"qa-716f504b8b04","displayName":"QA 716f504b8b04","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.083844960Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8444a9aa-148f-4538-b05b-b50f7379dea5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8444a9aa-148f-4538-b05b-b50f7379dea5
Content-Type: application/json

--- request body ---
{"handle":"qa-b978dd4fecf2","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-8444a9aa-148f-4538-b05b-b50f7379dea5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f6330ef-a2d8-4be6-89ca-66000ad81b3c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-719b2681-583b-4c1c-901f-4b0136de6d0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-719b2681-583b-4c1c-901f-4b0136de6d0d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-716f504b8b04","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-719b2681-583b-4c1c-901f-4b0136de6d0d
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
Location: /v1/conversations/cnv_d2dfa045-62d9-4b8e-ad60-d23b90efcc61
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d2dfa045-62d9-4b8e-ad60-d23b90efcc61","subject":"Error contract","status":"open","region":"eu","participants":["qa-b978dd4fecf2","qa-716f504b8b04"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.169324325Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d2dfa045-62d9-4b8e-ad60-d23b90efcc61/messages
correlation: qa-94525aa6-d8d5-4106-9e7f-367414c13bd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94525aa6-d8d5-4106-9e7f-367414c13bd5
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94525aa6-d8d5-4106-9e7f-367414c13bd5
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_d2dfa045-62d9-4b8e-ad60-d23b90efcc61/messages","correlationId":"qa-94525aa6-d8d5-4106-9e7f-367414c13bd5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1b601c64-5d69-439b-ba9c-11cb6c8fcd0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b601c64-5d69-439b-ba9c-11cb6c8fcd0e
Content-Type: application/json

--- request body ---
{"handle":"qa-716f504b8b04","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b601c64-5d69-439b-ba9c-11cb6c8fcd0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62e735ae-1b88-43c6-b0a6-95c1a4617e20"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-571852dc-5f25-45dc-8d4d-7c66419fbc85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-571852dc-5f25-45dc-8d4d-7c66419fbc85
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-571852dc-5f25-45dc-8d4d-7c66419fbc85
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
correlation: qa-aa7ab2f5-1e57-400d-acdc-bfa63fd120b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa7ab2f5-1e57-400d-acdc-bfa63fd120b4
Content-Type: application/json

--- request body ---
{"handle":"qa-716f504b8b04","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa7ab2f5-1e57-400d-acdc-bfa63fd120b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aa7ab2f5-1e57-400d-acdc-bfa63fd120b4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bb9b526d-b1c9-40ea-9cb4-6f8fb2d5edbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb9b526d-b1c9-40ea-9cb4-6f8fb2d5edbe
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bb9b526d-b1c9-40ea-9cb4-6f8fb2d5edbe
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
correlation: qa-e7a005e5-34bd-45ac-b1cd-d39eefe4fe96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7a005e5-34bd-45ac-b1cd-d39eefe4fe96
Content-Type: application/json

--- request body ---
{"handle":"qa-b978dd4fecf2","password":"****"}

--- response: 401 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7a005e5-34bd-45ac-b1cd-d39eefe4fe96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e7a005e5-34bd-45ac-b1cd-d39eefe4fe96"}
```
