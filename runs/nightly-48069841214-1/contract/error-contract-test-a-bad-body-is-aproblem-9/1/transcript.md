# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-fae55878-f191-4cc2-8a3b-728faa66bdea` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-b57860fe-2caf-4da6-8cf1-8423cc432e99` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-d4bc7071-7a04-453c-83d6-b84cda2fd3a4` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-acfcbf7b-afa4-40d6-89f9-cf1737fb8017` |
| 5 | `POST /v1/conversations` | 400 | 16 | `qa-a6af9871-ba1c-4f69-95cb-4e3057032c24` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-1fb8bf00-4edd-4d19-a0f2-ec0c1517cdcb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-b495fbf7-5c60-4514-9e16-370cb0c078da` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-3b226ee0-15b6-448a-ab66-869057feced5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-df15d9ee-09e8-4d80-bafd-b91cfbb8b8a7` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-171a067f-49dd-4e12-9a5e-b1a080e7a966` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fae55878-f191-4cc2-8a3b-728faa66bdea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fae55878-f191-4cc2-8a3b-728faa66bdea
Content-Type: application/json

--- request body ---
{"handle":"qa-7ac16a2fcd2b","displayName":"QA 7ac16a2fcd2b","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fae55878-f191-4cc2-8a3b-728faa66bdea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Location: /v1/accounts/qa-7ac16a2fcd2b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd3b4124-05d3-462b-8787-2c83631c078e","handle":"qa-7ac16a2fcd2b","displayName":"QA 7ac16a2fcd2b","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.795782369Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b57860fe-2caf-4da6-8cf1-8423cc432e99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b57860fe-2caf-4da6-8cf1-8423cc432e99
Content-Type: application/json

--- request body ---
{"handle":"qa-c4d862099a65","displayName":"QA c4d862099a65","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b57860fe-2caf-4da6-8cf1-8423cc432e99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Location: /v1/accounts/qa-c4d862099a65
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e146c1d6-f58a-420f-ad44-20fc7a965131","handle":"qa-c4d862099a65","displayName":"QA c4d862099a65","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.846997553Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d4bc7071-7a04-453c-83d6-b84cda2fd3a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4bc7071-7a04-453c-83d6-b84cda2fd3a4
Content-Type: application/json

--- request body ---
{"handle":"qa-7ac16a2fcd2b","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4bc7071-7a04-453c-83d6-b84cda2fd3a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd3b4124-05d3-462b-8787-2c83631c078e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-acfcbf7b-afa4-40d6-89f9-cf1737fb8017

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acfcbf7b-afa4-40d6-89f9-cf1737fb8017
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c4d862099a65","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-acfcbf7b-afa4-40d6-89f9-cf1737fb8017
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
Location: /v1/conversations/cnv_6653858a-1fe7-42bd-94c4-9acba9fad9e7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6653858a-1fe7-42bd-94c4-9acba9fad9e7","subject":"Error contract","status":"open","region":"eu","participants":["qa-7ac16a2fcd2b","qa-c4d862099a65"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.936553682Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-a6af9871-ba1c-4f69-95cb-4e3057032c24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6af9871-ba1c-4f69-95cb-4e3057032c24
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6af9871-ba1c-4f69-95cb-4e3057032c24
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-a6af9871-ba1c-4f69-95cb-4e3057032c24"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1fb8bf00-4edd-4d19-a0f2-ec0c1517cdcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fb8bf00-4edd-4d19-a0f2-ec0c1517cdcb
Content-Type: application/json

--- request body ---
{"handle":"qa-c4d862099a65","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fb8bf00-4edd-4d19-a0f2-ec0c1517cdcb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e146c1d6-f58a-420f-ad44-20fc7a965131"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b495fbf7-5c60-4514-9e16-370cb0c078da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b495fbf7-5c60-4514-9e16-370cb0c078da
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b495fbf7-5c60-4514-9e16-370cb0c078da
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
correlation: qa-3b226ee0-15b6-448a-ab66-869057feced5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b226ee0-15b6-448a-ab66-869057feced5
Content-Type: application/json

--- request body ---
{"handle":"qa-c4d862099a65","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b226ee0-15b6-448a-ab66-869057feced5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b226ee0-15b6-448a-ab66-869057feced5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-df15d9ee-09e8-4d80-bafd-b91cfbb8b8a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df15d9ee-09e8-4d80-bafd-b91cfbb8b8a7
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-df15d9ee-09e8-4d80-bafd-b91cfbb8b8a7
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
correlation: qa-171a067f-49dd-4e12-9a5e-b1a080e7a966

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-171a067f-49dd-4e12-9a5e-b1a080e7a966
Content-Type: application/json

--- request body ---
{"handle":"qa-7ac16a2fcd2b","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-171a067f-49dd-4e12-9a5e-b1a080e7a966
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-171a067f-49dd-4e12-9a5e-b1a080e7a966"}
```
