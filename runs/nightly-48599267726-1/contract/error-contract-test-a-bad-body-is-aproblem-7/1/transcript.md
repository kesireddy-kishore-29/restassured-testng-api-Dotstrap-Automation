# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-03e8a747-319f-491a-be34-9555272cd63d` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-2dad435d-1669-4ab2-8504-b335a67f621d` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-30b0f3cc-f500-4515-aa0a-40b7f2c0ef62` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-9cb25c36-74b5-4f20-9095-498811308854` |
| 5 | `PATCH /v1/accounts/me` | 415 | 22 | `qa-e34a4fc6-4212-4926-963f-d85b07727989` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-42e400d9-bf65-4ca7-b634-c109962aef7f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-b94f96cb-f00f-489c-9f50-f2d51cb5153a` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-ea6cd3d6-bcf1-45ba-9e54-39087685e99a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-2184c6f0-a46e-4545-98e5-1c24e71c98a1` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-97cf6e31-fc86-44f8-84f8-53728ecc2b6d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-03e8a747-319f-491a-be34-9555272cd63d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03e8a747-319f-491a-be34-9555272cd63d
Content-Type: application/json

--- request body ---
{"handle":"qa-152a23a248af","displayName":"QA 152a23a248af","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-03e8a747-319f-491a-be34-9555272cd63d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 7
Location: /v1/accounts/qa-152a23a248af
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ee609e6-5826-4d94-877a-22c71fa17704","handle":"qa-152a23a248af","displayName":"QA 152a23a248af","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.621125221Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2dad435d-1669-4ab2-8504-b335a67f621d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dad435d-1669-4ab2-8504-b335a67f621d
Content-Type: application/json

--- request body ---
{"handle":"qa-a958fc45ef50","displayName":"QA a958fc45ef50","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dad435d-1669-4ab2-8504-b335a67f621d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 7
Location: /v1/accounts/qa-a958fc45ef50
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6a35626-1fc6-4639-86a3-5d2d9e7bbfac","handle":"qa-a958fc45ef50","displayName":"QA a958fc45ef50","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.693799873Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-30b0f3cc-f500-4515-aa0a-40b7f2c0ef62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30b0f3cc-f500-4515-aa0a-40b7f2c0ef62
Content-Type: application/json

--- request body ---
{"handle":"qa-152a23a248af","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-30b0f3cc-f500-4515-aa0a-40b7f2c0ef62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ee609e6-5826-4d94-877a-22c71fa17704"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9cb25c36-74b5-4f20-9095-498811308854

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cb25c36-74b5-4f20-9095-498811308854
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a958fc45ef50","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cb25c36-74b5-4f20-9095-498811308854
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
Location: /v1/conversations/cnv_e4e81afd-f2dd-4d89-a783-5c1c15c266a1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e4e81afd-f2dd-4d89-a783-5c1c15c266a1","subject":"Error contract","status":"open","region":"eu","participants":["qa-152a23a248af","qa-a958fc45ef50"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.782610312Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-e34a4fc6-4212-4926-963f-d85b07727989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e34a4fc6-4212-4926-963f-d85b07727989
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e34a4fc6-4212-4926-963f-d85b07727989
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-e34a4fc6-4212-4926-963f-d85b07727989"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-42e400d9-bf65-4ca7-b634-c109962aef7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42e400d9-bf65-4ca7-b634-c109962aef7f
Content-Type: application/json

--- request body ---
{"handle":"qa-a958fc45ef50","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-42e400d9-bf65-4ca7-b634-c109962aef7f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6a35626-1fc6-4639-86a3-5d2d9e7bbfac"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b94f96cb-f00f-489c-9f50-f2d51cb5153a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b94f96cb-f00f-489c-9f50-f2d51cb5153a
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b94f96cb-f00f-489c-9f50-f2d51cb5153a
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
correlation: qa-ea6cd3d6-bcf1-45ba-9e54-39087685e99a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea6cd3d6-bcf1-45ba-9e54-39087685e99a
Content-Type: application/json

--- request body ---
{"handle":"qa-a958fc45ef50","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea6cd3d6-bcf1-45ba-9e54-39087685e99a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ea6cd3d6-bcf1-45ba-9e54-39087685e99a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2184c6f0-a46e-4545-98e5-1c24e71c98a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2184c6f0-a46e-4545-98e5-1c24e71c98a1
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2184c6f0-a46e-4545-98e5-1c24e71c98a1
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
correlation: qa-97cf6e31-fc86-44f8-84f8-53728ecc2b6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97cf6e31-fc86-44f8-84f8-53728ecc2b6d
Content-Type: application/json

--- request body ---
{"handle":"qa-152a23a248af","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97cf6e31-fc86-44f8-84f8-53728ecc2b6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-97cf6e31-fc86-44f8-84f8-53728ecc2b6d"}
```
