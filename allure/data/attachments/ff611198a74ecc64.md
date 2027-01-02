# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-bbb32616-c5f6-4cd8-8f37-f213359bd391` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-8b2b7679-1c63-427f-aab7-a0940ada6ba4` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-32bcd732-b106-4e0e-aaec-474c12ad25fc` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-cb46186c-771c-4c25-8e5e-05d6dd90c724` |
| 5 | `GET /v1/credits/ledger` | 503 | 8 | `qa-d45fd341-1dcd-4e87-aa7a-7a05b27f29a8` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-8f435537-193a-47bb-88a7-50560687a663` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-e9729727-c12a-4621-9eae-69609d0362c4` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-4f96a1a7-7bf0-4ed8-a8f0-5228e85cd351` |
| 9 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-0d01d326-7374-421d-bcf8-3bf0320f77b6` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-635b28a4-7f5a-4679-8480-fa0c3a367997` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bbb32616-c5f6-4cd8-8f37-f213359bd391

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbb32616-c5f6-4cd8-8f37-f213359bd391
Content-Type: application/json

--- request body ---
{"handle":"qa-763a93552ca3","displayName":"QA 763a93552ca3","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbb32616-c5f6-4cd8-8f37-f213359bd391
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Location: /v1/accounts/qa-763a93552ca3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e83f4cb-83c9-4762-b353-8684f104ade9","handle":"qa-763a93552ca3","displayName":"QA 763a93552ca3","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.401690288Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8b2b7679-1c63-427f-aab7-a0940ada6ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b2b7679-1c63-427f-aab7-a0940ada6ba4
Content-Type: application/json

--- request body ---
{"handle":"qa-bf9611d5b984","displayName":"QA bf9611d5b984","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b2b7679-1c63-427f-aab7-a0940ada6ba4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Location: /v1/accounts/qa-bf9611d5b984
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b9c3fd4-e241-472a-a87a-5502fdf5e0bf","handle":"qa-bf9611d5b984","displayName":"QA bf9611d5b984","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.444565469Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-32bcd732-b106-4e0e-aaec-474c12ad25fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32bcd732-b106-4e0e-aaec-474c12ad25fc
Content-Type: application/json

--- request body ---
{"handle":"qa-763a93552ca3","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-32bcd732-b106-4e0e-aaec-474c12ad25fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e83f4cb-83c9-4762-b353-8684f104ade9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cb46186c-771c-4c25-8e5e-05d6dd90c724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb46186c-771c-4c25-8e5e-05d6dd90c724
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf9611d5b984","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb46186c-771c-4c25-8e5e-05d6dd90c724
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
Location: /v1/conversations/cnv_72218882-0f10-4341-a6aa-dd0f43bcf323
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_72218882-0f10-4341-a6aa-dd0f43bcf323","subject":"Error contract","status":"open","region":"eu","participants":["qa-763a93552ca3","qa-bf9611d5b984"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.477098298Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d45fd341-1dcd-4e87-aa7a-7a05b27f29a8

--- request headers ---
Accept: application/json
X-Fault-Key: a5265cb7-2378-4da1-b4ee-47a6200554ef
X-Fault: unavailable-once
X-Correlation-Id: qa-d45fd341-1dcd-4e87-aa7a-7a05b27f29a8
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d45fd341-1dcd-4e87-aa7a-7a05b27f29a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-d45fd341-1dcd-4e87-aa7a-7a05b27f29a8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8f435537-193a-47bb-88a7-50560687a663

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f435537-193a-47bb-88a7-50560687a663
Content-Type: application/json

--- request body ---
{"handle":"qa-bf9611d5b984","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f435537-193a-47bb-88a7-50560687a663
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b9c3fd4-e241-472a-a87a-5502fdf5e0bf"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e9729727-c12a-4621-9eae-69609d0362c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9729727-c12a-4621-9eae-69609d0362c4
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e9729727-c12a-4621-9eae-69609d0362c4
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
correlation: qa-4f96a1a7-7bf0-4ed8-a8f0-5228e85cd351

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f96a1a7-7bf0-4ed8-a8f0-5228e85cd351
Content-Type: application/json

--- request body ---
{"handle":"qa-bf9611d5b984","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f96a1a7-7bf0-4ed8-a8f0-5228e85cd351
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f96a1a7-7bf0-4ed8-a8f0-5228e85cd351"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d01d326-7374-421d-bcf8-3bf0320f77b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d01d326-7374-421d-bcf8-3bf0320f77b6
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d01d326-7374-421d-bcf8-3bf0320f77b6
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
correlation: qa-635b28a4-7f5a-4679-8480-fa0c3a367997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-635b28a4-7f5a-4679-8480-fa0c3a367997
Content-Type: application/json

--- request body ---
{"handle":"qa-763a93552ca3","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-635b28a4-7f5a-4679-8480-fa0c3a367997
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-635b28a4-7f5a-4679-8480-fa0c3a367997"}
```
