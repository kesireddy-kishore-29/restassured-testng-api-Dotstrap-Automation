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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-23522b8b-90f1-45bc-a3d5-31cf7424305e` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-0039aed1-e284-4432-bd93-bc05fcc393f5` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-6d959cf2-641f-43c9-b858-6f18d6116382` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-cf8a6580-cf09-456e-a138-082f1d1e1b00` |
| 5 | `POST /v1/conversations` | 415 | 13 | `qa-834b1102-1afc-4b82-a04d-160b5fdc2206` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-4a4b9a30-cc61-47a3-834d-4392821def37` |
| 7 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-2a8c6563-d522-4bc3-aef4-f1db583af863` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-6db217b2-ba07-48dc-89d7-91ca9fe55bb8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-d3d0cc58-113a-4fe3-b351-f013ddb857ed` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-b59508d3-b3b4-41f7-9358-00c98875c2de` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-23522b8b-90f1-45bc-a3d5-31cf7424305e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23522b8b-90f1-45bc-a3d5-31cf7424305e
Content-Type: application/json

--- request body ---
{"handle":"qa-594ddf513f9f","displayName":"QA 594ddf513f9f","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-23522b8b-90f1-45bc-a3d5-31cf7424305e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Location: /v1/accounts/qa-594ddf513f9f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9472c2d7-0a1e-4ebe-9675-97b3ee3aa6a9","handle":"qa-594ddf513f9f","displayName":"QA 594ddf513f9f","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.371510445Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0039aed1-e284-4432-bd93-bc05fcc393f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0039aed1-e284-4432-bd93-bc05fcc393f5
Content-Type: application/json

--- request body ---
{"handle":"qa-7776a90909c2","displayName":"QA 7776a90909c2","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0039aed1-e284-4432-bd93-bc05fcc393f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Location: /v1/accounts/qa-7776a90909c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19ed1e8e-017e-477a-8d90-60dc6e1d9d20","handle":"qa-7776a90909c2","displayName":"QA 7776a90909c2","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.417681394Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6d959cf2-641f-43c9-b858-6f18d6116382

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d959cf2-641f-43c9-b858-6f18d6116382
Content-Type: application/json

--- request body ---
{"handle":"qa-594ddf513f9f","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d959cf2-641f-43c9-b858-6f18d6116382
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9472c2d7-0a1e-4ebe-9675-97b3ee3aa6a9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cf8a6580-cf09-456e-a138-082f1d1e1b00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf8a6580-cf09-456e-a138-082f1d1e1b00
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7776a90909c2","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf8a6580-cf09-456e-a138-082f1d1e1b00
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
Location: /v1/conversations/cnv_8faffd74-df11-4922-a39b-fb8df5db9372
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8faffd74-df11-4922-a39b-fb8df5db9372","subject":"Error contract","status":"open","region":"eu","participants":["qa-594ddf513f9f","qa-7776a90909c2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.482710476Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-834b1102-1afc-4b82-a04d-160b5fdc2206

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-834b1102-1afc-4b82-a04d-160b5fdc2206
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-834b1102-1afc-4b82-a04d-160b5fdc2206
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-834b1102-1afc-4b82-a04d-160b5fdc2206"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4a4b9a30-cc61-47a3-834d-4392821def37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a4b9a30-cc61-47a3-834d-4392821def37
Content-Type: application/json

--- request body ---
{"handle":"qa-7776a90909c2","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a4b9a30-cc61-47a3-834d-4392821def37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19ed1e8e-017e-477a-8d90-60dc6e1d9d20"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2a8c6563-d522-4bc3-aef4-f1db583af863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a8c6563-d522-4bc3-aef4-f1db583af863
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2a8c6563-d522-4bc3-aef4-f1db583af863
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
correlation: qa-6db217b2-ba07-48dc-89d7-91ca9fe55bb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6db217b2-ba07-48dc-89d7-91ca9fe55bb8
Content-Type: application/json

--- request body ---
{"handle":"qa-7776a90909c2","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6db217b2-ba07-48dc-89d7-91ca9fe55bb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6db217b2-ba07-48dc-89d7-91ca9fe55bb8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d3d0cc58-113a-4fe3-b351-f013ddb857ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3d0cc58-113a-4fe3-b351-f013ddb857ed
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d3d0cc58-113a-4fe3-b351-f013ddb857ed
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
correlation: qa-b59508d3-b3b4-41f7-9358-00c98875c2de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b59508d3-b3b4-41f7-9358-00c98875c2de
Content-Type: application/json

--- request body ---
{"handle":"qa-594ddf513f9f","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b59508d3-b3b4-41f7-9358-00c98875c2de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b59508d3-b3b4-41f7-9358-00c98875c2de"}
```
