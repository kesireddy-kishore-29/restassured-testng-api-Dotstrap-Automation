# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-b7d48a3e-dc97-4a56-92a3-85dbe097449a` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-5392656f-b681-4358-9bf4-1ba41cd25713` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-24e529a6-6dac-4dd7-98c7-86d7b51d16f7` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-31eefb59-2f7c-44de-9251-998df7f6fd45` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 9 | `qa-4f31215e-7c76-4ea0-ab80-e3c0e5aa7256` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-b00d8a5d-3a9c-4955-985b-1ca2417f13e6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-653d3edf-feb1-48b4-864f-6e0d03754212` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-be84f8ea-2616-442e-a8b0-ae4561ab452a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1762246f-6d59-4584-a029-fc0862e38b00` |
| 10 | `POST /v1/auth/token` | 401 | 39 | `qa-7359752a-9159-4b83-9e2c-954e5ec93d19` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b7d48a3e-dc97-4a56-92a3-85dbe097449a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7d48a3e-dc97-4a56-92a3-85dbe097449a
Content-Type: application/json

--- request body ---
{"handle":"qa-0027fff88af9","displayName":"QA 0027fff88af9","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7d48a3e-dc97-4a56-92a3-85dbe097449a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Location: /v1/accounts/qa-0027fff88af9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_07cce623-3a01-44f7-913d-a563e0bc7f3b","handle":"qa-0027fff88af9","displayName":"QA 0027fff88af9","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.179148959Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5392656f-b681-4358-9bf4-1ba41cd25713

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5392656f-b681-4358-9bf4-1ba41cd25713
Content-Type: application/json

--- request body ---
{"handle":"qa-058f6f71b6e0","displayName":"QA 058f6f71b6e0","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5392656f-b681-4358-9bf4-1ba41cd25713
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Location: /v1/accounts/qa-058f6f71b6e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ad6bdff2-c8df-43c7-a119-2f859f602fdb","handle":"qa-058f6f71b6e0","displayName":"QA 058f6f71b6e0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.221728539Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-24e529a6-6dac-4dd7-98c7-86d7b51d16f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24e529a6-6dac-4dd7-98c7-86d7b51d16f7
Content-Type: application/json

--- request body ---
{"handle":"qa-0027fff88af9","password":"****"}

--- response: 200 in 51 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-24e529a6-6dac-4dd7-98c7-86d7b51d16f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_07cce623-3a01-44f7-913d-a563e0bc7f3b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-31eefb59-2f7c-44de-9251-998df7f6fd45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31eefb59-2f7c-44de-9251-998df7f6fd45
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-058f6f71b6e0","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-31eefb59-2f7c-44de-9251-998df7f6fd45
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
Location: /v1/conversations/cnv_69eaaabf-5e55-4791-96f8-c97c059743b8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_69eaaabf-5e55-4791-96f8-c97c059743b8","subject":"Error contract","status":"open","region":"eu","participants":["qa-0027fff88af9","qa-058f6f71b6e0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.309429567Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_69eaaabf-5e55-4791-96f8-c97c059743b8/close
correlation: qa-4f31215e-7c76-4ea0-ab80-e3c0e5aa7256

--- request headers ---
Accept: application/json
X-Fault-Key: d1772a0e-092d-430d-b7fe-4648e9af7fc1
X-Fault: unavailable-once
X-Correlation-Id: qa-4f31215e-7c76-4ea0-ab80-e3c0e5aa7256
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f31215e-7c76-4ea0-ab80-e3c0e5aa7256
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_69eaaabf-5e55-4791-96f8-c97c059743b8/close","correlationId":"qa-4f31215e-7c76-4ea0-ab80-e3c0e5aa7256"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b00d8a5d-3a9c-4955-985b-1ca2417f13e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b00d8a5d-3a9c-4955-985b-1ca2417f13e6
Content-Type: application/json

--- request body ---
{"handle":"qa-058f6f71b6e0","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b00d8a5d-3a9c-4955-985b-1ca2417f13e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ad6bdff2-c8df-43c7-a119-2f859f602fdb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-653d3edf-feb1-48b4-864f-6e0d03754212

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-653d3edf-feb1-48b4-864f-6e0d03754212
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-653d3edf-feb1-48b4-864f-6e0d03754212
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
correlation: qa-be84f8ea-2616-442e-a8b0-ae4561ab452a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be84f8ea-2616-442e-a8b0-ae4561ab452a
Content-Type: application/json

--- request body ---
{"handle":"qa-058f6f71b6e0","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be84f8ea-2616-442e-a8b0-ae4561ab452a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be84f8ea-2616-442e-a8b0-ae4561ab452a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1762246f-6d59-4584-a029-fc0862e38b00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1762246f-6d59-4584-a029-fc0862e38b00
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1762246f-6d59-4584-a029-fc0862e38b00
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
correlation: qa-7359752a-9159-4b83-9e2c-954e5ec93d19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7359752a-9159-4b83-9e2c-954e5ec93d19
Content-Type: application/json

--- request body ---
{"handle":"qa-0027fff88af9","password":"****"}

--- response: 401 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7359752a-9159-4b83-9e2c-954e5ec93d19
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7359752a-9159-4b83-9e2c-954e5ec93d19"}
```
