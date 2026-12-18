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
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-1bb42d1f-20be-403f-90a7-f763bcc1715f` |
| 2 | `POST /v1/accounts` | 201 | 56 | `qa-2b7bc7b6-2231-4279-8a05-03a6f107fb4e` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-53e4d47e-82cb-4988-b5d7-d070576a987b` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-dd9fc2be-3fba-4855-9065-e7de8482ec31` |
| 5 | `POST /v1/conversations` | 422 | 18 | `qa-c3a197c1-d808-4b70-942a-d018c765572a` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-3c8953de-a923-4363-9137-df5061705817` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-a168ff34-28ec-4c36-8b31-8a2e52d8aa9b` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-94c4a059-0218-4c9f-8a33-21e683cbe6d6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-95473784-21f5-459a-8e42-9b58ec6bd6ef` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-0e67ace6-befa-4c97-9142-d675c8542dac` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1bb42d1f-20be-403f-90a7-f763bcc1715f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bb42d1f-20be-403f-90a7-f763bcc1715f
Content-Type: application/json

--- request body ---
{"handle":"qa-b4462281dc41","displayName":"QA b4462281dc41","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bb42d1f-20be-403f-90a7-f763bcc1715f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Location: /v1/accounts/qa-b4462281dc41
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03be0301-9f53-485a-8826-6462822cdb4d","handle":"qa-b4462281dc41","displayName":"QA b4462281dc41","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.896346863Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2b7bc7b6-2231-4279-8a05-03a6f107fb4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b7bc7b6-2231-4279-8a05-03a6f107fb4e
Content-Type: application/json

--- request body ---
{"handle":"qa-49c4eeabd262","displayName":"QA 49c4eeabd262","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b7bc7b6-2231-4279-8a05-03a6f107fb4e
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
Location: /v1/accounts/qa-49c4eeabd262
X-Served-Region: eu
Content-Length: 181

{"id":"acc_341fbdd3-ac64-4d20-b4ae-8119167c551b","handle":"qa-49c4eeabd262","displayName":"QA 49c4eeabd262","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.963391680Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-53e4d47e-82cb-4988-b5d7-d070576a987b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53e4d47e-82cb-4988-b5d7-d070576a987b
Content-Type: application/json

--- request body ---
{"handle":"qa-b4462281dc41","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-53e4d47e-82cb-4988-b5d7-d070576a987b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03be0301-9f53-485a-8826-6462822cdb4d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dd9fc2be-3fba-4855-9065-e7de8482ec31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd9fc2be-3fba-4855-9065-e7de8482ec31
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-49c4eeabd262","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd9fc2be-3fba-4855-9065-e7de8482ec31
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
Location: /v1/conversations/cnv_aa1f58fe-b877-446d-8432-490a1cef45e3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_aa1f58fe-b877-446d-8432-490a1cef45e3","subject":"Error contract","status":"open","region":"eu","participants":["qa-b4462281dc41","qa-49c4eeabd262"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.084996619Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c3a197c1-d808-4b70-942a-d018c765572a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3a197c1-d808-4b70-942a-d018c765572a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-49c4eeabd262","subject":" ","message":"Hi"}

--- response: 422 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3a197c1-d808-4b70-942a-d018c765572a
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-c3a197c1-d808-4b70-942a-d018c765572a","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3c8953de-a923-4363-9137-df5061705817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c8953de-a923-4363-9137-df5061705817
Content-Type: application/json

--- request body ---
{"handle":"qa-49c4eeabd262","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c8953de-a923-4363-9137-df5061705817
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_341fbdd3-ac64-4d20-b4ae-8119167c551b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a168ff34-28ec-4c36-8b31-8a2e52d8aa9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a168ff34-28ec-4c36-8b31-8a2e52d8aa9b
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a168ff34-28ec-4c36-8b31-8a2e52d8aa9b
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
correlation: qa-94c4a059-0218-4c9f-8a33-21e683cbe6d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94c4a059-0218-4c9f-8a33-21e683cbe6d6
Content-Type: application/json

--- request body ---
{"handle":"qa-49c4eeabd262","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94c4a059-0218-4c9f-8a33-21e683cbe6d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94c4a059-0218-4c9f-8a33-21e683cbe6d6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95473784-21f5-459a-8e42-9b58ec6bd6ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95473784-21f5-459a-8e42-9b58ec6bd6ef
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95473784-21f5-459a-8e42-9b58ec6bd6ef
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
correlation: qa-0e67ace6-befa-4c97-9142-d675c8542dac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e67ace6-befa-4c97-9142-d675c8542dac
Content-Type: application/json

--- request body ---
{"handle":"qa-b4462281dc41","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e67ace6-befa-4c97-9142-d675c8542dac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e67ace6-befa-4c97-9142-d675c8542dac"}
```
