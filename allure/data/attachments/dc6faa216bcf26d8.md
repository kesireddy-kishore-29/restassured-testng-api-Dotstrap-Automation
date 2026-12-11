# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 63 | `qa-923efa29-5086-40ec-a743-00ff4b78ea68` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-a8c2fc12-5dd0-4073-8103-ecfb8f4ebd0b` |
| 3 | `POST /v1/auth/token` | 200 | 62 | `qa-21bd898d-8e47-4107-b1a1-2bc06a904b39` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-e85eeb2b-7c1a-4b40-b5fe-3c4600eade7f` |
| 5 | `POST /v1/accounts` | 400 | 21 | `qa-f2f5c597-9fe1-48f2-a252-efba180de348` |
| 6 | `POST /v1/auth/token` | 200 | 59 | `qa-eda4fc89-758b-497b-9892-0ae76ca83395` |
| 7 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-0c71a4d9-293d-4d98-b630-0a32848052cd` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-be3b6e54-2fac-4fff-847a-04c3e2a336d4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-5524b983-72f2-463a-96d2-a5887c97def6` |
| 10 | `POST /v1/auth/token` | 401 | 69 | `qa-eb101b11-d580-4888-a066-f89634aa1825` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-923efa29-5086-40ec-a743-00ff4b78ea68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-923efa29-5086-40ec-a743-00ff4b78ea68
Content-Type: application/json

--- request body ---
{"handle":"qa-da0316415f85","displayName":"QA da0316415f85","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-923efa29-5086-40ec-a743-00ff4b78ea68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-da0316415f85
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e24eaa6-703e-4f71-b4e2-937cf70517eb","handle":"qa-da0316415f85","displayName":"QA da0316415f85","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.747261855Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a8c2fc12-5dd0-4073-8103-ecfb8f4ebd0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8c2fc12-5dd0-4073-8103-ecfb8f4ebd0b
Content-Type: application/json

--- request body ---
{"handle":"qa-90c4bb8a5203","displayName":"QA 90c4bb8a5203","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8c2fc12-5dd0-4073-8103-ecfb8f4ebd0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-90c4bb8a5203
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2c163779-6c0b-40a3-bfd5-70d64d0c0afd","handle":"qa-90c4bb8a5203","displayName":"QA 90c4bb8a5203","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.797838421Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-21bd898d-8e47-4107-b1a1-2bc06a904b39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21bd898d-8e47-4107-b1a1-2bc06a904b39
Content-Type: application/json

--- request body ---
{"handle":"qa-da0316415f85","password":"****"}

--- response: 200 in 62 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-21bd898d-8e47-4107-b1a1-2bc06a904b39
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e24eaa6-703e-4f71-b4e2-937cf70517eb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e85eeb2b-7c1a-4b40-b5fe-3c4600eade7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e85eeb2b-7c1a-4b40-b5fe-3c4600eade7f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-90c4bb8a5203","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e85eeb2b-7c1a-4b40-b5fe-3c4600eade7f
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
Location: /v1/conversations/cnv_9f64fa13-b29c-4268-8960-b3cf8bb7556b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9f64fa13-b29c-4268-8960-b3cf8bb7556b","subject":"Error contract","status":"open","region":"eu","participants":["qa-da0316415f85","qa-90c4bb8a5203"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.935542680Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-f2f5c597-9fe1-48f2-a252-efba180de348

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2f5c597-9fe1-48f2-a252-efba180de348
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2f5c597-9fe1-48f2-a252-efba180de348
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-f2f5c597-9fe1-48f2-a252-efba180de348"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eda4fc89-758b-497b-9892-0ae76ca83395

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda4fc89-758b-497b-9892-0ae76ca83395
Content-Type: application/json

--- request body ---
{"handle":"qa-90c4bb8a5203","password":"****"}

--- response: 200 in 59 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-eda4fc89-758b-497b-9892-0ae76ca83395
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2c163779-6c0b-40a3-bfd5-70d64d0c0afd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c71a4d9-293d-4d98-b630-0a32848052cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c71a4d9-293d-4d98-b630-0a32848052cd
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c71a4d9-293d-4d98-b630-0a32848052cd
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
correlation: qa-be3b6e54-2fac-4fff-847a-04c3e2a336d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be3b6e54-2fac-4fff-847a-04c3e2a336d4
Content-Type: application/json

--- request body ---
{"handle":"qa-90c4bb8a5203","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be3b6e54-2fac-4fff-847a-04c3e2a336d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be3b6e54-2fac-4fff-847a-04c3e2a336d4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5524b983-72f2-463a-96d2-a5887c97def6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5524b983-72f2-463a-96d2-a5887c97def6
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5524b983-72f2-463a-96d2-a5887c97def6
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
correlation: qa-eb101b11-d580-4888-a066-f89634aa1825

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb101b11-d580-4888-a066-f89634aa1825
Content-Type: application/json

--- request body ---
{"handle":"qa-da0316415f85","password":"****"}

--- response: 401 in 69 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb101b11-d580-4888-a066-f89634aa1825
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb101b11-d580-4888-a066-f89634aa1825"}
```
