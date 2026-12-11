# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-97c0aa62-b765-4e22-ac61-14b4cbf71561` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-fd87980a-768c-43b8-b418-00bec103e07e` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-212178c4-0ebd-404f-a60c-cd31e62501cc` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-8108b9f2-6d88-4090-a65e-a058a4c3b8d2` |
| 5 | `POST /v1/conversations` | 422 | 43 | `qa-621a4ac7-e457-4d8e-9008-353714b641b2` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-0929dc82-a710-4aff-9408-79b4d5249acf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-0399245f-370a-4f30-8bff-f37cb78c0e26` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-468769ce-72b6-4d5d-b9d0-c4e6ce0b8ad7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-4ff6bcd3-b12a-4907-98c5-2a19d711c7b9` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-ce31bc0b-2d28-425b-8177-74cf68d67390` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-97c0aa62-b765-4e22-ac61-14b4cbf71561

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c0aa62-b765-4e22-ac61-14b4cbf71561
Content-Type: application/json

--- request body ---
{"handle":"qa-1906ed629c57","displayName":"QA 1906ed629c57","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-97c0aa62-b765-4e22-ac61-14b4cbf71561
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Location: /v1/accounts/qa-1906ed629c57
X-Served-Region: eu
Content-Length: 181

{"id":"acc_efffdced-69d4-4abc-a302-cd16d9ae3f94","handle":"qa-1906ed629c57","displayName":"QA 1906ed629c57","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.872061978Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fd87980a-768c-43b8-b418-00bec103e07e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd87980a-768c-43b8-b418-00bec103e07e
Content-Type: application/json

--- request body ---
{"handle":"qa-0a8c6dac8e5c","displayName":"QA 0a8c6dac8e5c","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd87980a-768c-43b8-b418-00bec103e07e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Location: /v1/accounts/qa-0a8c6dac8e5c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6ac6d88-8237-40ab-9662-a14920b31a35","handle":"qa-0a8c6dac8e5c","displayName":"QA 0a8c6dac8e5c","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.916889518Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-212178c4-0ebd-404f-a60c-cd31e62501cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-212178c4-0ebd-404f-a60c-cd31e62501cc
Content-Type: application/json

--- request body ---
{"handle":"qa-1906ed629c57","password":"****"}

--- response: 200 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-212178c4-0ebd-404f-a60c-cd31e62501cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_efffdced-69d4-4abc-a302-cd16d9ae3f94"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8108b9f2-6d88-4090-a65e-a058a4c3b8d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8108b9f2-6d88-4090-a65e-a058a4c3b8d2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0a8c6dac8e5c","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8108b9f2-6d88-4090-a65e-a058a4c3b8d2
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
Location: /v1/conversations/cnv_bae1cdc9-7b1b-480c-b585-d6f657d7a64a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bae1cdc9-7b1b-480c-b585-d6f657d7a64a","subject":"Error contract","status":"open","region":"eu","participants":["qa-1906ed629c57","qa-0a8c6dac8e5c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.005136544Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-621a4ac7-e457-4d8e-9008-353714b641b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-621a4ac7-e457-4d8e-9008-353714b641b2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0a8c6dac8e5c","subject":" ","message":"Hi"}

--- response: 422 in 43 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-621a4ac7-e457-4d8e-9008-353714b641b2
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-621a4ac7-e457-4d8e-9008-353714b641b2","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0929dc82-a710-4aff-9408-79b4d5249acf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0929dc82-a710-4aff-9408-79b4d5249acf
Content-Type: application/json

--- request body ---
{"handle":"qa-0a8c6dac8e5c","password":"****"}

--- response: 200 in 37 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0929dc82-a710-4aff-9408-79b4d5249acf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6ac6d88-8237-40ab-9662-a14920b31a35"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0399245f-370a-4f30-8bff-f37cb78c0e26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0399245f-370a-4f30-8bff-f37cb78c0e26
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0399245f-370a-4f30-8bff-f37cb78c0e26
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
correlation: qa-468769ce-72b6-4d5d-b9d0-c4e6ce0b8ad7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-468769ce-72b6-4d5d-b9d0-c4e6ce0b8ad7
Content-Type: application/json

--- request body ---
{"handle":"qa-0a8c6dac8e5c","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-468769ce-72b6-4d5d-b9d0-c4e6ce0b8ad7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-468769ce-72b6-4d5d-b9d0-c4e6ce0b8ad7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4ff6bcd3-b12a-4907-98c5-2a19d711c7b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ff6bcd3-b12a-4907-98c5-2a19d711c7b9
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4ff6bcd3-b12a-4907-98c5-2a19d711c7b9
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
correlation: qa-ce31bc0b-2d28-425b-8177-74cf68d67390

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce31bc0b-2d28-425b-8177-74cf68d67390
Content-Type: application/json

--- request body ---
{"handle":"qa-1906ed629c57","password":"****"}

--- response: 401 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce31bc0b-2d28-425b-8177-74cf68d67390
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce31bc0b-2d28-425b-8177-74cf68d67390"}
```
