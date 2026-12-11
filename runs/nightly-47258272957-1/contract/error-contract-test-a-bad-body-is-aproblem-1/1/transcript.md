# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-629b5c3a-6795-488f-ae55-29705fcf4828` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-ea570895-c37b-474e-9375-80999e1ac7da` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-9a2aa06a-d3af-4c51-ad9c-f776dd65d976` |
| 4 | `POST /v1/conversations` | 201 | 55 | `qa-494f2666-b41b-4bb9-b5aa-109f068da20e` |
| 5 | `POST /v1/auth/token` | 415 | 60 | `qa-4a1e666b-f7cf-49ff-8c2a-6be6c85d1918` |
| 6 | `POST /v1/auth/token` | 200 | 64 | `qa-d997a5e8-d372-4a87-b716-440fb4743fe4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-acbbaf44-ed6f-4148-9f2f-6e8ea61d5d74` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-2deadf34-8fa0-4a1c-93d6-bc0d169a107d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-de04e94f-7999-4339-af67-49ac2ce9fa60` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-69e9669c-23ea-4c79-b849-188733ef774e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-629b5c3a-6795-488f-ae55-29705fcf4828

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-629b5c3a-6795-488f-ae55-29705fcf4828
Content-Type: application/json

--- request body ---
{"handle":"qa-c04cd8b24a85","displayName":"QA c04cd8b24a85","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-629b5c3a-6795-488f-ae55-29705fcf4828
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-c04cd8b24a85
X-Served-Region: eu
Content-Length: 181

{"id":"acc_744aadd4-6a72-491c-b6f1-80d9f1ee98fe","handle":"qa-c04cd8b24a85","displayName":"QA c04cd8b24a85","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.836088533Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ea570895-c37b-474e-9375-80999e1ac7da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea570895-c37b-474e-9375-80999e1ac7da
Content-Type: application/json

--- request body ---
{"handle":"qa-2efd26bdaa23","displayName":"QA 2efd26bdaa23","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea570895-c37b-474e-9375-80999e1ac7da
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
Location: /v1/accounts/qa-2efd26bdaa23
X-Served-Region: eu
Content-Length: 181

{"id":"acc_53fb94f9-911c-4b9c-a1c2-786456dafaa6","handle":"qa-2efd26bdaa23","displayName":"QA 2efd26bdaa23","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.923030994Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9a2aa06a-d3af-4c51-ad9c-f776dd65d976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a2aa06a-d3af-4c51-ad9c-f776dd65d976
Content-Type: application/json

--- request body ---
{"handle":"qa-c04cd8b24a85","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a2aa06a-d3af-4c51-ad9c-f776dd65d976
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_744aadd4-6a72-491c-b6f1-80d9f1ee98fe"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-494f2666-b41b-4bb9-b5aa-109f068da20e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-494f2666-b41b-4bb9-b5aa-109f068da20e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2efd26bdaa23","subject":"Error contract","message":"Hi"}

--- response: 201 in 55 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-494f2666-b41b-4bb9-b5aa-109f068da20e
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
Location: /v1/conversations/cnv_b8fdb9ae-446e-4fa5-8ea6-f74cdd53b6b0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b8fdb9ae-446e-4fa5-8ea6-f74cdd53b6b0","subject":"Error contract","status":"open","region":"eu","participants":["qa-c04cd8b24a85","qa-2efd26bdaa23"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.036298313Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4a1e666b-f7cf-49ff-8c2a-6be6c85d1918

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a1e666b-f7cf-49ff-8c2a-6be6c85d1918
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 60 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a1e666b-f7cf-49ff-8c2a-6be6c85d1918
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-4a1e666b-f7cf-49ff-8c2a-6be6c85d1918"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d997a5e8-d372-4a87-b716-440fb4743fe4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d997a5e8-d372-4a87-b716-440fb4743fe4
Content-Type: application/json

--- request body ---
{"handle":"qa-2efd26bdaa23","password":"****"}

--- response: 200 in 64 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d997a5e8-d372-4a87-b716-440fb4743fe4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_53fb94f9-911c-4b9c-a1c2-786456dafaa6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-acbbaf44-ed6f-4148-9f2f-6e8ea61d5d74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acbbaf44-ed6f-4148-9f2f-6e8ea61d5d74
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-acbbaf44-ed6f-4148-9f2f-6e8ea61d5d74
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
correlation: qa-2deadf34-8fa0-4a1c-93d6-bc0d169a107d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2deadf34-8fa0-4a1c-93d6-bc0d169a107d
Content-Type: application/json

--- request body ---
{"handle":"qa-2efd26bdaa23","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2deadf34-8fa0-4a1c-93d6-bc0d169a107d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2deadf34-8fa0-4a1c-93d6-bc0d169a107d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-de04e94f-7999-4339-af67-49ac2ce9fa60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de04e94f-7999-4339-af67-49ac2ce9fa60
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-de04e94f-7999-4339-af67-49ac2ce9fa60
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
correlation: qa-69e9669c-23ea-4c79-b849-188733ef774e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69e9669c-23ea-4c79-b849-188733ef774e
Content-Type: application/json

--- request body ---
{"handle":"qa-c04cd8b24a85","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69e9669c-23ea-4c79-b849-188733ef774e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69e9669c-23ea-4c79-b849-188733ef774e"}
```
