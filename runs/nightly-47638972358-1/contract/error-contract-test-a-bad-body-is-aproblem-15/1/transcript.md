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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-d33bae5c-d638-4d34-9dc9-c6bc6810bbc4` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-7f7d5cc8-6b5f-4dc1-a83c-95efd8880ea9` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-501d0c80-ac31-4f75-b398-422a4aac497e` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-29610b51-c5af-429b-8492-154aca25d020` |
| 5 | `POST /v1/credits/purchases` | 400 | 9 | `qa-00c9b5cf-95be-44cb-b618-68323eddf386` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-f8b3e4a7-2827-4c61-878f-0a549ea7aadf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c292100c-7471-4f2e-893f-1bcc8693efd2` |
| 8 | `POST /v1/auth/token` | 401 | 35 | `qa-65e3f29d-df80-46e6-930e-816d778e923c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-3bc24c46-3e1e-4241-8bb2-e1990ddd1b52` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-10ee78f2-7f05-4931-82ec-e4c4029a64f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d33bae5c-d638-4d34-9dc9-c6bc6810bbc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d33bae5c-d638-4d34-9dc9-c6bc6810bbc4
Content-Type: application/json

--- request body ---
{"handle":"qa-bf05b5b8e9f1","displayName":"QA bf05b5b8e9f1","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-d33bae5c-d638-4d34-9dc9-c6bc6810bbc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Location: /v1/accounts/qa-bf05b5b8e9f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35e33a61-fba3-4c4c-a9ac-76364e2abc41","handle":"qa-bf05b5b8e9f1","displayName":"QA bf05b5b8e9f1","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.188553764Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7f7d5cc8-6b5f-4dc1-a83c-95efd8880ea9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f7d5cc8-6b5f-4dc1-a83c-95efd8880ea9
Content-Type: application/json

--- request body ---
{"handle":"qa-fbe498fcfefa","displayName":"QA fbe498fcfefa","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f7d5cc8-6b5f-4dc1-a83c-95efd8880ea9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Location: /v1/accounts/qa-fbe498fcfefa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30afd8f2-42c2-4998-bed5-f62a5fe63049","handle":"qa-fbe498fcfefa","displayName":"QA fbe498fcfefa","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.259475145Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-501d0c80-ac31-4f75-b398-422a4aac497e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-501d0c80-ac31-4f75-b398-422a4aac497e
Content-Type: application/json

--- request body ---
{"handle":"qa-bf05b5b8e9f1","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-501d0c80-ac31-4f75-b398-422a4aac497e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35e33a61-fba3-4c4c-a9ac-76364e2abc41"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-29610b51-c5af-429b-8492-154aca25d020

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29610b51-c5af-429b-8492-154aca25d020
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fbe498fcfefa","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-29610b51-c5af-429b-8492-154aca25d020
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
Location: /v1/conversations/cnv_475ed317-6669-4981-a8bb-f7eb7f252b3f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_475ed317-6669-4981-a8bb-f7eb7f252b3f","subject":"Error contract","status":"open","region":"eu","participants":["qa-bf05b5b8e9f1","qa-fbe498fcfefa"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.331758081Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-00c9b5cf-95be-44cb-b618-68323eddf386

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a83cc20d463d49f0a8f1df161b71fbf9
X-Correlation-Id: qa-00c9b5cf-95be-44cb-b618-68323eddf386
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00c9b5cf-95be-44cb-b618-68323eddf386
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-00c9b5cf-95be-44cb-b618-68323eddf386"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f8b3e4a7-2827-4c61-878f-0a549ea7aadf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8b3e4a7-2827-4c61-878f-0a549ea7aadf
Content-Type: application/json

--- request body ---
{"handle":"qa-fbe498fcfefa","password":"****"}

--- response: 200 in 39 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8b3e4a7-2827-4c61-878f-0a549ea7aadf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30afd8f2-42c2-4998-bed5-f62a5fe63049"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c292100c-7471-4f2e-893f-1bcc8693efd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c292100c-7471-4f2e-893f-1bcc8693efd2
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c292100c-7471-4f2e-893f-1bcc8693efd2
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
correlation: qa-65e3f29d-df80-46e6-930e-816d778e923c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65e3f29d-df80-46e6-930e-816d778e923c
Content-Type: application/json

--- request body ---
{"handle":"qa-fbe498fcfefa","password":"****"}

--- response: 401 in 35 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65e3f29d-df80-46e6-930e-816d778e923c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-65e3f29d-df80-46e6-930e-816d778e923c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3bc24c46-3e1e-4241-8bb2-e1990ddd1b52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bc24c46-3e1e-4241-8bb2-e1990ddd1b52
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3bc24c46-3e1e-4241-8bb2-e1990ddd1b52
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
correlation: qa-10ee78f2-7f05-4931-82ec-e4c4029a64f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10ee78f2-7f05-4931-82ec-e4c4029a64f7
Content-Type: application/json

--- request body ---
{"handle":"qa-bf05b5b8e9f1","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10ee78f2-7f05-4931-82ec-e4c4029a64f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-10ee78f2-7f05-4931-82ec-e4c4029a64f7"}
```
