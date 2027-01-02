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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-d08911b6-c5ad-47e1-8cd8-fdb950bc038b` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-bf42674a-c896-46ab-996a-e5e35830b5e3` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-af3226b9-903b-4914-9928-e36c323ded98` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-d02d3e2c-2302-4ccf-ac95-12a1c5e4a463` |
| 5 | `POST /v1/conversations` | 415 | 17 | `qa-16a8daf4-2255-4bdf-847e-8215f82e7c03` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-48fcaa68-8c3f-4de5-9d0a-c5a9c360eb05` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-cea34450-ce53-4b4f-a3d4-3f2535c9120d` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-aff46343-4995-4eda-8c23-1905320e1763` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-52dcf94a-b441-4d27-97c6-221fad0add45` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-1abf69f6-4380-47a8-a85a-6d67dbc8e804` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d08911b6-c5ad-47e1-8cd8-fdb950bc038b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d08911b6-c5ad-47e1-8cd8-fdb950bc038b
Content-Type: application/json

--- request body ---
{"handle":"qa-5af8f263b0ac","displayName":"QA 5af8f263b0ac","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d08911b6-c5ad-47e1-8cd8-fdb950bc038b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Location: /v1/accounts/qa-5af8f263b0ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_21b9c7b6-a24e-46fb-95e1-3a39fa29a1b6","handle":"qa-5af8f263b0ac","displayName":"QA 5af8f263b0ac","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.594801957Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bf42674a-c896-46ab-996a-e5e35830b5e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf42674a-c896-46ab-996a-e5e35830b5e3
Content-Type: application/json

--- request body ---
{"handle":"qa-3695ba56331a","displayName":"QA 3695ba56331a","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf42674a-c896-46ab-996a-e5e35830b5e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Location: /v1/accounts/qa-3695ba56331a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0de4430f-6134-4827-ad19-836acf3a6c5e","handle":"qa-3695ba56331a","displayName":"QA 3695ba56331a","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.645638398Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af3226b9-903b-4914-9928-e36c323ded98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af3226b9-903b-4914-9928-e36c323ded98
Content-Type: application/json

--- request body ---
{"handle":"qa-5af8f263b0ac","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-af3226b9-903b-4914-9928-e36c323ded98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_21b9c7b6-a24e-46fb-95e1-3a39fa29a1b6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d02d3e2c-2302-4ccf-ac95-12a1c5e4a463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d02d3e2c-2302-4ccf-ac95-12a1c5e4a463
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3695ba56331a","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d02d3e2c-2302-4ccf-ac95-12a1c5e4a463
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
Location: /v1/conversations/cnv_eac1bfb9-d2c4-4254-bf89-fef36265f6e0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eac1bfb9-d2c4-4254-bf89-fef36265f6e0","subject":"Error contract","status":"open","region":"eu","participants":["qa-5af8f263b0ac","qa-3695ba56331a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.708933984Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-16a8daf4-2255-4bdf-847e-8215f82e7c03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16a8daf4-2255-4bdf-847e-8215f82e7c03
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16a8daf4-2255-4bdf-847e-8215f82e7c03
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-16a8daf4-2255-4bdf-847e-8215f82e7c03"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-48fcaa68-8c3f-4de5-9d0a-c5a9c360eb05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48fcaa68-8c3f-4de5-9d0a-c5a9c360eb05
Content-Type: application/json

--- request body ---
{"handle":"qa-3695ba56331a","password":"****"}

--- response: 200 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-48fcaa68-8c3f-4de5-9d0a-c5a9c360eb05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0de4430f-6134-4827-ad19-836acf3a6c5e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cea34450-ce53-4b4f-a3d4-3f2535c9120d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cea34450-ce53-4b4f-a3d4-3f2535c9120d
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cea34450-ce53-4b4f-a3d4-3f2535c9120d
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
correlation: qa-aff46343-4995-4eda-8c23-1905320e1763

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aff46343-4995-4eda-8c23-1905320e1763
Content-Type: application/json

--- request body ---
{"handle":"qa-3695ba56331a","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aff46343-4995-4eda-8c23-1905320e1763
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aff46343-4995-4eda-8c23-1905320e1763"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52dcf94a-b441-4d27-97c6-221fad0add45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52dcf94a-b441-4d27-97c6-221fad0add45
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52dcf94a-b441-4d27-97c6-221fad0add45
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
correlation: qa-1abf69f6-4380-47a8-a85a-6d67dbc8e804

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1abf69f6-4380-47a8-a85a-6d67dbc8e804
Content-Type: application/json

--- request body ---
{"handle":"qa-5af8f263b0ac","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1abf69f6-4380-47a8-a85a-6d67dbc8e804
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1abf69f6-4380-47a8-a85a-6d67dbc8e804"}
```
