# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 477 | `qa-6a09c0e2-0b0b-48e4-a748-375b8ecc207e` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-befbbfbc-6b12-4de7-abba-336117d6223b` |
| 3 | `POST /v1/accounts` | 201 | 52 | `qa-93aa36bb-c3fa-4ab5-94cf-55fb841e64c3` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-6e5d5df2-ccdb-4c8a-b282-c4527dafe0ed` |
| 5 | `POST /v1/conversations` | 201 | 48 | `qa-940db5f0-db60-4c9c-ab48-91a87e325cb4` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-a0ca5803-9ab8-405b-9510-1bdfdcd09bac` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 23 | `qa-7b769c71-ee53-45e8-bf82-8d6a7d867822` |
| 8 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-25b730ba-91b9-4adc-84c0-d134873242e1` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-a12a7537-a53e-4a12-8bc6-4056929203f9` |
| 10 | `POST /v1/auth/token` | 200 | 83 | `qa-469cb04c-9aa5-4163-acf6-21c7d5f3d8e2` |
| 11 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-3521dd47-d266-4eb3-918f-678dd9b9b7b5` |
| 12 | `POST /v1/auth/token` | 401 | 29 | `qa-bfa9a868-34e1-4b62-9c44-1882b448b9ee` |
| 13 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-336414d3-9d69-4da0-a3f9-132b017fd1fb` |
| 14 | `POST /v1/auth/token` | 401 | 28 | `qa-fe32307c-6816-457e-9897-c03ea47692b9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6a09c0e2-0b0b-48e4-a748-375b8ecc207e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a09c0e2-0b0b-48e4-a748-375b8ecc207e
Content-Type: application/json

--- request body ---
{"handle":"qa-178c20566067","displayName":"QA 178c20566067","password":"****","region":"eu"}

--- response: 201 in 477 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a09c0e2-0b0b-48e4-a748-375b8ecc207e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-178c20566067
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2bf7e0f5-c8b3-49ad-a5c6-cda46b5dbac4","handle":"qa-178c20566067","displayName":"QA 178c20566067","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.971332374Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-befbbfbc-6b12-4de7-abba-336117d6223b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-befbbfbc-6b12-4de7-abba-336117d6223b
Content-Type: application/json

--- request body ---
{"handle":"qa-99ed2e27e6f0","displayName":"QA 99ed2e27e6f0","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-befbbfbc-6b12-4de7-abba-336117d6223b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-99ed2e27e6f0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03792e78-8440-43b3-b5d9-e289989eec51","handle":"qa-99ed2e27e6f0","displayName":"QA 99ed2e27e6f0","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.359099344Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-93aa36bb-c3fa-4ab5-94cf-55fb841e64c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93aa36bb-c3fa-4ab5-94cf-55fb841e64c3
Content-Type: application/json

--- request body ---
{"handle":"qa-7bc47a0b1257","displayName":"QA 7bc47a0b1257","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-93aa36bb-c3fa-4ab5-94cf-55fb841e64c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-7bc47a0b1257
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f400823e-42db-4c39-966d-4ef744123a31","handle":"qa-7bc47a0b1257","displayName":"QA 7bc47a0b1257","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.445982062Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-6e5d5df2-ccdb-4c8a-b282-c4527dafe0ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e5d5df2-ccdb-4c8a-b282-c4527dafe0ed
Content-Type: application/json

--- request body ---
{"handle":"qa-178c20566067","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e5d5df2-ccdb-4c8a-b282-c4527dafe0ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2bf7e0f5-c8b3-49ad-a5c6-cda46b5dbac4"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-940db5f0-db60-4c9c-ab48-91a87e325cb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-940db5f0-db60-4c9c-ab48-91a87e325cb4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-99ed2e27e6f0","subject":"Error contract","message":"Hi"}

--- response: 201 in 48 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-940db5f0-db60-4c9c-ab48-91a87e325cb4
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
Location: /v1/conversations/cnv_b326b932-95fe-4c8c-a98f-8184952a52e5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b326b932-95fe-4c8c-a98f-8184952a52e5","subject":"Error contract","status":"open","region":"eu","participants":["qa-178c20566067","qa-99ed2e27e6f0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.548783469Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a0ca5803-9ab8-405b-9510-1bdfdcd09bac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0ca5803-9ab8-405b-9510-1bdfdcd09bac
Content-Type: application/json

--- request body ---
{"handle":"qa-7bc47a0b1257","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0ca5803-9ab8-405b-9510-1bdfdcd09bac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f400823e-42db-4c39-966d-4ef744123a31"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_b326b932-95fe-4c8c-a98f-8184952a52e5/messages
correlation: qa-7b769c71-ee53-45e8-bf82-8d6a7d867822

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b769c71-ee53-45e8-bf82-8d6a7d867822
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b769c71-ee53-45e8-bf82-8d6a7d867822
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_b326b932-95fe-4c8c-a98f-8184952a52e5/messages","correlationId":"qa-7b769c71-ee53-45e8-bf82-8d6a7d867822"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25b730ba-91b9-4adc-84c0-d134873242e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25b730ba-91b9-4adc-84c0-d134873242e1
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25b730ba-91b9-4adc-84c0-d134873242e1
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a12a7537-a53e-4a12-8bc6-4056929203f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a12a7537-a53e-4a12-8bc6-4056929203f9
Content-Type: application/json

--- request body ---
{"handle":"qa-7bc47a0b1257","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a12a7537-a53e-4a12-8bc6-4056929203f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a12a7537-a53e-4a12-8bc6-4056929203f9"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-469cb04c-9aa5-4163-acf6-21c7d5f3d8e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-469cb04c-9aa5-4163-acf6-21c7d5f3d8e2
Content-Type: application/json

--- request body ---
{"handle":"qa-99ed2e27e6f0","password":"****"}

--- response: 200 in 83 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-469cb04c-9aa5-4163-acf6-21c7d5f3d8e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03792e78-8440-43b3-b5d9-e289989eec51"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3521dd47-d266-4eb3-918f-678dd9b9b7b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3521dd47-d266-4eb3-918f-678dd9b9b7b5
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3521dd47-d266-4eb3-918f-678dd9b9b7b5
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-bfa9a868-34e1-4b62-9c44-1882b448b9ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfa9a868-34e1-4b62-9c44-1882b448b9ee
Content-Type: application/json

--- request body ---
{"handle":"qa-99ed2e27e6f0","password":"****"}

--- response: 401 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfa9a868-34e1-4b62-9c44-1882b448b9ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bfa9a868-34e1-4b62-9c44-1882b448b9ee"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-336414d3-9d69-4da0-a3f9-132b017fd1fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336414d3-9d69-4da0-a3f9-132b017fd1fb
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-336414d3-9d69-4da0-a3f9-132b017fd1fb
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-fe32307c-6816-457e-9897-c03ea47692b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe32307c-6816-457e-9897-c03ea47692b9
Content-Type: application/json

--- request body ---
{"handle":"qa-178c20566067","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe32307c-6816-457e-9897-c03ea47692b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe32307c-6816-457e-9897-c03ea47692b9"}
```
