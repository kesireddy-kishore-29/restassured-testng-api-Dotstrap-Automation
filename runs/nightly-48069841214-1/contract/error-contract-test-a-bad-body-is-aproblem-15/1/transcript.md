# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-ce7edcae-a414-4634-9cb5-9579ad2cd042` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-2fe7f3a7-6cb4-4d98-8f35-6f6b12937561` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-2dd95597-901c-4ee8-96fb-375ad2157855` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-26c61219-83aa-466b-9064-945b34cae249` |
| 5 | `POST /v1/credits/purchases` | 400 | 18 | `qa-e7997c58-fcd9-4cbf-be7b-8759a2d547d0` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-e176e308-98b6-4b08-8cd3-da1e1cbad557` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-d1839cd8-f6d1-406b-9d5f-de618cffc065` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-8c239455-8101-41eb-a2a2-28db731e41d8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-644f6e98-f731-4b93-81ac-5d677e34bf5d` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-23845730-20c9-46c5-8442-f045edd4ef00` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ce7edcae-a414-4634-9cb5-9579ad2cd042

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce7edcae-a414-4634-9cb5-9579ad2cd042
Content-Type: application/json

--- request body ---
{"handle":"qa-01f8c65efae6","displayName":"QA 01f8c65efae6","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce7edcae-a414-4634-9cb5-9579ad2cd042
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Location: /v1/accounts/qa-01f8c65efae6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73265ef0-39f0-4eb1-9740-96a3dcc1c444","handle":"qa-01f8c65efae6","displayName":"QA 01f8c65efae6","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.462128221Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2fe7f3a7-6cb4-4d98-8f35-6f6b12937561

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe7f3a7-6cb4-4d98-8f35-6f6b12937561
Content-Type: application/json

--- request body ---
{"handle":"qa-728bdc3a02b8","displayName":"QA 728bdc3a02b8","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fe7f3a7-6cb4-4d98-8f35-6f6b12937561
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Location: /v1/accounts/qa-728bdc3a02b8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f09c2ab-92ea-46c4-80c2-d51ff3d4871f","handle":"qa-728bdc3a02b8","displayName":"QA 728bdc3a02b8","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.560864458Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2dd95597-901c-4ee8-96fb-375ad2157855

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dd95597-901c-4ee8-96fb-375ad2157855
Content-Type: application/json

--- request body ---
{"handle":"qa-01f8c65efae6","password":"****"}

--- response: 200 in 51 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dd95597-901c-4ee8-96fb-375ad2157855
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73265ef0-39f0-4eb1-9740-96a3dcc1c444"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-26c61219-83aa-466b-9064-945b34cae249

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26c61219-83aa-466b-9064-945b34cae249
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-728bdc3a02b8","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-26c61219-83aa-466b-9064-945b34cae249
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
Location: /v1/conversations/cnv_309ad747-e8c8-4fbb-9e95-449d7ad5cdb3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_309ad747-e8c8-4fbb-9e95-449d7ad5cdb3","subject":"Error contract","status":"open","region":"eu","participants":["qa-01f8c65efae6","qa-728bdc3a02b8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.668254941Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e7997c58-fcd9-4cbf-be7b-8759a2d547d0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bea17fe726c64b1b8dd584decf8938fb
X-Correlation-Id: qa-e7997c58-fcd9-4cbf-be7b-8759a2d547d0
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7997c58-fcd9-4cbf-be7b-8759a2d547d0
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-e7997c58-fcd9-4cbf-be7b-8759a2d547d0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e176e308-98b6-4b08-8cd3-da1e1cbad557

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e176e308-98b6-4b08-8cd3-da1e1cbad557
Content-Type: application/json

--- request body ---
{"handle":"qa-728bdc3a02b8","password":"****"}

--- response: 200 in 65 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e176e308-98b6-4b08-8cd3-da1e1cbad557
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f09c2ab-92ea-46c4-80c2-d51ff3d4871f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1839cd8-f6d1-406b-9d5f-de618cffc065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1839cd8-f6d1-406b-9d5f-de618cffc065
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1839cd8-f6d1-406b-9d5f-de618cffc065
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
correlation: qa-8c239455-8101-41eb-a2a2-28db731e41d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c239455-8101-41eb-a2a2-28db731e41d8
Content-Type: application/json

--- request body ---
{"handle":"qa-728bdc3a02b8","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c239455-8101-41eb-a2a2-28db731e41d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8c239455-8101-41eb-a2a2-28db731e41d8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-644f6e98-f731-4b93-81ac-5d677e34bf5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-644f6e98-f731-4b93-81ac-5d677e34bf5d
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-644f6e98-f731-4b93-81ac-5d677e34bf5d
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
correlation: qa-23845730-20c9-46c5-8442-f045edd4ef00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23845730-20c9-46c5-8442-f045edd4ef00
Content-Type: application/json

--- request body ---
{"handle":"qa-01f8c65efae6","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23845730-20c9-46c5-8442-f045edd4ef00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23845730-20c9-46c5-8442-f045edd4ef00"}
```
