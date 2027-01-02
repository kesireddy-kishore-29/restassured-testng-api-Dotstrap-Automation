# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 550 | `qa-1316098f-c9e7-4fe7-8333-77087b0190fc` |
| 2 | `POST /v1/accounts` | 201 | 67 | `qa-234eaab2-8b44-4fae-8d61-b5039aafe786` |
| 3 | `POST /v1/auth/token` | 200 | 76 | `qa-fc0b2068-7c3b-41b3-ab2f-b841e66c7e28` |
| 4 | `POST /v1/conversations` | 201 | 70 | `qa-bc9a4a9e-937c-49ad-be66-4f85770fd64c` |
| 5 | `POST /v1/auth/token` | 503 | 42 | `qa-f81b2806-d2b8-4171-a34b-8bc042783b90` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-dcc38194-af6b-40af-8da7-6be6a98da5ae` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-cfd92959-38aa-48aa-a8ce-070bb723ac09` |
| 8 | `POST /v1/auth/token` | 401 | 36 | `qa-fb45ef8e-f9cf-4337-910f-fdb0b8c4cdda` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-2c63d208-d4cc-4b8b-baf4-e3efc0ff5a88` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-b25911af-d1e4-486a-a347-43e7107c3fc7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1316098f-c9e7-4fe7-8333-77087b0190fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1316098f-c9e7-4fe7-8333-77087b0190fc
Content-Type: application/json

--- request body ---
{"handle":"qa-9b54b1a75faf","displayName":"QA 9b54b1a75faf","password":"****","region":"eu"}

--- response: 201 in 550 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1316098f-c9e7-4fe7-8333-77087b0190fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-9b54b1a75faf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a3a19694-9db8-408b-9eb0-ee2982a43e9e","handle":"qa-9b54b1a75faf","displayName":"QA 9b54b1a75faf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.219163154Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-234eaab2-8b44-4fae-8d61-b5039aafe786

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-234eaab2-8b44-4fae-8d61-b5039aafe786
Content-Type: application/json

--- request body ---
{"handle":"qa-7e4c92591329","displayName":"QA 7e4c92591329","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-234eaab2-8b44-4fae-8d61-b5039aafe786
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-7e4c92591329
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6904184-0cf8-4c5f-b0fe-4413510fd6c6","handle":"qa-7e4c92591329","displayName":"QA 7e4c92591329","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.662943502Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fc0b2068-7c3b-41b3-ab2f-b841e66c7e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc0b2068-7c3b-41b3-ab2f-b841e66c7e28
Content-Type: application/json

--- request body ---
{"handle":"qa-9b54b1a75faf","password":"****"}

--- response: 200 in 76 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc0b2068-7c3b-41b3-ab2f-b841e66c7e28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a3a19694-9db8-408b-9eb0-ee2982a43e9e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bc9a4a9e-937c-49ad-be66-4f85770fd64c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc9a4a9e-937c-49ad-be66-4f85770fd64c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7e4c92591329","subject":"Error contract","message":"Hi"}

--- response: 201 in 70 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc9a4a9e-937c-49ad-be66-4f85770fd64c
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
Location: /v1/conversations/cnv_685f8463-ad4f-4e73-96f4-b6d88eb5e727
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_685f8463-ad4f-4e73-96f4-b6d88eb5e727","subject":"Error contract","status":"open","region":"eu","participants":["qa-9b54b1a75faf","qa-7e4c92591329"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.879024304Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f81b2806-d2b8-4171-a34b-8bc042783b90

--- request headers ---
Accept: application/json
X-Fault-Key: 380c5150-4db3-47c9-838f-395d075e1f11
X-Fault: unavailable-once
X-Correlation-Id: qa-f81b2806-d2b8-4171-a34b-8bc042783b90
Content-Type: application/json

--- request body ---
{"handle":"qa-9b54b1a75faf","password":"****"}

--- response: 503 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f81b2806-d2b8-4171-a34b-8bc042783b90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-f81b2806-d2b8-4171-a34b-8bc042783b90"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dcc38194-af6b-40af-8da7-6be6a98da5ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcc38194-af6b-40af-8da7-6be6a98da5ae
Content-Type: application/json

--- request body ---
{"handle":"qa-7e4c92591329","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcc38194-af6b-40af-8da7-6be6a98da5ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6904184-0cf8-4c5f-b0fe-4413510fd6c6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cfd92959-38aa-48aa-a8ce-070bb723ac09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfd92959-38aa-48aa-a8ce-070bb723ac09
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cfd92959-38aa-48aa-a8ce-070bb723ac09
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
correlation: qa-fb45ef8e-f9cf-4337-910f-fdb0b8c4cdda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb45ef8e-f9cf-4337-910f-fdb0b8c4cdda
Content-Type: application/json

--- request body ---
{"handle":"qa-7e4c92591329","password":"****"}

--- response: 401 in 36 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb45ef8e-f9cf-4337-910f-fdb0b8c4cdda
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb45ef8e-f9cf-4337-910f-fdb0b8c4cdda"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2c63d208-d4cc-4b8b-baf4-e3efc0ff5a88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c63d208-d4cc-4b8b-baf4-e3efc0ff5a88
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2c63d208-d4cc-4b8b-baf4-e3efc0ff5a88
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
correlation: qa-b25911af-d1e4-486a-a347-43e7107c3fc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b25911af-d1e4-486a-a347-43e7107c3fc7
Content-Type: application/json

--- request body ---
{"handle":"qa-9b54b1a75faf","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b25911af-d1e4-486a-a347-43e7107c3fc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b25911af-d1e4-486a-a347-43e7107c3fc7"}
```
