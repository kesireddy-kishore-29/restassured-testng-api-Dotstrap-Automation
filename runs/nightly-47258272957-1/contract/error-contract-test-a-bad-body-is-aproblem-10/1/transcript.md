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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-4cba6ebf-006a-4d36-808f-741bd0b9a4d9` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-c21ee959-5f0c-4bb6-b561-6ca8dcf9e4c7` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-6ca2c7a3-f3ec-4c40-a27d-d876aa500a31` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-08b92d69-da6f-49e9-8441-7ad5b48107e9` |
| 5 | `POST /v1/conversations` | 415 | 18 | `qa-db88efab-76c7-4667-9914-059fb99af930` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-375096d1-4786-43c0-a691-76007059ef20` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-4bb10a1f-a6e0-4dd6-944d-6d07ae2e5429` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-0b5f1017-f88e-41d8-9f14-c396118276bb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-6a4bc264-65cf-468f-80ea-00d4dd5f8926` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-18d3adb5-e983-44c1-a860-658105b0938d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4cba6ebf-006a-4d36-808f-741bd0b9a4d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cba6ebf-006a-4d36-808f-741bd0b9a4d9
Content-Type: application/json

--- request body ---
{"handle":"qa-f253e91761aa","displayName":"QA f253e91761aa","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cba6ebf-006a-4d36-808f-741bd0b9a4d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Location: /v1/accounts/qa-f253e91761aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c027344f-d461-46d5-aeef-c10ecf9e6425","handle":"qa-f253e91761aa","displayName":"QA f253e91761aa","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.395210006Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c21ee959-5f0c-4bb6-b561-6ca8dcf9e4c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c21ee959-5f0c-4bb6-b561-6ca8dcf9e4c7
Content-Type: application/json

--- request body ---
{"handle":"qa-a084efe3418b","displayName":"QA a084efe3418b","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c21ee959-5f0c-4bb6-b561-6ca8dcf9e4c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 6
Location: /v1/accounts/qa-a084efe3418b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1aca78c8-25c3-40e5-a626-bf4c5abb596b","handle":"qa-a084efe3418b","displayName":"QA a084efe3418b","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.439028716Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6ca2c7a3-f3ec-4c40-a27d-d876aa500a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ca2c7a3-f3ec-4c40-a27d-d876aa500a31
Content-Type: application/json

--- request body ---
{"handle":"qa-f253e91761aa","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ca2c7a3-f3ec-4c40-a27d-d876aa500a31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c027344f-d461-46d5-aeef-c10ecf9e6425"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-08b92d69-da6f-49e9-8441-7ad5b48107e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08b92d69-da6f-49e9-8441-7ad5b48107e9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a084efe3418b","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-08b92d69-da6f-49e9-8441-7ad5b48107e9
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
Location: /v1/conversations/cnv_81d47efd-7525-4490-91e3-61aab3c9a8a8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_81d47efd-7525-4490-91e3-61aab3c9a8a8","subject":"Error contract","status":"open","region":"eu","participants":["qa-f253e91761aa","qa-a084efe3418b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.529422309Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-db88efab-76c7-4667-9914-059fb99af930

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db88efab-76c7-4667-9914-059fb99af930
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db88efab-76c7-4667-9914-059fb99af930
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-db88efab-76c7-4667-9914-059fb99af930"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-375096d1-4786-43c0-a691-76007059ef20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-375096d1-4786-43c0-a691-76007059ef20
Content-Type: application/json

--- request body ---
{"handle":"qa-a084efe3418b","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-375096d1-4786-43c0-a691-76007059ef20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aca78c8-25c3-40e5-a626-bf4c5abb596b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4bb10a1f-a6e0-4dd6-944d-6d07ae2e5429

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bb10a1f-a6e0-4dd6-944d-6d07ae2e5429
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4bb10a1f-a6e0-4dd6-944d-6d07ae2e5429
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
correlation: qa-0b5f1017-f88e-41d8-9f14-c396118276bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b5f1017-f88e-41d8-9f14-c396118276bb
Content-Type: application/json

--- request body ---
{"handle":"qa-a084efe3418b","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b5f1017-f88e-41d8-9f14-c396118276bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b5f1017-f88e-41d8-9f14-c396118276bb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a4bc264-65cf-468f-80ea-00d4dd5f8926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a4bc264-65cf-468f-80ea-00d4dd5f8926
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a4bc264-65cf-468f-80ea-00d4dd5f8926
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
correlation: qa-18d3adb5-e983-44c1-a860-658105b0938d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18d3adb5-e983-44c1-a860-658105b0938d
Content-Type: application/json

--- request body ---
{"handle":"qa-f253e91761aa","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18d3adb5-e983-44c1-a860-658105b0938d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18d3adb5-e983-44c1-a860-658105b0938d"}
```
