# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-e6ca9102-437a-4b4a-82fb-e6ef916bab72` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-e5b51b22-663e-4cab-be74-6aeea4fa2947` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-e7b2c221-1ffc-433b-a2fe-23423a004286` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-8af0b86d-e644-4f13-9cd3-20238053c5ba` |
| 5 | `POST /v1/accounts` | 400 | 25 | `qa-a8497438-d9b5-40e9-9364-08928bddecfa` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-2dfbf377-e3a3-46b2-9aa6-4b3ee59869ac` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-192a2a7f-735b-46fe-b5de-4f597ce1bcae` |
| 8 | `POST /v1/auth/token` | 401 | 37 | `qa-12e4e137-13d2-4fa7-98a6-375f84bbca97` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-b86bff06-a843-4257-ac1b-91685c659d94` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-9f593698-f38b-4c5d-b9c9-36c5fb3060ca` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6ca9102-437a-4b4a-82fb-e6ef916bab72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6ca9102-437a-4b4a-82fb-e6ef916bab72
Content-Type: application/json

--- request body ---
{"handle":"qa-b371527e2f36","displayName":"QA b371527e2f36","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6ca9102-437a-4b4a-82fb-e6ef916bab72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-b371527e2f36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ba04c9d-97bc-43aa-90a6-87005128ebdc","handle":"qa-b371527e2f36","displayName":"QA b371527e2f36","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.241343314Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e5b51b22-663e-4cab-be74-6aeea4fa2947

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5b51b22-663e-4cab-be74-6aeea4fa2947
Content-Type: application/json

--- request body ---
{"handle":"qa-8a4fb162babe","displayName":"QA 8a4fb162babe","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5b51b22-663e-4cab-be74-6aeea4fa2947
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Location: /v1/accounts/qa-8a4fb162babe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2584114c-0341-46a8-aaf3-067a8c7ea61f","handle":"qa-8a4fb162babe","displayName":"QA 8a4fb162babe","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.288289480Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e7b2c221-1ffc-433b-a2fe-23423a004286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7b2c221-1ffc-433b-a2fe-23423a004286
Content-Type: application/json

--- request body ---
{"handle":"qa-b371527e2f36","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7b2c221-1ffc-433b-a2fe-23423a004286
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ba04c9d-97bc-43aa-90a6-87005128ebdc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8af0b86d-e644-4f13-9cd3-20238053c5ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8af0b86d-e644-4f13-9cd3-20238053c5ba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8a4fb162babe","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8af0b86d-e644-4f13-9cd3-20238053c5ba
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
Location: /v1/conversations/cnv_29d0cade-97a3-4394-bbf1-c8a8b777f561
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_29d0cade-97a3-4394-bbf1-c8a8b777f561","subject":"Error contract","status":"open","region":"eu","participants":["qa-b371527e2f36","qa-8a4fb162babe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.369145398Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-a8497438-d9b5-40e9-9364-08928bddecfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8497438-d9b5-40e9-9364-08928bddecfa
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8497438-d9b5-40e9-9364-08928bddecfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-a8497438-d9b5-40e9-9364-08928bddecfa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2dfbf377-e3a3-46b2-9aa6-4b3ee59869ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dfbf377-e3a3-46b2-9aa6-4b3ee59869ac
Content-Type: application/json

--- request body ---
{"handle":"qa-8a4fb162babe","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dfbf377-e3a3-46b2-9aa6-4b3ee59869ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2584114c-0341-46a8-aaf3-067a8c7ea61f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-192a2a7f-735b-46fe-b5de-4f597ce1bcae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-192a2a7f-735b-46fe-b5de-4f597ce1bcae
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-192a2a7f-735b-46fe-b5de-4f597ce1bcae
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
correlation: qa-12e4e137-13d2-4fa7-98a6-375f84bbca97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12e4e137-13d2-4fa7-98a6-375f84bbca97
Content-Type: application/json

--- request body ---
{"handle":"qa-8a4fb162babe","password":"****"}

--- response: 401 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12e4e137-13d2-4fa7-98a6-375f84bbca97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-12e4e137-13d2-4fa7-98a6-375f84bbca97"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b86bff06-a843-4257-ac1b-91685c659d94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b86bff06-a843-4257-ac1b-91685c659d94
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b86bff06-a843-4257-ac1b-91685c659d94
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
correlation: qa-9f593698-f38b-4c5d-b9c9-36c5fb3060ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f593698-f38b-4c5d-b9c9-36c5fb3060ca
Content-Type: application/json

--- request body ---
{"handle":"qa-b371527e2f36","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f593698-f38b-4c5d-b9c9-36c5fb3060ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f593698-f38b-4c5d-b9c9-36c5fb3060ca"}
```
