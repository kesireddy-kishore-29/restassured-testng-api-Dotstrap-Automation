# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-fcf69592-a20f-4700-8b73-2e5dd6092a64` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-e26ecdd2-8d65-42e5-8020-8a522c79ee65` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-dbf5bd1d-e5e0-44ea-ba66-a8c555082945` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-00f5e335-1154-4959-84fb-2e9f5beb55d5` |
| 5 | `POST /v1/accounts` | 503 | 12 | `qa-2d299542-7a76-4b9a-9a9a-4d6dd3e364c8` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-ee812f9b-c749-4291-a41e-58ef522da922` |
| 7 | `DELETE /v1/accounts/me` | 204 | 42 | `qa-05edbe22-4025-4c48-926a-82eca9534867` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-a59d89c4-ddb0-437c-a2c7-d071a3785b24` |
| 9 | `DELETE /v1/accounts/me` | 204 | 52 | `qa-48959400-b0ed-477a-aecc-9f3223d99a83` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-88573849-a5bb-4ad8-8646-a32fcb369233` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fcf69592-a20f-4700-8b73-2e5dd6092a64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcf69592-a20f-4700-8b73-2e5dd6092a64
Content-Type: application/json

--- request body ---
{"handle":"qa-98eaf596f2b9","displayName":"QA 98eaf596f2b9","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcf69592-a20f-4700-8b73-2e5dd6092a64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Location: /v1/accounts/qa-98eaf596f2b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd6e2f4e-d6b7-493b-b049-e604ad678438","handle":"qa-98eaf596f2b9","displayName":"QA 98eaf596f2b9","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.892254941Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e26ecdd2-8d65-42e5-8020-8a522c79ee65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e26ecdd2-8d65-42e5-8020-8a522c79ee65
Content-Type: application/json

--- request body ---
{"handle":"qa-0adb4ac55add","displayName":"QA 0adb4ac55add","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e26ecdd2-8d65-42e5-8020-8a522c79ee65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Location: /v1/accounts/qa-0adb4ac55add
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fa890a1e-286d-4ee0-9b29-e4bfdb1d7a19","handle":"qa-0adb4ac55add","displayName":"QA 0adb4ac55add","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.955354047Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dbf5bd1d-e5e0-44ea-ba66-a8c555082945

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbf5bd1d-e5e0-44ea-ba66-a8c555082945
Content-Type: application/json

--- request body ---
{"handle":"qa-98eaf596f2b9","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbf5bd1d-e5e0-44ea-ba66-a8c555082945
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd6e2f4e-d6b7-493b-b049-e604ad678438"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-00f5e335-1154-4959-84fb-2e9f5beb55d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00f5e335-1154-4959-84fb-2e9f5beb55d5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0adb4ac55add","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-00f5e335-1154-4959-84fb-2e9f5beb55d5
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
Location: /v1/conversations/cnv_50e85cf7-faee-4b89-bf08-8cf9605a4326
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_50e85cf7-faee-4b89-bf08-8cf9605a4326","subject":"Error contract","status":"open","region":"eu","participants":["qa-98eaf596f2b9","qa-0adb4ac55add"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.108672639Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-2d299542-7a76-4b9a-9a9a-4d6dd3e364c8

--- request headers ---
Accept: application/json
X-Fault-Key: 214ac6ea-6ec3-43a4-879f-5415f4dfa391
X-Fault: unavailable-once
X-Correlation-Id: qa-2d299542-7a76-4b9a-9a9a-4d6dd3e364c8
Content-Type: application/json

--- request body ---
{"handle":"qa-a045691188c6","displayName":"QA a045691188c6","password":"****","region":"eu"}

--- response: 503 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d299542-7a76-4b9a-9a9a-4d6dd3e364c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-2d299542-7a76-4b9a-9a9a-4d6dd3e364c8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ee812f9b-c749-4291-a41e-58ef522da922

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee812f9b-c749-4291-a41e-58ef522da922
Content-Type: application/json

--- request body ---
{"handle":"qa-0adb4ac55add","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee812f9b-c749-4291-a41e-58ef522da922
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa890a1e-286d-4ee0-9b29-e4bfdb1d7a19"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05edbe22-4025-4c48-926a-82eca9534867

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05edbe22-4025-4c48-926a-82eca9534867
Content-Type: application/json

--- response: 204 in 42 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05edbe22-4025-4c48-926a-82eca9534867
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
correlation: qa-a59d89c4-ddb0-437c-a2c7-d071a3785b24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a59d89c4-ddb0-437c-a2c7-d071a3785b24
Content-Type: application/json

--- request body ---
{"handle":"qa-0adb4ac55add","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a59d89c4-ddb0-437c-a2c7-d071a3785b24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a59d89c4-ddb0-437c-a2c7-d071a3785b24"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48959400-b0ed-477a-aecc-9f3223d99a83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48959400-b0ed-477a-aecc-9f3223d99a83
Content-Type: application/json

--- response: 204 in 52 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48959400-b0ed-477a-aecc-9f3223d99a83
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
correlation: qa-88573849-a5bb-4ad8-8646-a32fcb369233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88573849-a5bb-4ad8-8646-a32fcb369233
Content-Type: application/json

--- request body ---
{"handle":"qa-98eaf596f2b9","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88573849-a5bb-4ad8-8646-a32fcb369233
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88573849-a5bb-4ad8-8646-a32fcb369233"}
```
