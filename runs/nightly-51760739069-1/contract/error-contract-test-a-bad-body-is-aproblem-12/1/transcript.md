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
| 1 | `POST /v1/accounts` | 201 | 87 | `qa-901401bd-7932-40ca-8847-632b75aa8061` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-60111420-fbd5-47f4-9965-6d75a32e3285` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-8c70b4ee-ce2a-43e7-9eab-68fbf8f4755f` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-b06c8795-b8b5-45dc-ba20-7ce35efc97fc` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 4 | `qa-a76d48f4-7cfc-41ae-9814-fa1729e145ca` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-db1179a3-496c-4648-b62c-9136483627d3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6889e519-1134-4be7-88f1-d35d7a74ca6a` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-7ce9e5f8-7934-4249-905e-e452728c811d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-0d6af03f-6046-4195-b7c3-76c9ce3128b4` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-ea9936b6-1572-4fb6-8a6e-d41c4964e2cd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-901401bd-7932-40ca-8847-632b75aa8061

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-901401bd-7932-40ca-8847-632b75aa8061
Content-Type: application/json

--- request body ---
{"handle":"qa-b628468acc98","displayName":"QA b628468acc98","password":"****","region":"eu"}

--- response: 201 in 87 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-901401bd-7932-40ca-8847-632b75aa8061
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Location: /v1/accounts/qa-b628468acc98
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e78e67a7-aed4-4570-af0a-733316b722f6","handle":"qa-b628468acc98","displayName":"QA b628468acc98","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.773271751Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-60111420-fbd5-47f4-9965-6d75a32e3285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60111420-fbd5-47f4-9965-6d75a32e3285
Content-Type: application/json

--- request body ---
{"handle":"qa-4b185ac19eb6","displayName":"QA 4b185ac19eb6","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-60111420-fbd5-47f4-9965-6d75a32e3285
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Location: /v1/accounts/qa-4b185ac19eb6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1dd8f10f-ff54-4473-9957-b2c0e532da86","handle":"qa-4b185ac19eb6","displayName":"QA 4b185ac19eb6","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.826838097Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8c70b4ee-ce2a-43e7-9eab-68fbf8f4755f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c70b4ee-ce2a-43e7-9eab-68fbf8f4755f
Content-Type: application/json

--- request body ---
{"handle":"qa-b628468acc98","password":"****"}

--- response: 200 in 51 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c70b4ee-ce2a-43e7-9eab-68fbf8f4755f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e78e67a7-aed4-4570-af0a-733316b722f6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b06c8795-b8b5-45dc-ba20-7ce35efc97fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b06c8795-b8b5-45dc-ba20-7ce35efc97fc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4b185ac19eb6","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b06c8795-b8b5-45dc-ba20-7ce35efc97fc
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
Location: /v1/conversations/cnv_a4c805ea-5563-45a6-962a-6ac0d9959a4a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a4c805ea-5563-45a6-962a-6ac0d9959a4a","subject":"Error contract","status":"open","region":"eu","participants":["qa-b628468acc98","qa-4b185ac19eb6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.945701372Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a4c805ea-5563-45a6-962a-6ac0d9959a4a/messages
correlation: qa-a76d48f4-7cfc-41ae-9814-fa1729e145ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a76d48f4-7cfc-41ae-9814-fa1729e145ca
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a76d48f4-7cfc-41ae-9814-fa1729e145ca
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_a4c805ea-5563-45a6-962a-6ac0d9959a4a/messages","correlationId":"qa-a76d48f4-7cfc-41ae-9814-fa1729e145ca"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-db1179a3-496c-4648-b62c-9136483627d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db1179a3-496c-4648-b62c-9136483627d3
Content-Type: application/json

--- request body ---
{"handle":"qa-4b185ac19eb6","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-db1179a3-496c-4648-b62c-9136483627d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1dd8f10f-ff54-4473-9957-b2c0e532da86"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6889e519-1134-4be7-88f1-d35d7a74ca6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6889e519-1134-4be7-88f1-d35d7a74ca6a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6889e519-1134-4be7-88f1-d35d7a74ca6a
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
correlation: qa-7ce9e5f8-7934-4249-905e-e452728c811d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ce9e5f8-7934-4249-905e-e452728c811d
Content-Type: application/json

--- request body ---
{"handle":"qa-4b185ac19eb6","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ce9e5f8-7934-4249-905e-e452728c811d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ce9e5f8-7934-4249-905e-e452728c811d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d6af03f-6046-4195-b7c3-76c9ce3128b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d6af03f-6046-4195-b7c3-76c9ce3128b4
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d6af03f-6046-4195-b7c3-76c9ce3128b4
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
correlation: qa-ea9936b6-1572-4fb6-8a6e-d41c4964e2cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea9936b6-1572-4fb6-8a6e-d41c4964e2cd
Content-Type: application/json

--- request body ---
{"handle":"qa-b628468acc98","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea9936b6-1572-4fb6-8a6e-d41c4964e2cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ea9936b6-1572-4fb6-8a6e-d41c4964e2cd"}
```
