# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-7a45b9f3-e985-4c78-a9c0-c607735f0f4f` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-94b8149e-cdc5-4bde-8b78-5757dfb21939` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-5cfa1bbf-e56a-4e5a-b916-a93c08fc19ce` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-f720f7a5-476e-4615-977b-c09a317f0082` |
| 5 | `PATCH /v1/accounts/me` | 422 | 32 | `qa-f6491fa7-6955-4ce0-82ad-b83c5fd4f984` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-7c2b23b9-260e-4117-a6ba-dfb1e591cdaf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-b8997303-43b5-4044-8319-5eda40c71302` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-ac48781d-cd70-4132-a316-383fcca7291b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-649ee6ae-efda-4ecc-83c4-6393b0faaacd` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-6d7fc008-33b3-4309-967a-a2aa4def360f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7a45b9f3-e985-4c78-a9c0-c607735f0f4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a45b9f3-e985-4c78-a9c0-c607735f0f4f
Content-Type: application/json

--- request body ---
{"handle":"qa-d93b3da75b5e","displayName":"QA d93b3da75b5e","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a45b9f3-e985-4c78-a9c0-c607735f0f4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 7
Location: /v1/accounts/qa-d93b3da75b5e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e496058c-d62e-4def-b84a-a0be3fc16989","handle":"qa-d93b3da75b5e","displayName":"QA d93b3da75b5e","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.278252010Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-94b8149e-cdc5-4bde-8b78-5757dfb21939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94b8149e-cdc5-4bde-8b78-5757dfb21939
Content-Type: application/json

--- request body ---
{"handle":"qa-0cbbf539346b","displayName":"QA 0cbbf539346b","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-94b8149e-cdc5-4bde-8b78-5757dfb21939
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Location: /v1/accounts/qa-0cbbf539346b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cbe535cd-0857-4dd9-bd68-bc856105715c","handle":"qa-0cbbf539346b","displayName":"QA 0cbbf539346b","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.350868312Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5cfa1bbf-e56a-4e5a-b916-a93c08fc19ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cfa1bbf-e56a-4e5a-b916-a93c08fc19ce
Content-Type: application/json

--- request body ---
{"handle":"qa-d93b3da75b5e","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cfa1bbf-e56a-4e5a-b916-a93c08fc19ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e496058c-d62e-4def-b84a-a0be3fc16989"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f720f7a5-476e-4615-977b-c09a317f0082

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f720f7a5-476e-4615-977b-c09a317f0082
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0cbbf539346b","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f720f7a5-476e-4615-977b-c09a317f0082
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
Location: /v1/conversations/cnv_85aee95b-01a3-4138-bae8-f442275ab217
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_85aee95b-01a3-4138-bae8-f442275ab217","subject":"Error contract","status":"open","region":"eu","participants":["qa-d93b3da75b5e","qa-0cbbf539346b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.452352957Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-f6491fa7-6955-4ce0-82ad-b83c5fd4f984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6491fa7-6955-4ce0-82ad-b83c5fd4f984
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f6491fa7-6955-4ce0-82ad-b83c5fd4f984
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-f6491fa7-6955-4ce0-82ad-b83c5fd4f984","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7c2b23b9-260e-4117-a6ba-dfb1e591cdaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c2b23b9-260e-4117-a6ba-dfb1e591cdaf
Content-Type: application/json

--- request body ---
{"handle":"qa-0cbbf539346b","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c2b23b9-260e-4117-a6ba-dfb1e591cdaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cbe535cd-0857-4dd9-bd68-bc856105715c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8997303-43b5-4044-8319-5eda40c71302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8997303-43b5-4044-8319-5eda40c71302
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8997303-43b5-4044-8319-5eda40c71302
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
correlation: qa-ac48781d-cd70-4132-a316-383fcca7291b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac48781d-cd70-4132-a316-383fcca7291b
Content-Type: application/json

--- request body ---
{"handle":"qa-0cbbf539346b","password":"****"}

--- response: 401 in 33 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac48781d-cd70-4132-a316-383fcca7291b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ac48781d-cd70-4132-a316-383fcca7291b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-649ee6ae-efda-4ecc-83c4-6393b0faaacd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-649ee6ae-efda-4ecc-83c4-6393b0faaacd
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-649ee6ae-efda-4ecc-83c4-6393b0faaacd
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
correlation: qa-6d7fc008-33b3-4309-967a-a2aa4def360f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d7fc008-33b3-4309-967a-a2aa4def360f
Content-Type: application/json

--- request body ---
{"handle":"qa-d93b3da75b5e","password":"****"}

--- response: 401 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d7fc008-33b3-4309-967a-a2aa4def360f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d7fc008-33b3-4309-967a-a2aa4def360f"}
```
