# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-fcafcf9c-9f1c-48bb-9017-4f410888a1fb` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-4bf8e84e-9674-4e62-84e3-439bdbcccf13` |
| 3 | `POST /v1/auth/token` | 200 | 65 | `qa-640110a9-71de-40db-9a3a-ed558fdb32e4` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-30713e5b-9b83-4a7c-abc8-af50ca515e27` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 10 | `qa-2a02d612-75e1-4ab3-94e8-f0f656f37987` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-e305e090-50b5-4a72-8d59-a3c109cbd811` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-29b1c7f2-9660-4e4f-bc49-3dcca95f8a82` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-f159ac1d-c172-4884-a187-4d646f3c2b25` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-944b59ae-9a1c-47de-86c3-1639eae7a269` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-fe060a4c-0c94-46f2-9055-30106dc50fa1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fcafcf9c-9f1c-48bb-9017-4f410888a1fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcafcf9c-9f1c-48bb-9017-4f410888a1fb
Content-Type: application/json

--- request body ---
{"handle":"qa-f9a2abdaa0f1","displayName":"QA f9a2abdaa0f1","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcafcf9c-9f1c-48bb-9017-4f410888a1fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Location: /v1/accounts/qa-f9a2abdaa0f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ef99410e-ff96-4a0f-a728-7c6498190519","handle":"qa-f9a2abdaa0f1","displayName":"QA f9a2abdaa0f1","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.732631336Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4bf8e84e-9674-4e62-84e3-439bdbcccf13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf8e84e-9674-4e62-84e3-439bdbcccf13
Content-Type: application/json

--- request body ---
{"handle":"qa-3da0858c7e2e","displayName":"QA 3da0858c7e2e","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bf8e84e-9674-4e62-84e3-439bdbcccf13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Location: /v1/accounts/qa-3da0858c7e2e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99343f7e-1451-41de-9054-a0dcf8b18e47","handle":"qa-3da0858c7e2e","displayName":"QA 3da0858c7e2e","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.792053086Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-640110a9-71de-40db-9a3a-ed558fdb32e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-640110a9-71de-40db-9a3a-ed558fdb32e4
Content-Type: application/json

--- request body ---
{"handle":"qa-f9a2abdaa0f1","password":"****"}

--- response: 200 in 65 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-640110a9-71de-40db-9a3a-ed558fdb32e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ef99410e-ff96-4a0f-a728-7c6498190519"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-30713e5b-9b83-4a7c-abc8-af50ca515e27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30713e5b-9b83-4a7c-abc8-af50ca515e27
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3da0858c7e2e","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-30713e5b-9b83-4a7c-abc8-af50ca515e27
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
Location: /v1/conversations/cnv_b3796123-5ee3-4929-ad7c-38de70b64c99
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b3796123-5ee3-4929-ad7c-38de70b64c99","subject":"Error contract","status":"open","region":"eu","participants":["qa-f9a2abdaa0f1","qa-3da0858c7e2e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.900758545Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b3796123-5ee3-4929-ad7c-38de70b64c99/messages
correlation: qa-2a02d612-75e1-4ab3-94e8-f0f656f37987

--- request headers ---
Accept: application/json
X-Fault-Key: ae5f337f-6742-454f-8b4d-d109897b79fd
X-Fault: unavailable-once
X-Correlation-Id: qa-2a02d612-75e1-4ab3-94e8-f0f656f37987
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a02d612-75e1-4ab3-94e8-f0f656f37987
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_b3796123-5ee3-4929-ad7c-38de70b64c99/messages","correlationId":"qa-2a02d612-75e1-4ab3-94e8-f0f656f37987"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e305e090-50b5-4a72-8d59-a3c109cbd811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e305e090-50b5-4a72-8d59-a3c109cbd811
Content-Type: application/json

--- request body ---
{"handle":"qa-3da0858c7e2e","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e305e090-50b5-4a72-8d59-a3c109cbd811
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99343f7e-1451-41de-9054-a0dcf8b18e47"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29b1c7f2-9660-4e4f-bc49-3dcca95f8a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29b1c7f2-9660-4e4f-bc49-3dcca95f8a82
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29b1c7f2-9660-4e4f-bc49-3dcca95f8a82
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
correlation: qa-f159ac1d-c172-4884-a187-4d646f3c2b25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f159ac1d-c172-4884-a187-4d646f3c2b25
Content-Type: application/json

--- request body ---
{"handle":"qa-3da0858c7e2e","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f159ac1d-c172-4884-a187-4d646f3c2b25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f159ac1d-c172-4884-a187-4d646f3c2b25"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-944b59ae-9a1c-47de-86c3-1639eae7a269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-944b59ae-9a1c-47de-86c3-1639eae7a269
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-944b59ae-9a1c-47de-86c3-1639eae7a269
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
correlation: qa-fe060a4c-0c94-46f2-9055-30106dc50fa1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe060a4c-0c94-46f2-9055-30106dc50fa1
Content-Type: application/json

--- request body ---
{"handle":"qa-f9a2abdaa0f1","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe060a4c-0c94-46f2-9055-30106dc50fa1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe060a4c-0c94-46f2-9055-30106dc50fa1"}
```
