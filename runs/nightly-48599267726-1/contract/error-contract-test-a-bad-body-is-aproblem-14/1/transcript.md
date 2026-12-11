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
| 1 | `POST /v1/accounts` | 201 | 69 | `qa-f7d8cff5-94c5-45c0-a168-9bb0f900fba6` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-cf4ce793-49bf-4944-bab2-635b6ef97503` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-6f148c6d-99d7-41e4-bf0e-515af7f17813` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-ca7bfcc7-2f5c-4a97-8544-2d8c5b517f50` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 25 | `qa-2e940f2b-c79e-4e93-8939-aec8f9218ad2` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-81b6d878-44e9-45a5-9d5d-185882489488` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-cf0a1fb3-1c42-4d7e-a4a9-cf019cadd41d` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-3791134d-02c3-4559-9dcb-b178e83fbdd9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-9b3a4f0e-4f1b-4c5c-96ac-99d28691f4a6` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-e36f1d4c-6cdf-440c-82a3-b881705484b9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f7d8cff5-94c5-45c0-a168-9bb0f900fba6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7d8cff5-94c5-45c0-a168-9bb0f900fba6
Content-Type: application/json

--- request body ---
{"handle":"qa-827173130427","displayName":"QA 827173130427","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7d8cff5-94c5-45c0-a168-9bb0f900fba6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Location: /v1/accounts/qa-827173130427
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bc4f6381-0503-4b95-9a20-bb324f663957","handle":"qa-827173130427","displayName":"QA 827173130427","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.745624158Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cf4ce793-49bf-4944-bab2-635b6ef97503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf4ce793-49bf-4944-bab2-635b6ef97503
Content-Type: application/json

--- request body ---
{"handle":"qa-3f4c53c45b75","displayName":"QA 3f4c53c45b75","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf4ce793-49bf-4944-bab2-635b6ef97503
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Location: /v1/accounts/qa-3f4c53c45b75
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d4bb565b-093f-4d79-bc42-ea52a1ca2c23","handle":"qa-3f4c53c45b75","displayName":"QA 3f4c53c45b75","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.786307723Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6f148c6d-99d7-41e4-bf0e-515af7f17813

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f148c6d-99d7-41e4-bf0e-515af7f17813
Content-Type: application/json

--- request body ---
{"handle":"qa-827173130427","password":"****"}

--- response: 200 in 50 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f148c6d-99d7-41e4-bf0e-515af7f17813
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bc4f6381-0503-4b95-9a20-bb324f663957"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ca7bfcc7-2f5c-4a97-8544-2d8c5b517f50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca7bfcc7-2f5c-4a97-8544-2d8c5b517f50
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3f4c53c45b75","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca7bfcc7-2f5c-4a97-8544-2d8c5b517f50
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
Location: /v1/conversations/cnv_b53802ed-be5b-4e65-b361-12fbafb09afe
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b53802ed-be5b-4e65-b361-12fbafb09afe","subject":"Error contract","status":"open","region":"eu","participants":["qa-827173130427","qa-3f4c53c45b75"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.888572153Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b53802ed-be5b-4e65-b361-12fbafb09afe/messages
correlation: qa-2e940f2b-c79e-4e93-8939-aec8f9218ad2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e940f2b-c79e-4e93-8939-aec8f9218ad2
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e940f2b-c79e-4e93-8939-aec8f9218ad2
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_b53802ed-be5b-4e65-b361-12fbafb09afe/messages","correlationId":"qa-2e940f2b-c79e-4e93-8939-aec8f9218ad2","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-81b6d878-44e9-45a5-9d5d-185882489488

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b6d878-44e9-45a5-9d5d-185882489488
Content-Type: application/json

--- request body ---
{"handle":"qa-3f4c53c45b75","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-81b6d878-44e9-45a5-9d5d-185882489488
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d4bb565b-093f-4d79-bc42-ea52a1ca2c23"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf0a1fb3-1c42-4d7e-a4a9-cf019cadd41d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf0a1fb3-1c42-4d7e-a4a9-cf019cadd41d
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf0a1fb3-1c42-4d7e-a4a9-cf019cadd41d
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
correlation: qa-3791134d-02c3-4559-9dcb-b178e83fbdd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3791134d-02c3-4559-9dcb-b178e83fbdd9
Content-Type: application/json

--- request body ---
{"handle":"qa-3f4c53c45b75","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3791134d-02c3-4559-9dcb-b178e83fbdd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3791134d-02c3-4559-9dcb-b178e83fbdd9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b3a4f0e-4f1b-4c5c-96ac-99d28691f4a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b3a4f0e-4f1b-4c5c-96ac-99d28691f4a6
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b3a4f0e-4f1b-4c5c-96ac-99d28691f4a6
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
correlation: qa-e36f1d4c-6cdf-440c-82a3-b881705484b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e36f1d4c-6cdf-440c-82a3-b881705484b9
Content-Type: application/json

--- request body ---
{"handle":"qa-827173130427","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e36f1d4c-6cdf-440c-82a3-b881705484b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e36f1d4c-6cdf-440c-82a3-b881705484b9"}
```
