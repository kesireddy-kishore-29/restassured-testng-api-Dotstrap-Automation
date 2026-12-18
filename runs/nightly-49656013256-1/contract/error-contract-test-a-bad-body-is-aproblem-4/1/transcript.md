# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 56 | `qa-1caaee6c-0a38-4c37-ba6c-4c4215339057` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-9c2a634d-0296-468b-a88a-aeed2f270d24` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-30684652-58d6-46c8-950a-0f17fe53b748` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-baa34487-0048-4440-8c9a-272cd7e2e7ed` |
| 5 | `POST /v1/accounts` | 415 | 23 | `qa-b85420fb-feff-4db3-bd3b-a8eb711ac21b` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-5e6d7fae-facd-4d03-bf87-29e6da0a74b6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-a04af710-f425-450e-afe3-608157f16a33` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-da988577-58d7-4a44-9cf4-d858b3f881a0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-8209c882-4812-4fcd-a08e-bf35f2549d8d` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-e4cfa58b-952b-459d-adb0-fdad9017e258` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1caaee6c-0a38-4c37-ba6c-4c4215339057

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1caaee6c-0a38-4c37-ba6c-4c4215339057
Content-Type: application/json

--- request body ---
{"handle":"qa-a98d8c679618","displayName":"QA a98d8c679618","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1caaee6c-0a38-4c37-ba6c-4c4215339057
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Location: /v1/accounts/qa-a98d8c679618
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ec94d7dc-a765-42a9-89e9-66f10311121a","handle":"qa-a98d8c679618","displayName":"QA a98d8c679618","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.403921260Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9c2a634d-0296-468b-a88a-aeed2f270d24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c2a634d-0296-468b-a88a-aeed2f270d24
Content-Type: application/json

--- request body ---
{"handle":"qa-b65eb5c2dddb","displayName":"QA b65eb5c2dddb","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c2a634d-0296-468b-a88a-aeed2f270d24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Location: /v1/accounts/qa-b65eb5c2dddb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f221e35-2f73-4324-b3d7-5d35769c1c53","handle":"qa-b65eb5c2dddb","displayName":"QA b65eb5c2dddb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.476100974Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-30684652-58d6-46c8-950a-0f17fe53b748

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30684652-58d6-46c8-950a-0f17fe53b748
Content-Type: application/json

--- request body ---
{"handle":"qa-a98d8c679618","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-30684652-58d6-46c8-950a-0f17fe53b748
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ec94d7dc-a765-42a9-89e9-66f10311121a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-baa34487-0048-4440-8c9a-272cd7e2e7ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baa34487-0048-4440-8c9a-272cd7e2e7ed
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b65eb5c2dddb","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-baa34487-0048-4440-8c9a-272cd7e2e7ed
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
Location: /v1/conversations/cnv_47c7c9d6-0b94-412d-bf61-22a9ad1e9a73
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_47c7c9d6-0b94-412d-bf61-22a9ad1e9a73","subject":"Error contract","status":"open","region":"eu","participants":["qa-a98d8c679618","qa-b65eb5c2dddb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.572519628Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-b85420fb-feff-4db3-bd3b-a8eb711ac21b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b85420fb-feff-4db3-bd3b-a8eb711ac21b
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b85420fb-feff-4db3-bd3b-a8eb711ac21b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-b85420fb-feff-4db3-bd3b-a8eb711ac21b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5e6d7fae-facd-4d03-bf87-29e6da0a74b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e6d7fae-facd-4d03-bf87-29e6da0a74b6
Content-Type: application/json

--- request body ---
{"handle":"qa-b65eb5c2dddb","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e6d7fae-facd-4d03-bf87-29e6da0a74b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f221e35-2f73-4324-b3d7-5d35769c1c53"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a04af710-f425-450e-afe3-608157f16a33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a04af710-f425-450e-afe3-608157f16a33
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a04af710-f425-450e-afe3-608157f16a33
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
correlation: qa-da988577-58d7-4a44-9cf4-d858b3f881a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da988577-58d7-4a44-9cf4-d858b3f881a0
Content-Type: application/json

--- request body ---
{"handle":"qa-b65eb5c2dddb","password":"****"}

--- response: 401 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da988577-58d7-4a44-9cf4-d858b3f881a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-da988577-58d7-4a44-9cf4-d858b3f881a0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8209c882-4812-4fcd-a08e-bf35f2549d8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8209c882-4812-4fcd-a08e-bf35f2549d8d
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8209c882-4812-4fcd-a08e-bf35f2549d8d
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
correlation: qa-e4cfa58b-952b-459d-adb0-fdad9017e258

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4cfa58b-952b-459d-adb0-fdad9017e258
Content-Type: application/json

--- request body ---
{"handle":"qa-a98d8c679618","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4cfa58b-952b-459d-adb0-fdad9017e258
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4cfa58b-952b-459d-adb0-fdad9017e258"}
```
