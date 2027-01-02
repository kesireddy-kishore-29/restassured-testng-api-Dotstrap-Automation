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
| 1 | `POST /v1/accounts` | 201 | 512 | `qa-43068e92-5a68-43b1-9a54-3db61b331079` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-93c71077-30fd-4a85-8c70-974d0a7c6159` |
| 3 | `POST /v1/auth/token` | 200 | 98 | `qa-617713d6-9ef9-49a6-afc0-9ccdf5bea867` |
| 4 | `POST /v1/conversations` | 201 | 71 | `qa-495e140f-e08e-494f-be8b-2666b35d0da4` |
| 5 | `POST /v1/auth/token` | 422 | 54 | `qa-73b007e6-addc-438f-ac4d-522c24f50bf1` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-49b6761f-37c0-4add-a482-aa359c75316c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-1fee6ea4-0e2f-4be2-a675-2052a4127e78` |
| 8 | `POST /v1/auth/token` | 401 | 39 | `qa-7c3b690d-b2f9-4c81-b2ce-38c2d75365df` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-6c3ead58-c4b8-438a-8341-a8e9b6469ae9` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-dbe2cf57-4334-42a8-863e-331c8cdd2b9c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-43068e92-5a68-43b1-9a54-3db61b331079

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43068e92-5a68-43b1-9a54-3db61b331079
Content-Type: application/json

--- request body ---
{"handle":"qa-178edccaa495","displayName":"QA 178edccaa495","password":"****","region":"eu"}

--- response: 201 in 512 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-43068e92-5a68-43b1-9a54-3db61b331079
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 11
Location: /v1/accounts/qa-178edccaa495
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3377387c-7dc7-4871-bf36-7bf815a9ece0","handle":"qa-178edccaa495","displayName":"QA 178edccaa495","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.101856919Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-93c71077-30fd-4a85-8c70-974d0a7c6159

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93c71077-30fd-4a85-8c70-974d0a7c6159
Content-Type: application/json

--- request body ---
{"handle":"qa-37fac2496a08","displayName":"QA 37fac2496a08","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-93c71077-30fd-4a85-8c70-974d0a7c6159
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-37fac2496a08
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e57ee57-e337-46c9-92f9-c417347a821c","handle":"qa-37fac2496a08","displayName":"QA 37fac2496a08","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.610151833Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-617713d6-9ef9-49a6-afc0-9ccdf5bea867

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-617713d6-9ef9-49a6-afc0-9ccdf5bea867
Content-Type: application/json

--- request body ---
{"handle":"qa-178edccaa495","password":"****"}

--- response: 200 in 98 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-617713d6-9ef9-49a6-afc0-9ccdf5bea867
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3377387c-7dc7-4871-bf36-7bf815a9ece0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-495e140f-e08e-494f-be8b-2666b35d0da4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-495e140f-e08e-494f-be8b-2666b35d0da4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-37fac2496a08","subject":"Error contract","message":"Hi"}

--- response: 201 in 71 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-495e140f-e08e-494f-be8b-2666b35d0da4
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
Location: /v1/conversations/cnv_be39d381-bfd0-4c18-af5b-9716449cf2a6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_be39d381-bfd0-4c18-af5b-9716449cf2a6","subject":"Error contract","status":"open","region":"eu","participants":["qa-178edccaa495","qa-37fac2496a08"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.871720373Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-73b007e6-addc-438f-ac4d-522c24f50bf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73b007e6-addc-438f-ac4d-522c24f50bf1
Content-Type: application/json

--- request body ---
{"handle":"qa-178edccaa495","password":"****","ttlSeconds":0}

--- response: 422 in 54 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73b007e6-addc-438f-ac4d-522c24f50bf1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-73b007e6-addc-438f-ac4d-522c24f50bf1","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-49b6761f-37c0-4add-a482-aa359c75316c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49b6761f-37c0-4add-a482-aa359c75316c
Content-Type: application/json

--- request body ---
{"handle":"qa-37fac2496a08","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-49b6761f-37c0-4add-a482-aa359c75316c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e57ee57-e337-46c9-92f9-c417347a821c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1fee6ea4-0e2f-4be2-a675-2052a4127e78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fee6ea4-0e2f-4be2-a675-2052a4127e78
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1fee6ea4-0e2f-4be2-a675-2052a4127e78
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
correlation: qa-7c3b690d-b2f9-4c81-b2ce-38c2d75365df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c3b690d-b2f9-4c81-b2ce-38c2d75365df
Content-Type: application/json

--- request body ---
{"handle":"qa-37fac2496a08","password":"****"}

--- response: 401 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c3b690d-b2f9-4c81-b2ce-38c2d75365df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c3b690d-b2f9-4c81-b2ce-38c2d75365df"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c3ead58-c4b8-438a-8341-a8e9b6469ae9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c3ead58-c4b8-438a-8341-a8e9b6469ae9
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c3ead58-c4b8-438a-8341-a8e9b6469ae9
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
correlation: qa-dbe2cf57-4334-42a8-863e-331c8cdd2b9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbe2cf57-4334-42a8-863e-331c8cdd2b9c
Content-Type: application/json

--- request body ---
{"handle":"qa-178edccaa495","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbe2cf57-4334-42a8-863e-331c8cdd2b9c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dbe2cf57-4334-42a8-863e-331c8cdd2b9c"}
```
