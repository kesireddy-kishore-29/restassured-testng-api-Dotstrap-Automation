# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-053dec0a-978a-4cb1-ab88-7b2f1d900e37` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-3c6f96e8-734e-48b0-a077-237514abc859` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-f9912365-0e33-40eb-a1a6-1ce2538850f4` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-b5d5bbd7-88d3-4af8-be21-aea6c9107708` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 16 | `qa-cf8b605a-2058-407a-8f08-68ff6eb753b1` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-198bbd6f-1b0c-4456-a8b8-94452a03731b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 56 | `qa-db78cc88-c63f-4fd6-be09-71a4a8b6c1cc` |
| 8 | `POST /v1/auth/token` | 401 | 36 | `qa-ac9ddba8-c1d6-45d0-834e-24686e4cb9b2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-5a9b3ee3-76d0-4433-b3da-19d17b4694c9` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-80ebf140-9bc9-4a87-adcb-e2927f1f3703` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-053dec0a-978a-4cb1-ab88-7b2f1d900e37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-053dec0a-978a-4cb1-ab88-7b2f1d900e37
Content-Type: application/json

--- request body ---
{"handle":"qa-62bb5cacd470","displayName":"QA 62bb5cacd470","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-053dec0a-978a-4cb1-ab88-7b2f1d900e37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 6
Location: /v1/accounts/qa-62bb5cacd470
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48c08508-2b37-45b8-8a29-935b80462a97","handle":"qa-62bb5cacd470","displayName":"QA 62bb5cacd470","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.864425403Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c6f96e8-734e-48b0-a077-237514abc859

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c6f96e8-734e-48b0-a077-237514abc859
Content-Type: application/json

--- request body ---
{"handle":"qa-7e13ee18b3fa","displayName":"QA 7e13ee18b3fa","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c6f96e8-734e-48b0-a077-237514abc859
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Location: /v1/accounts/qa-7e13ee18b3fa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a07d524-5be9-44ec-a202-0b42a05be53c","handle":"qa-7e13ee18b3fa","displayName":"QA 7e13ee18b3fa","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.913758514Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f9912365-0e33-40eb-a1a6-1ce2538850f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9912365-0e33-40eb-a1a6-1ce2538850f4
Content-Type: application/json

--- request body ---
{"handle":"qa-62bb5cacd470","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9912365-0e33-40eb-a1a6-1ce2538850f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48c08508-2b37-45b8-8a29-935b80462a97"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b5d5bbd7-88d3-4af8-be21-aea6c9107708

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5d5bbd7-88d3-4af8-be21-aea6c9107708
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7e13ee18b3fa","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5d5bbd7-88d3-4af8-be21-aea6c9107708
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
Location: /v1/conversations/cnv_e3fec9b9-9efa-41f9-81bd-d1debc03f87b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e3fec9b9-9efa-41f9-81bd-d1debc03f87b","subject":"Error contract","status":"open","region":"eu","participants":["qa-62bb5cacd470","qa-7e13ee18b3fa"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.981866577Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_e3fec9b9-9efa-41f9-81bd-d1debc03f87b/messages
correlation: qa-cf8b605a-2058-407a-8f08-68ff6eb753b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf8b605a-2058-407a-8f08-68ff6eb753b1
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf8b605a-2058-407a-8f08-68ff6eb753b1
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_e3fec9b9-9efa-41f9-81bd-d1debc03f87b/messages","correlationId":"qa-cf8b605a-2058-407a-8f08-68ff6eb753b1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-198bbd6f-1b0c-4456-a8b8-94452a03731b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-198bbd6f-1b0c-4456-a8b8-94452a03731b
Content-Type: application/json

--- request body ---
{"handle":"qa-7e13ee18b3fa","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-198bbd6f-1b0c-4456-a8b8-94452a03731b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a07d524-5be9-44ec-a202-0b42a05be53c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db78cc88-c63f-4fd6-be09-71a4a8b6c1cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db78cc88-c63f-4fd6-be09-71a4a8b6c1cc
Content-Type: application/json

--- response: 204 in 56 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db78cc88-c63f-4fd6-be09-71a4a8b6c1cc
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
correlation: qa-ac9ddba8-c1d6-45d0-834e-24686e4cb9b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac9ddba8-c1d6-45d0-834e-24686e4cb9b2
Content-Type: application/json

--- request body ---
{"handle":"qa-7e13ee18b3fa","password":"****"}

--- response: 401 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac9ddba8-c1d6-45d0-834e-24686e4cb9b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ac9ddba8-c1d6-45d0-834e-24686e4cb9b2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a9b3ee3-76d0-4433-b3da-19d17b4694c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a9b3ee3-76d0-4433-b3da-19d17b4694c9
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a9b3ee3-76d0-4433-b3da-19d17b4694c9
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
correlation: qa-80ebf140-9bc9-4a87-adcb-e2927f1f3703

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80ebf140-9bc9-4a87-adcb-e2927f1f3703
Content-Type: application/json

--- request body ---
{"handle":"qa-62bb5cacd470","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80ebf140-9bc9-4a87-adcb-e2927f1f3703
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80ebf140-9bc9-4a87-adcb-e2927f1f3703"}
```
