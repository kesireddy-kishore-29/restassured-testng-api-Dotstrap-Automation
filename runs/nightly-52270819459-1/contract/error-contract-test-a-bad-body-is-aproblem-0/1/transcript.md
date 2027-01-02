# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 487 | `qa-cf75e02b-dfa7-4f4c-9931-2916a8fb685d` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-23d41612-946b-4aa3-9007-c2d15a757de2` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-619a9692-ea10-47d7-85ea-2ce373b486b1` |
| 4 | `POST /v1/conversations` | 201 | 65 | `qa-d7aefa5c-8ce8-4e4a-aba9-051d5a9e2876` |
| 5 | `POST /v1/auth/token` | 400 | 26 | `qa-f81eb8eb-97e1-4f89-b1fd-7ea7c16e4211` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-93b14ba2-1ea1-439e-848d-2b7bf1e65bf0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-0856aa66-e815-48c5-b2c2-22eeb16b2a3c` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-4e183c57-3cc5-4dec-a270-f9c8e1fa0e92` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-55c66702-0055-4c37-a349-a4a53a6cabdf` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-77178133-9990-467d-b85e-50091d4d7808` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cf75e02b-dfa7-4f4c-9931-2916a8fb685d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf75e02b-dfa7-4f4c-9931-2916a8fb685d
Content-Type: application/json

--- request body ---
{"handle":"qa-4d5690091cbe","displayName":"QA 4d5690091cbe","password":"****","region":"eu"}

--- response: 201 in 487 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf75e02b-dfa7-4f4c-9931-2916a8fb685d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-4d5690091cbe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_481ddbed-e5c1-4d1d-9401-215dd1140d9c","handle":"qa-4d5690091cbe","displayName":"QA 4d5690091cbe","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.986154834Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-23d41612-946b-4aa3-9007-c2d15a757de2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23d41612-946b-4aa3-9007-c2d15a757de2
Content-Type: application/json

--- request body ---
{"handle":"qa-a00ff6febc39","displayName":"QA a00ff6febc39","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-23d41612-946b-4aa3-9007-c2d15a757de2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-a00ff6febc39
X-Served-Region: eu
Content-Length: 181

{"id":"acc_71fcc40b-5cdd-4584-9a5d-890df62db427","handle":"qa-a00ff6febc39","displayName":"QA a00ff6febc39","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.384359534Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-619a9692-ea10-47d7-85ea-2ce373b486b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-619a9692-ea10-47d7-85ea-2ce373b486b1
Content-Type: application/json

--- request body ---
{"handle":"qa-4d5690091cbe","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-619a9692-ea10-47d7-85ea-2ce373b486b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_481ddbed-e5c1-4d1d-9401-215dd1140d9c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d7aefa5c-8ce8-4e4a-aba9-051d5a9e2876

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7aefa5c-8ce8-4e4a-aba9-051d5a9e2876
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a00ff6febc39","subject":"Error contract","message":"Hi"}

--- response: 201 in 65 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7aefa5c-8ce8-4e4a-aba9-051d5a9e2876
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
Location: /v1/conversations/cnv_d2242401-cd82-4823-beb6-6d55f6e4153e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d2242401-cd82-4823-beb6-6d55f6e4153e","subject":"Error contract","status":"open","region":"eu","participants":["qa-4d5690091cbe","qa-a00ff6febc39"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.559929980Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f81eb8eb-97e1-4f89-b1fd-7ea7c16e4211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f81eb8eb-97e1-4f89-b1fd-7ea7c16e4211
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f81eb8eb-97e1-4f89-b1fd-7ea7c16e4211
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-f81eb8eb-97e1-4f89-b1fd-7ea7c16e4211"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-93b14ba2-1ea1-439e-848d-2b7bf1e65bf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93b14ba2-1ea1-439e-848d-2b7bf1e65bf0
Content-Type: application/json

--- request body ---
{"handle":"qa-a00ff6febc39","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-93b14ba2-1ea1-439e-848d-2b7bf1e65bf0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71fcc40b-5cdd-4584-9a5d-890df62db427"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0856aa66-e815-48c5-b2c2-22eeb16b2a3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0856aa66-e815-48c5-b2c2-22eeb16b2a3c
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0856aa66-e815-48c5-b2c2-22eeb16b2a3c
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
correlation: qa-4e183c57-3cc5-4dec-a270-f9c8e1fa0e92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e183c57-3cc5-4dec-a270-f9c8e1fa0e92
Content-Type: application/json

--- request body ---
{"handle":"qa-a00ff6febc39","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e183c57-3cc5-4dec-a270-f9c8e1fa0e92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e183c57-3cc5-4dec-a270-f9c8e1fa0e92"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-55c66702-0055-4c37-a349-a4a53a6cabdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55c66702-0055-4c37-a349-a4a53a6cabdf
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-55c66702-0055-4c37-a349-a4a53a6cabdf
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-77178133-9990-467d-b85e-50091d4d7808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77178133-9990-467d-b85e-50091d4d7808
Content-Type: application/json

--- request body ---
{"handle":"qa-4d5690091cbe","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77178133-9990-467d-b85e-50091d4d7808
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77178133-9990-467d-b85e-50091d4d7808"}
```
