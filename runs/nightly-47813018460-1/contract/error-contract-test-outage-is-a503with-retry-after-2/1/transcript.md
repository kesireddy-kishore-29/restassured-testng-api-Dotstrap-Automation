# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-282093a8-f25e-4881-9ec5-e2871f292569` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-9b9f11d4-c844-4396-8c10-6889b543b372` |
| 3 | `POST /v1/auth/token` | 200 | 57 | `qa-e1bb36c7-8716-435f-a212-93ba510120e3` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-497804b5-0ca0-4f31-97f1-5aa67e05a6b7` |
| 5 | `GET /v1/accounts/me` | 503 | 48 | `qa-dc94b4a4-3cf0-44ec-b446-6887b3ebd2ba` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-3a4aa886-21c5-45ce-b82a-22e1aad9635f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-52eecb14-4ecb-42ec-98b3-990ddf08c819` |
| 8 | `POST /v1/auth/token` | 401 | 45 | `qa-bc9a2da4-9e9e-4450-8432-ee82575cb966` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-d9ad8622-350b-45d0-b4c8-979e6020647d` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-0dbb2c82-1121-4608-bf2a-430048bf3a18` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-282093a8-f25e-4881-9ec5-e2871f292569

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-282093a8-f25e-4881-9ec5-e2871f292569
Content-Type: application/json

--- request body ---
{"handle":"qa-04757b25123a","displayName":"QA 04757b25123a","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-282093a8-f25e-4881-9ec5-e2871f292569
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-04757b25123a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d879dfc-df48-43a8-b5df-55742c89f3f3","handle":"qa-04757b25123a","displayName":"QA 04757b25123a","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.347128040Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9b9f11d4-c844-4396-8c10-6889b543b372

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b9f11d4-c844-4396-8c10-6889b543b372
Content-Type: application/json

--- request body ---
{"handle":"qa-3d666cecfbe5","displayName":"QA 3d666cecfbe5","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b9f11d4-c844-4396-8c10-6889b543b372
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-3d666cecfbe5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ae34cc2-7547-4be2-a862-5b14695923ab","handle":"qa-3d666cecfbe5","displayName":"QA 3d666cecfbe5","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.395928631Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1bb36c7-8716-435f-a212-93ba510120e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1bb36c7-8716-435f-a212-93ba510120e3
Content-Type: application/json

--- request body ---
{"handle":"qa-04757b25123a","password":"****"}

--- response: 200 in 57 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1bb36c7-8716-435f-a212-93ba510120e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d879dfc-df48-43a8-b5df-55742c89f3f3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-497804b5-0ca0-4f31-97f1-5aa67e05a6b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-497804b5-0ca0-4f31-97f1-5aa67e05a6b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3d666cecfbe5","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-497804b5-0ca0-4f31-97f1-5aa67e05a6b7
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
Location: /v1/conversations/cnv_37588ca8-7bc2-48c1-b876-81f2393b90d4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_37588ca8-7bc2-48c1-b876-81f2393b90d4","subject":"Error contract","status":"open","region":"eu","participants":["qa-04757b25123a","qa-3d666cecfbe5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.560884080Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc94b4a4-3cf0-44ec-b446-6887b3ebd2ba

--- request headers ---
Accept: application/json
X-Fault-Key: 2dbfaccf-ceff-4fb8-8bf4-6d1e96b4737a
X-Fault: unavailable-once
X-Correlation-Id: qa-dc94b4a4-3cf0-44ec-b446-6887b3ebd2ba
Content-Type: application/json

--- response: 503 in 48 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc94b4a4-3cf0-44ec-b446-6887b3ebd2ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-dc94b4a4-3cf0-44ec-b446-6887b3ebd2ba"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3a4aa886-21c5-45ce-b82a-22e1aad9635f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a4aa886-21c5-45ce-b82a-22e1aad9635f
Content-Type: application/json

--- request body ---
{"handle":"qa-3d666cecfbe5","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a4aa886-21c5-45ce-b82a-22e1aad9635f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ae34cc2-7547-4be2-a862-5b14695923ab"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52eecb14-4ecb-42ec-98b3-990ddf08c819

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52eecb14-4ecb-42ec-98b3-990ddf08c819
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52eecb14-4ecb-42ec-98b3-990ddf08c819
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
correlation: qa-bc9a2da4-9e9e-4450-8432-ee82575cb966

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc9a2da4-9e9e-4450-8432-ee82575cb966
Content-Type: application/json

--- request body ---
{"handle":"qa-3d666cecfbe5","password":"****"}

--- response: 401 in 45 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc9a2da4-9e9e-4450-8432-ee82575cb966
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc9a2da4-9e9e-4450-8432-ee82575cb966"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d9ad8622-350b-45d0-b4c8-979e6020647d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9ad8622-350b-45d0-b4c8-979e6020647d
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d9ad8622-350b-45d0-b4c8-979e6020647d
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
correlation: qa-0dbb2c82-1121-4608-bf2a-430048bf3a18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dbb2c82-1121-4608-bf2a-430048bf3a18
Content-Type: application/json

--- request body ---
{"handle":"qa-04757b25123a","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0dbb2c82-1121-4608-bf2a-430048bf3a18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0dbb2c82-1121-4608-bf2a-430048bf3a18"}
```
