# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-f6b42a37-ba93-4f6f-a023-f047948a38f2` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-2264878e-aadc-445a-a445-ad34f1ae821d` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-4d1a5207-bd88-43e6-b52c-0c4a97537487` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-090a9784-dd15-4091-8137-b68973a851a3` |
| 5 | `PATCH /v1/accounts/me` | 415 | 8 | `qa-2462b458-038f-4cb8-bda4-42671d3bbb19` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-cb20c933-fdaf-4e05-a8b0-ff2006255e30` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-2959f1a6-1071-41d4-a7e1-87d4a06558a7` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-09cfb053-06c0-47b6-8a20-8a9f1eafd63c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-d9e88246-0aa5-4e75-99fb-fe7e3f38f22c` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-b48a0766-25e0-41cf-ad8c-fb2a73d387ff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f6b42a37-ba93-4f6f-a023-f047948a38f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6b42a37-ba93-4f6f-a023-f047948a38f2
Content-Type: application/json

--- request body ---
{"handle":"qa-f5f47fb318e2","displayName":"QA f5f47fb318e2","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6b42a37-ba93-4f6f-a023-f047948a38f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Location: /v1/accounts/qa-f5f47fb318e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8941ef1d-891f-4270-9b85-1e897d6732ef","handle":"qa-f5f47fb318e2","displayName":"QA f5f47fb318e2","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.117922433Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2264878e-aadc-445a-a445-ad34f1ae821d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2264878e-aadc-445a-a445-ad34f1ae821d
Content-Type: application/json

--- request body ---
{"handle":"qa-e30e746dc415","displayName":"QA e30e746dc415","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2264878e-aadc-445a-a445-ad34f1ae821d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Location: /v1/accounts/qa-e30e746dc415
X-Served-Region: eu
Content-Length: 181

{"id":"acc_61cea416-b892-44ab-9e5d-eb0ba461450f","handle":"qa-e30e746dc415","displayName":"QA e30e746dc415","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.134635198Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4d1a5207-bd88-43e6-b52c-0c4a97537487

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d1a5207-bd88-43e6-b52c-0c4a97537487
Content-Type: application/json

--- request body ---
{"handle":"qa-f5f47fb318e2","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d1a5207-bd88-43e6-b52c-0c4a97537487
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8941ef1d-891f-4270-9b85-1e897d6732ef"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-090a9784-dd15-4091-8137-b68973a851a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-090a9784-dd15-4091-8137-b68973a851a3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e30e746dc415","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-090a9784-dd15-4091-8137-b68973a851a3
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
Location: /v1/conversations/cnv_e2cda074-d18a-4f95-be2d-b6151d17873f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e2cda074-d18a-4f95-be2d-b6151d17873f","subject":"Error contract","status":"open","region":"eu","participants":["qa-f5f47fb318e2","qa-e30e746dc415"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.209127703Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2462b458-038f-4cb8-bda4-42671d3bbb19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2462b458-038f-4cb8-bda4-42671d3bbb19
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2462b458-038f-4cb8-bda4-42671d3bbb19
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-2462b458-038f-4cb8-bda4-42671d3bbb19"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cb20c933-fdaf-4e05-a8b0-ff2006255e30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb20c933-fdaf-4e05-a8b0-ff2006255e30
Content-Type: application/json

--- request body ---
{"handle":"qa-e30e746dc415","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb20c933-fdaf-4e05-a8b0-ff2006255e30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_61cea416-b892-44ab-9e5d-eb0ba461450f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2959f1a6-1071-41d4-a7e1-87d4a06558a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2959f1a6-1071-41d4-a7e1-87d4a06558a7
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2959f1a6-1071-41d4-a7e1-87d4a06558a7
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
correlation: qa-09cfb053-06c0-47b6-8a20-8a9f1eafd63c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09cfb053-06c0-47b6-8a20-8a9f1eafd63c
Content-Type: application/json

--- request body ---
{"handle":"qa-e30e746dc415","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09cfb053-06c0-47b6-8a20-8a9f1eafd63c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-09cfb053-06c0-47b6-8a20-8a9f1eafd63c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d9e88246-0aa5-4e75-99fb-fe7e3f38f22c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9e88246-0aa5-4e75-99fb-fe7e3f38f22c
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d9e88246-0aa5-4e75-99fb-fe7e3f38f22c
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
correlation: qa-b48a0766-25e0-41cf-ad8c-fb2a73d387ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b48a0766-25e0-41cf-ad8c-fb2a73d387ff
Content-Type: application/json

--- request body ---
{"handle":"qa-f5f47fb318e2","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b48a0766-25e0-41cf-ad8c-fb2a73d387ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b48a0766-25e0-41cf-ad8c-fb2a73d387ff"}
```
