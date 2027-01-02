# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-77a543bc-a30c-4418-b90e-1c34c9654c8d` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-e1fc3681-def7-49c7-b808-a51b08af648a` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-4b2a20df-27d5-40d2-bb2e-db78b991025f` |
| 4 | `POST /v1/conversations` | 201 | 43 | `qa-00c0b78b-6b3d-403c-b140-59cc441d60dd` |
| 5 | `GET /v1/admin/stats` | 503 | 24 | `qa-5aa2953a-7613-4a91-b95f-91c118157fef` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-e5160029-b325-4d4d-81f1-c3ab9d8ed4c6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-73ae74e1-09a8-4031-968c-171f2bac0bdf` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-1b425600-0a49-473d-a59c-9ec7f0a87496` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-6da8d32f-11f6-4b18-8740-611a3fc615d7` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-f464119a-1b98-474f-be4a-af5c49ac8232` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-77a543bc-a30c-4418-b90e-1c34c9654c8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77a543bc-a30c-4418-b90e-1c34c9654c8d
Content-Type: application/json

--- request body ---
{"handle":"qa-c538db1f8383","displayName":"QA c538db1f8383","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-77a543bc-a30c-4418-b90e-1c34c9654c8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Location: /v1/accounts/qa-c538db1f8383
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48c06f50-f307-46f9-8e72-3e98068ac0d5","handle":"qa-c538db1f8383","displayName":"QA c538db1f8383","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.245159590Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e1fc3681-def7-49c7-b808-a51b08af648a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1fc3681-def7-49c7-b808-a51b08af648a
Content-Type: application/json

--- request body ---
{"handle":"qa-b52add55814e","displayName":"QA b52add55814e","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1fc3681-def7-49c7-b808-a51b08af648a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Location: /v1/accounts/qa-b52add55814e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ed262006-7620-480a-8dca-e6348bd205d8","handle":"qa-b52add55814e","displayName":"QA b52add55814e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.267630755Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4b2a20df-27d5-40d2-bb2e-db78b991025f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b2a20df-27d5-40d2-bb2e-db78b991025f
Content-Type: application/json

--- request body ---
{"handle":"qa-c538db1f8383","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b2a20df-27d5-40d2-bb2e-db78b991025f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48c06f50-f307-46f9-8e72-3e98068ac0d5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-00c0b78b-6b3d-403c-b140-59cc441d60dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00c0b78b-6b3d-403c-b140-59cc441d60dd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b52add55814e","subject":"Error contract","message":"Hi"}

--- response: 201 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-00c0b78b-6b3d-403c-b140-59cc441d60dd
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
Location: /v1/conversations/cnv_9795d074-cd7a-4a8e-ba69-0497d21f717c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9795d074-cd7a-4a8e-ba69-0497d21f717c","subject":"Error contract","status":"open","region":"eu","participants":["qa-c538db1f8383","qa-b52add55814e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.372715109Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-5aa2953a-7613-4a91-b95f-91c118157fef

--- request headers ---
Accept: application/json
X-Fault-Key: 8924a2ab-5084-462f-9712-f40cddec3dfe
X-Fault: unavailable-once
X-Correlation-Id: qa-5aa2953a-7613-4a91-b95f-91c118157fef
Content-Type: application/json

--- response: 503 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5aa2953a-7613-4a91-b95f-91c118157fef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-5aa2953a-7613-4a91-b95f-91c118157fef"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e5160029-b325-4d4d-81f1-c3ab9d8ed4c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5160029-b325-4d4d-81f1-c3ab9d8ed4c6
Content-Type: application/json

--- request body ---
{"handle":"qa-b52add55814e","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5160029-b325-4d4d-81f1-c3ab9d8ed4c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed262006-7620-480a-8dca-e6348bd205d8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-73ae74e1-09a8-4031-968c-171f2bac0bdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73ae74e1-09a8-4031-968c-171f2bac0bdf
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-73ae74e1-09a8-4031-968c-171f2bac0bdf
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
correlation: qa-1b425600-0a49-473d-a59c-9ec7f0a87496

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b425600-0a49-473d-a59c-9ec7f0a87496
Content-Type: application/json

--- request body ---
{"handle":"qa-b52add55814e","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b425600-0a49-473d-a59c-9ec7f0a87496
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1b425600-0a49-473d-a59c-9ec7f0a87496"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6da8d32f-11f6-4b18-8740-611a3fc615d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6da8d32f-11f6-4b18-8740-611a3fc615d7
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6da8d32f-11f6-4b18-8740-611a3fc615d7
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
correlation: qa-f464119a-1b98-474f-be4a-af5c49ac8232

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f464119a-1b98-474f-be4a-af5c49ac8232
Content-Type: application/json

--- request body ---
{"handle":"qa-c538db1f8383","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f464119a-1b98-474f-be4a-af5c49ac8232
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f464119a-1b98-474f-be4a-af5c49ac8232"}
```
