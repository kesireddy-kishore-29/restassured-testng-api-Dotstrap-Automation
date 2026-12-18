# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-a9aa8e6f-fc69-4047-96cf-4c8485c8fd4e` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-20574300-81d6-4e25-a8ba-a6ce064e337d` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-c8291d45-6755-4189-b364-5c6bf673b571` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-1160f07c-8f63-4314-af03-1eedbcaa374f` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 16 | `qa-75520944-8a83-4c0a-b61e-36d41c926677` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-043d3519-ebea-4c3c-89ba-147c3ec0b229` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-40b7b686-7510-48bb-9583-926b9b537dc0` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-0b6a361a-bea1-465b-ae55-fff2dc62c852` |
| 9 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-a3af8c71-0dfe-4ad1-98a2-6948f10b394e` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-b15cce3b-7b24-4886-aa9f-a74cf5ea4360` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a9aa8e6f-fc69-4047-96cf-4c8485c8fd4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9aa8e6f-fc69-4047-96cf-4c8485c8fd4e
Content-Type: application/json

--- request body ---
{"handle":"qa-68bede86e61c","displayName":"QA 68bede86e61c","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9aa8e6f-fc69-4047-96cf-4c8485c8fd4e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Location: /v1/accounts/qa-68bede86e61c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb5dce9b-43d1-4b01-a6ae-b4dcf366e427","handle":"qa-68bede86e61c","displayName":"QA 68bede86e61c","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.595691499Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-20574300-81d6-4e25-a8ba-a6ce064e337d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20574300-81d6-4e25-a8ba-a6ce064e337d
Content-Type: application/json

--- request body ---
{"handle":"qa-70a75e76e88f","displayName":"QA 70a75e76e88f","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-20574300-81d6-4e25-a8ba-a6ce064e337d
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
Location: /v1/accounts/qa-70a75e76e88f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_05999bf3-5634-4c21-b6d1-cbbfcd9bb8b4","handle":"qa-70a75e76e88f","displayName":"QA 70a75e76e88f","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.652529298Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c8291d45-6755-4189-b364-5c6bf673b571

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8291d45-6755-4189-b364-5c6bf673b571
Content-Type: application/json

--- request body ---
{"handle":"qa-68bede86e61c","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8291d45-6755-4189-b364-5c6bf673b571
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb5dce9b-43d1-4b01-a6ae-b4dcf366e427"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1160f07c-8f63-4314-af03-1eedbcaa374f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1160f07c-8f63-4314-af03-1eedbcaa374f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-70a75e76e88f","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1160f07c-8f63-4314-af03-1eedbcaa374f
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
Location: /v1/conversations/cnv_3a7b6f1f-53cd-4a0c-97b8-e2740c6415fb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3a7b6f1f-53cd-4a0c-97b8-e2740c6415fb","subject":"Error contract","status":"open","region":"eu","participants":["qa-68bede86e61c","qa-70a75e76e88f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.739784107Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_3a7b6f1f-53cd-4a0c-97b8-e2740c6415fb/messages
correlation: qa-75520944-8a83-4c0a-b61e-36d41c926677

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75520944-8a83-4c0a-b61e-36d41c926677
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75520944-8a83-4c0a-b61e-36d41c926677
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_3a7b6f1f-53cd-4a0c-97b8-e2740c6415fb/messages","correlationId":"qa-75520944-8a83-4c0a-b61e-36d41c926677","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-043d3519-ebea-4c3c-89ba-147c3ec0b229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-043d3519-ebea-4c3c-89ba-147c3ec0b229
Content-Type: application/json

--- request body ---
{"handle":"qa-70a75e76e88f","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-043d3519-ebea-4c3c-89ba-147c3ec0b229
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_05999bf3-5634-4c21-b6d1-cbbfcd9bb8b4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-40b7b686-7510-48bb-9583-926b9b537dc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40b7b686-7510-48bb-9583-926b9b537dc0
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-40b7b686-7510-48bb-9583-926b9b537dc0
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
correlation: qa-0b6a361a-bea1-465b-ae55-fff2dc62c852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b6a361a-bea1-465b-ae55-fff2dc62c852
Content-Type: application/json

--- request body ---
{"handle":"qa-70a75e76e88f","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b6a361a-bea1-465b-ae55-fff2dc62c852
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b6a361a-bea1-465b-ae55-fff2dc62c852"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a3af8c71-0dfe-4ad1-98a2-6948f10b394e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3af8c71-0dfe-4ad1-98a2-6948f10b394e
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a3af8c71-0dfe-4ad1-98a2-6948f10b394e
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
correlation: qa-b15cce3b-7b24-4886-aa9f-a74cf5ea4360

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b15cce3b-7b24-4886-aa9f-a74cf5ea4360
Content-Type: application/json

--- request body ---
{"handle":"qa-68bede86e61c","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b15cce3b-7b24-4886-aa9f-a74cf5ea4360
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b15cce3b-7b24-4886-aa9f-a74cf5ea4360"}
```
