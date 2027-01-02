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
| 1 | `POST /v1/accounts` | 201 | 585 | `qa-886a13ea-986e-4ada-9fc0-f2de095cd47e` |
| 2 | `POST /v1/accounts` | 201 | 72 | `qa-8946b080-e857-4424-a56c-0300f97c93d6` |
| 3 | `POST /v1/accounts` | 201 | 91 | `qa-59425a88-101b-4af4-aa48-eb87bfda764e` |
| 4 | `POST /v1/auth/token` | 200 | 48 | `qa-ee4791e1-de2c-488b-979a-7c7fe47323bc` |
| 5 | `POST /v1/conversations` | 201 | 25 | `qa-ce74cc95-83ea-4a12-8aad-6291c9eea316` |
| 6 | `POST /v1/auth/token` | 200 | 69 | `qa-7bf15147-eea5-455b-84a6-925165e452f6` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 21 | `qa-59107a19-b399-4037-a502-491a23f33e88` |
| 8 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-cf4d1e47-0f1f-4db7-84c0-abe9d3bee27c` |
| 9 | `POST /v1/auth/token` | 401 | 41 | `qa-30b55f44-4dbc-4790-a330-9cadf710af9b` |
| 10 | `POST /v1/auth/token` | 200 | 39 | `qa-3eba2c29-89db-4b1e-89d8-8c725e9fb29f` |
| 11 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-711ab783-cbf6-403e-ad3f-c17266ae5516` |
| 12 | `POST /v1/auth/token` | 401 | 19 | `qa-b75e1477-175a-4ca8-8d6b-b61432f2837f` |
| 13 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-cb042078-2650-413e-b154-36c0ff656667` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-109d8aa8-89d4-445f-b510-4f471f3a9278` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-886a13ea-986e-4ada-9fc0-f2de095cd47e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-886a13ea-986e-4ada-9fc0-f2de095cd47e
Content-Type: application/json

--- request body ---
{"handle":"qa-10d12158ef2a","displayName":"QA 10d12158ef2a","password":"****","region":"eu"}

--- response: 201 in 585 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-886a13ea-986e-4ada-9fc0-f2de095cd47e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-10d12158ef2a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77f8304d-d6da-4de8-b07a-e692a1db8096","handle":"qa-10d12158ef2a","displayName":"QA 10d12158ef2a","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.579955608Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8946b080-e857-4424-a56c-0300f97c93d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8946b080-e857-4424-a56c-0300f97c93d6
Content-Type: application/json

--- request body ---
{"handle":"qa-bcf58b7db64b","displayName":"QA bcf58b7db64b","password":"****","region":"eu"}

--- response: 201 in 72 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8946b080-e857-4424-a56c-0300f97c93d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-bcf58b7db64b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_11e673cc-71dc-4eb9-bdc8-d1a39c4ff11d","handle":"qa-bcf58b7db64b","displayName":"QA bcf58b7db64b","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.051674826Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-59425a88-101b-4af4-aa48-eb87bfda764e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59425a88-101b-4af4-aa48-eb87bfda764e
Content-Type: application/json

--- request body ---
{"handle":"qa-9ded6776f129","displayName":"QA 9ded6776f129","password":"****","region":"eu"}

--- response: 201 in 91 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-59425a88-101b-4af4-aa48-eb87bfda764e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Location: /v1/accounts/qa-9ded6776f129
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e19e467-3d0f-449e-8fa4-9bc2a1f5a891","handle":"qa-9ded6776f129","displayName":"QA 9ded6776f129","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.167276984Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ee4791e1-de2c-488b-979a-7c7fe47323bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee4791e1-de2c-488b-979a-7c7fe47323bc
Content-Type: application/json

--- request body ---
{"handle":"qa-10d12158ef2a","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee4791e1-de2c-488b-979a-7c7fe47323bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77f8304d-d6da-4de8-b07a-e692a1db8096"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ce74cc95-83ea-4a12-8aad-6291c9eea316

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce74cc95-83ea-4a12-8aad-6291c9eea316
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bcf58b7db64b","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce74cc95-83ea-4a12-8aad-6291c9eea316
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
Location: /v1/conversations/cnv_f261a162-03ff-448d-b144-cafb1b5fe5a2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f261a162-03ff-448d-b144-cafb1b5fe5a2","subject":"Error contract","status":"open","region":"eu","participants":["qa-10d12158ef2a","qa-bcf58b7db64b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.303215096Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7bf15147-eea5-455b-84a6-925165e452f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bf15147-eea5-455b-84a6-925165e452f6
Content-Type: application/json

--- request body ---
{"handle":"qa-9ded6776f129","password":"****"}

--- response: 200 in 69 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bf15147-eea5-455b-84a6-925165e452f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e19e467-3d0f-449e-8fa4-9bc2a1f5a891"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_f261a162-03ff-448d-b144-cafb1b5fe5a2/messages
correlation: qa-59107a19-b399-4037-a502-491a23f33e88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59107a19-b399-4037-a502-491a23f33e88
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59107a19-b399-4037-a502-491a23f33e88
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f261a162-03ff-448d-b144-cafb1b5fe5a2/messages","correlationId":"qa-59107a19-b399-4037-a502-491a23f33e88"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf4d1e47-0f1f-4db7-84c0-abe9d3bee27c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf4d1e47-0f1f-4db7-84c0-abe9d3bee27c
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf4d1e47-0f1f-4db7-84c0-abe9d3bee27c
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
correlation: qa-30b55f44-4dbc-4790-a330-9cadf710af9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30b55f44-4dbc-4790-a330-9cadf710af9b
Content-Type: application/json

--- request body ---
{"handle":"qa-9ded6776f129","password":"****"}

--- response: 401 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30b55f44-4dbc-4790-a330-9cadf710af9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-30b55f44-4dbc-4790-a330-9cadf710af9b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-3eba2c29-89db-4b1e-89d8-8c725e9fb29f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eba2c29-89db-4b1e-89d8-8c725e9fb29f
Content-Type: application/json

--- request body ---
{"handle":"qa-bcf58b7db64b","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3eba2c29-89db-4b1e-89d8-8c725e9fb29f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11e673cc-71dc-4eb9-bdc8-d1a39c4ff11d"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-711ab783-cbf6-403e-ad3f-c17266ae5516

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-711ab783-cbf6-403e-ad3f-c17266ae5516
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-711ab783-cbf6-403e-ad3f-c17266ae5516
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
correlation: qa-b75e1477-175a-4ca8-8d6b-b61432f2837f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b75e1477-175a-4ca8-8d6b-b61432f2837f
Content-Type: application/json

--- request body ---
{"handle":"qa-bcf58b7db64b","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b75e1477-175a-4ca8-8d6b-b61432f2837f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b75e1477-175a-4ca8-8d6b-b61432f2837f"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb042078-2650-413e-b154-36c0ff656667

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb042078-2650-413e-b154-36c0ff656667
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb042078-2650-413e-b154-36c0ff656667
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
correlation: qa-109d8aa8-89d4-445f-b510-4f471f3a9278

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-109d8aa8-89d4-445f-b510-4f471f3a9278
Content-Type: application/json

--- request body ---
{"handle":"qa-10d12158ef2a","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-109d8aa8-89d4-445f-b510-4f471f3a9278
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-109d8aa8-89d4-445f-b510-4f471f3a9278"}
```
