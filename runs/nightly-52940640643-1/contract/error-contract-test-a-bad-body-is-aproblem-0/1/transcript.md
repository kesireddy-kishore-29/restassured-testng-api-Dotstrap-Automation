# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 594 | `qa-39f17e47-c583-4ad2-9b98-a4566cc25823` |
| 2 | `POST /v1/accounts` | 201 | 84 | `qa-987df36b-60bb-4b28-a9f6-123eced23290` |
| 3 | `POST /v1/auth/token` | 200 | 89 | `qa-435f3aae-1077-4002-b8a9-ff65f9aa3950` |
| 4 | `POST /v1/conversations` | 201 | 91 | `qa-f401ca7f-7cec-482a-8639-63f0592bd16e` |
| 5 | `POST /v1/auth/token` | 400 | 75 | `qa-7942c3dd-bfb4-408b-ba50-c5b226f0ef26` |
| 6 | `POST /v1/auth/token` | 200 | 55 | `qa-175b44c9-e776-4c30-9907-997123c37e08` |
| 7 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-8e7faef5-d8c9-43d8-8e7f-eb37db07d2ab` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-ef776aea-4b57-4951-8176-77a1ee9af5cf` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-367f6dfe-0fdf-4a78-993f-38df6f0d9c7c` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-f8e1bdc4-ab6b-4401-9fef-03fdf2cf7f99` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-39f17e47-c583-4ad2-9b98-a4566cc25823

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39f17e47-c583-4ad2-9b98-a4566cc25823
Content-Type: application/json

--- request body ---
{"handle":"qa-715b252c004b","displayName":"QA 715b252c004b","password":"****","region":"eu"}

--- response: 201 in 594 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-39f17e47-c583-4ad2-9b98-a4566cc25823
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-715b252c004b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d55d9969-2d11-4124-8d93-5d01ef04f633","handle":"qa-715b252c004b","displayName":"QA 715b252c004b","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.581077373Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-987df36b-60bb-4b28-a9f6-123eced23290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-987df36b-60bb-4b28-a9f6-123eced23290
Content-Type: application/json

--- request body ---
{"handle":"qa-678088085844","displayName":"QA 678088085844","password":"****","region":"eu"}

--- response: 201 in 84 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-987df36b-60bb-4b28-a9f6-123eced23290
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-678088085844
X-Served-Region: eu
Content-Length: 181

{"id":"acc_53a6a4e6-4d8d-4839-978a-a57263f37644","handle":"qa-678088085844","displayName":"QA 678088085844","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.014604894Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-435f3aae-1077-4002-b8a9-ff65f9aa3950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-435f3aae-1077-4002-b8a9-ff65f9aa3950
Content-Type: application/json

--- request body ---
{"handle":"qa-715b252c004b","password":"****"}

--- response: 200 in 89 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-435f3aae-1077-4002-b8a9-ff65f9aa3950
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d55d9969-2d11-4124-8d93-5d01ef04f633"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f401ca7f-7cec-482a-8639-63f0592bd16e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f401ca7f-7cec-482a-8639-63f0592bd16e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-678088085844","subject":"Error contract","message":"Hi"}

--- response: 201 in 91 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f401ca7f-7cec-482a-8639-63f0592bd16e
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
Location: /v1/conversations/cnv_bd000df5-642d-4ee6-bb62-f365b0e6fe62
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd000df5-642d-4ee6-bb62-f365b0e6fe62","subject":"Error contract","status":"open","region":"eu","participants":["qa-715b252c004b","qa-678088085844"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.319409375Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-7942c3dd-bfb4-408b-ba50-c5b226f0ef26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7942c3dd-bfb4-408b-ba50-c5b226f0ef26
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 75 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7942c3dd-bfb4-408b-ba50-c5b226f0ef26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-7942c3dd-bfb4-408b-ba50-c5b226f0ef26"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-175b44c9-e776-4c30-9907-997123c37e08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-175b44c9-e776-4c30-9907-997123c37e08
Content-Type: application/json

--- request body ---
{"handle":"qa-678088085844","password":"****"}

--- response: 200 in 55 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-175b44c9-e776-4c30-9907-997123c37e08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_53a6a4e6-4d8d-4839-978a-a57263f37644"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e7faef5-d8c9-43d8-8e7f-eb37db07d2ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e7faef5-d8c9-43d8-8e7f-eb37db07d2ab
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e7faef5-d8c9-43d8-8e7f-eb37db07d2ab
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
correlation: qa-ef776aea-4b57-4951-8176-77a1ee9af5cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef776aea-4b57-4951-8176-77a1ee9af5cf
Content-Type: application/json

--- request body ---
{"handle":"qa-678088085844","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef776aea-4b57-4951-8176-77a1ee9af5cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef776aea-4b57-4951-8176-77a1ee9af5cf"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-367f6dfe-0fdf-4a78-993f-38df6f0d9c7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-367f6dfe-0fdf-4a78-993f-38df6f0d9c7c
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-367f6dfe-0fdf-4a78-993f-38df6f0d9c7c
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
correlation: qa-f8e1bdc4-ab6b-4401-9fef-03fdf2cf7f99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8e1bdc4-ab6b-4401-9fef-03fdf2cf7f99
Content-Type: application/json

--- request body ---
{"handle":"qa-715b252c004b","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8e1bdc4-ab6b-4401-9fef-03fdf2cf7f99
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8e1bdc4-ab6b-4401-9fef-03fdf2cf7f99"}
```
