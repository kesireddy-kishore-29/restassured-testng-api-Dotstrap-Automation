# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-07f4dd8c-0c3a-469f-823b-b3bddea8fa3b` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-b75ce85b-bc0c-49ff-9cd0-3c43ce3a5ecb` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-11cb69ac-0bee-4203-8ea9-4f66b975bc92` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-91a53ecb-1133-473f-be23-3e01b7099c45` |
| 5 | `POST /v1/accounts` | 415 | 22 | `qa-86977064-9c49-469b-a5c8-5a86df99ef72` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-b9f19174-ddaf-4bb0-a574-61ea0112aa62` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-d7b34d9a-64b8-49ff-839a-260f518e611b` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-ad6c8152-5c65-4ab0-afe1-9ce6441a40de` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-b858befe-28e5-46cb-9582-3712a4586e8f` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-a21b8270-77e0-4232-8c0e-b3017df6dd79` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-07f4dd8c-0c3a-469f-823b-b3bddea8fa3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07f4dd8c-0c3a-469f-823b-b3bddea8fa3b
Content-Type: application/json

--- request body ---
{"handle":"qa-2a4442ec4938","displayName":"QA 2a4442ec4938","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-07f4dd8c-0c3a-469f-823b-b3bddea8fa3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Location: /v1/accounts/qa-2a4442ec4938
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1283b3b-f1a6-4761-99f0-dc1ce257e25c","handle":"qa-2a4442ec4938","displayName":"QA 2a4442ec4938","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.581268963Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b75ce85b-bc0c-49ff-9cd0-3c43ce3a5ecb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b75ce85b-bc0c-49ff-9cd0-3c43ce3a5ecb
Content-Type: application/json

--- request body ---
{"handle":"qa-985fe5107daf","displayName":"QA 985fe5107daf","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b75ce85b-bc0c-49ff-9cd0-3c43ce3a5ecb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Location: /v1/accounts/qa-985fe5107daf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_774fbe26-55c6-4110-8021-0223be68623c","handle":"qa-985fe5107daf","displayName":"QA 985fe5107daf","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.670453593Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-11cb69ac-0bee-4203-8ea9-4f66b975bc92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11cb69ac-0bee-4203-8ea9-4f66b975bc92
Content-Type: application/json

--- request body ---
{"handle":"qa-2a4442ec4938","password":"****"}

--- response: 200 in 50 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-11cb69ac-0bee-4203-8ea9-4f66b975bc92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1283b3b-f1a6-4761-99f0-dc1ce257e25c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-91a53ecb-1133-473f-be23-3e01b7099c45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91a53ecb-1133-473f-be23-3e01b7099c45
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-985fe5107daf","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-91a53ecb-1133-473f-be23-3e01b7099c45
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
Location: /v1/conversations/cnv_47b37668-8c56-4b98-96c1-a529a9333eb5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_47b37668-8c56-4b98-96c1-a529a9333eb5","subject":"Error contract","status":"open","region":"eu","participants":["qa-2a4442ec4938","qa-985fe5107daf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.780339263Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-86977064-9c49-469b-a5c8-5a86df99ef72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86977064-9c49-469b-a5c8-5a86df99ef72
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86977064-9c49-469b-a5c8-5a86df99ef72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-86977064-9c49-469b-a5c8-5a86df99ef72"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b9f19174-ddaf-4bb0-a574-61ea0112aa62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9f19174-ddaf-4bb0-a574-61ea0112aa62
Content-Type: application/json

--- request body ---
{"handle":"qa-985fe5107daf","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9f19174-ddaf-4bb0-a574-61ea0112aa62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_774fbe26-55c6-4110-8021-0223be68623c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d7b34d9a-64b8-49ff-839a-260f518e611b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7b34d9a-64b8-49ff-839a-260f518e611b
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d7b34d9a-64b8-49ff-839a-260f518e611b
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
correlation: qa-ad6c8152-5c65-4ab0-afe1-9ce6441a40de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad6c8152-5c65-4ab0-afe1-9ce6441a40de
Content-Type: application/json

--- request body ---
{"handle":"qa-985fe5107daf","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad6c8152-5c65-4ab0-afe1-9ce6441a40de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad6c8152-5c65-4ab0-afe1-9ce6441a40de"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b858befe-28e5-46cb-9582-3712a4586e8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b858befe-28e5-46cb-9582-3712a4586e8f
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b858befe-28e5-46cb-9582-3712a4586e8f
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a21b8270-77e0-4232-8c0e-b3017df6dd79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a21b8270-77e0-4232-8c0e-b3017df6dd79
Content-Type: application/json

--- request body ---
{"handle":"qa-2a4442ec4938","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a21b8270-77e0-4232-8c0e-b3017df6dd79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a21b8270-77e0-4232-8c0e-b3017df6dd79"}
```
