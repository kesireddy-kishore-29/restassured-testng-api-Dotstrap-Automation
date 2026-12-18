# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-fcf5f96e-6a13-4875-983d-1d31f98ae671` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-2ee1e14a-b4e4-4b63-9415-4da1db9b5360` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-29b77651-fb12-49d9-b8e0-39b3a3a888e6` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-fdcf56dc-8387-4d19-9301-5b85eb40cd12` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 23 | `qa-9d483c96-98fd-4256-b07e-8b1662dec02d` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-42ff0d87-2b88-4beb-895e-4a2215f409e3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-bc88b058-4b0c-4f61-afdf-215f440b25d8` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-e1711def-8d67-404e-8250-91f2e479753f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e4b3023e-7c94-4a6e-b0b8-fcc7f785e975` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-96c3340f-1331-427e-982a-225713956e33` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fcf5f96e-6a13-4875-983d-1d31f98ae671

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcf5f96e-6a13-4875-983d-1d31f98ae671
Content-Type: application/json

--- request body ---
{"handle":"qa-a4c7415d682c","displayName":"QA a4c7415d682c","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcf5f96e-6a13-4875-983d-1d31f98ae671
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 6
Location: /v1/accounts/qa-a4c7415d682c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac8b0630-7c10-4531-bf28-b76de077eabf","handle":"qa-a4c7415d682c","displayName":"QA a4c7415d682c","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.598288138Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ee1e14a-b4e4-4b63-9415-4da1db9b5360

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ee1e14a-b4e4-4b63-9415-4da1db9b5360
Content-Type: application/json

--- request body ---
{"handle":"qa-38f81546c69d","displayName":"QA 38f81546c69d","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ee1e14a-b4e4-4b63-9415-4da1db9b5360
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Location: /v1/accounts/qa-38f81546c69d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e0c5977-92fa-4bf2-ac20-53349c693284","handle":"qa-38f81546c69d","displayName":"QA 38f81546c69d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.637157820Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-29b77651-fb12-49d9-b8e0-39b3a3a888e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29b77651-fb12-49d9-b8e0-39b3a3a888e6
Content-Type: application/json

--- request body ---
{"handle":"qa-a4c7415d682c","password":"****"}

--- response: 200 in 56 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-29b77651-fb12-49d9-b8e0-39b3a3a888e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac8b0630-7c10-4531-bf28-b76de077eabf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fdcf56dc-8387-4d19-9301-5b85eb40cd12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdcf56dc-8387-4d19-9301-5b85eb40cd12
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-38f81546c69d","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdcf56dc-8387-4d19-9301-5b85eb40cd12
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
Location: /v1/conversations/cnv_2cf46858-0e0d-4e2c-a293-e729857c010c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2cf46858-0e0d-4e2c-a293-e729857c010c","subject":"Error contract","status":"open","region":"eu","participants":["qa-a4c7415d682c","qa-38f81546c69d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.733716474Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_2cf46858-0e0d-4e2c-a293-e729857c010c/messages
correlation: qa-9d483c96-98fd-4256-b07e-8b1662dec02d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d483c96-98fd-4256-b07e-8b1662dec02d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d483c96-98fd-4256-b07e-8b1662dec02d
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_2cf46858-0e0d-4e2c-a293-e729857c010c/messages","correlationId":"qa-9d483c96-98fd-4256-b07e-8b1662dec02d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-42ff0d87-2b88-4beb-895e-4a2215f409e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42ff0d87-2b88-4beb-895e-4a2215f409e3
Content-Type: application/json

--- request body ---
{"handle":"qa-38f81546c69d","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-42ff0d87-2b88-4beb-895e-4a2215f409e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e0c5977-92fa-4bf2-ac20-53349c693284"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc88b058-4b0c-4f61-afdf-215f440b25d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc88b058-4b0c-4f61-afdf-215f440b25d8
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc88b058-4b0c-4f61-afdf-215f440b25d8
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
correlation: qa-e1711def-8d67-404e-8250-91f2e479753f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1711def-8d67-404e-8250-91f2e479753f
Content-Type: application/json

--- request body ---
{"handle":"qa-38f81546c69d","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1711def-8d67-404e-8250-91f2e479753f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1711def-8d67-404e-8250-91f2e479753f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4b3023e-7c94-4a6e-b0b8-fcc7f785e975

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4b3023e-7c94-4a6e-b0b8-fcc7f785e975
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4b3023e-7c94-4a6e-b0b8-fcc7f785e975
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
correlation: qa-96c3340f-1331-427e-982a-225713956e33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c3340f-1331-427e-982a-225713956e33
Content-Type: application/json

--- request body ---
{"handle":"qa-a4c7415d682c","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96c3340f-1331-427e-982a-225713956e33
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96c3340f-1331-427e-982a-225713956e33"}
```
