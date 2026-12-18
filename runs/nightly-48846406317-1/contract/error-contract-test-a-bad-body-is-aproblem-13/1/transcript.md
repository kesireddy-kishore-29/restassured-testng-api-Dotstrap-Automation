# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-8faadaac-4d72-4f02-9976-3ce5aa0a5b05` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-37aac977-e230-43dc-aba8-31c7db4de95a` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-9d0f03e3-5e3e-49b7-8fdb-ee6ff9d1edfb` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-1b8f2b61-0397-4ea3-9797-59ebf865a5a4` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 21 | `qa-6a60e0e1-4473-4e92-ad1f-da3bb78638be` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-5d1ae604-3349-40a9-8c9e-dfc895abb30d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e50163eb-77ac-4736-b330-2904c2f2319a` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-244def62-a028-4cc0-b095-f851ab4b111b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-dbb0b5a4-38d6-48b4-8510-c8a18e2728c3` |
| 10 | `POST /v1/auth/token` | 401 | 58 | `qa-e441888c-ad47-400d-bbd7-2f9859978f94` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8faadaac-4d72-4f02-9976-3ce5aa0a5b05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8faadaac-4d72-4f02-9976-3ce5aa0a5b05
Content-Type: application/json

--- request body ---
{"handle":"qa-929a438542d7","displayName":"QA 929a438542d7","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8faadaac-4d72-4f02-9976-3ce5aa0a5b05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Location: /v1/accounts/qa-929a438542d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_648eb90a-ee8b-4857-846e-409ad1b04ab9","handle":"qa-929a438542d7","displayName":"QA 929a438542d7","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.605212656Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-37aac977-e230-43dc-aba8-31c7db4de95a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37aac977-e230-43dc-aba8-31c7db4de95a
Content-Type: application/json

--- request body ---
{"handle":"qa-172c2409fb58","displayName":"QA 172c2409fb58","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-37aac977-e230-43dc-aba8-31c7db4de95a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Location: /v1/accounts/qa-172c2409fb58
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a24043f2-e5c5-4875-84a3-87e7e3c0143f","handle":"qa-172c2409fb58","displayName":"QA 172c2409fb58","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.636589397Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9d0f03e3-5e3e-49b7-8fdb-ee6ff9d1edfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d0f03e3-5e3e-49b7-8fdb-ee6ff9d1edfb
Content-Type: application/json

--- request body ---
{"handle":"qa-929a438542d7","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d0f03e3-5e3e-49b7-8fdb-ee6ff9d1edfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_648eb90a-ee8b-4857-846e-409ad1b04ab9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1b8f2b61-0397-4ea3-9797-59ebf865a5a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b8f2b61-0397-4ea3-9797-59ebf865a5a4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-172c2409fb58","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b8f2b61-0397-4ea3-9797-59ebf865a5a4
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
Location: /v1/conversations/cnv_94a9022d-6a8a-4375-a14d-de68fc083217
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_94a9022d-6a8a-4375-a14d-de68fc083217","subject":"Error contract","status":"open","region":"eu","participants":["qa-929a438542d7","qa-172c2409fb58"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.744158689Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_94a9022d-6a8a-4375-a14d-de68fc083217/messages
correlation: qa-6a60e0e1-4473-4e92-ad1f-da3bb78638be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a60e0e1-4473-4e92-ad1f-da3bb78638be
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a60e0e1-4473-4e92-ad1f-da3bb78638be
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_94a9022d-6a8a-4375-a14d-de68fc083217/messages","correlationId":"qa-6a60e0e1-4473-4e92-ad1f-da3bb78638be"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5d1ae604-3349-40a9-8c9e-dfc895abb30d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d1ae604-3349-40a9-8c9e-dfc895abb30d
Content-Type: application/json

--- request body ---
{"handle":"qa-172c2409fb58","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d1ae604-3349-40a9-8c9e-dfc895abb30d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a24043f2-e5c5-4875-84a3-87e7e3c0143f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e50163eb-77ac-4736-b330-2904c2f2319a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e50163eb-77ac-4736-b330-2904c2f2319a
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e50163eb-77ac-4736-b330-2904c2f2319a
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
correlation: qa-244def62-a028-4cc0-b095-f851ab4b111b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-244def62-a028-4cc0-b095-f851ab4b111b
Content-Type: application/json

--- request body ---
{"handle":"qa-172c2409fb58","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-244def62-a028-4cc0-b095-f851ab4b111b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-244def62-a028-4cc0-b095-f851ab4b111b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dbb0b5a4-38d6-48b4-8510-c8a18e2728c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbb0b5a4-38d6-48b4-8510-c8a18e2728c3
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dbb0b5a4-38d6-48b4-8510-c8a18e2728c3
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
correlation: qa-e441888c-ad47-400d-bbd7-2f9859978f94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e441888c-ad47-400d-bbd7-2f9859978f94
Content-Type: application/json

--- request body ---
{"handle":"qa-929a438542d7","password":"****"}

--- response: 401 in 58 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e441888c-ad47-400d-bbd7-2f9859978f94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e441888c-ad47-400d-bbd7-2f9859978f94"}
```
