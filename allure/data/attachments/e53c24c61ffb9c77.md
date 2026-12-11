# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-14bf913b-6296-447a-a69e-bdc875a1c5b7` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-3f3a7a9f-9f0a-460f-b435-a6c643994bd0` |
| 3 | `POST /v1/accounts` | 201 | 23 | `qa-d0dc3b03-d27b-4449-9245-beba8e253adc` |
| 4 | `POST /v1/auth/token` | 200 | 24 | `qa-b7a4e96f-012d-44ae-a993-15188017ddec` |
| 5 | `POST /v1/conversations` | 201 | 22 | `qa-abf6db40-c238-449e-8c13-1648e6ed73a0` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-521db021-319f-4634-bb57-2428c176ff6b` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 11 | `qa-efe3b2e4-2ba0-4bda-b2e5-0f96586f2f8e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-f0285c89-9469-4785-ae9e-f21500596ec0` |
| 9 | `POST /v1/auth/token` | 401 | 20 | `qa-311c531f-8cde-4413-8b24-d16c2edc67ca` |
| 10 | `POST /v1/auth/token` | 200 | 46 | `qa-7cf5ba69-ca21-408d-83fa-05e3826c4a4a` |
| 11 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-dab00779-3cf3-4fcf-8c68-eae24b186095` |
| 12 | `POST /v1/auth/token` | 401 | 32 | `qa-d264b4a7-7a9f-4f36-b08f-8fe4e1958cac` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-6ee7a0e1-c37c-4f8d-87d8-4ad85c280d35` |
| 14 | `POST /v1/auth/token` | 401 | 30 | `qa-0f3040af-2dd8-45a4-ad79-137ef8eaa22c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-14bf913b-6296-447a-a69e-bdc875a1c5b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14bf913b-6296-447a-a69e-bdc875a1c5b7
Content-Type: application/json

--- request body ---
{"handle":"qa-0811a8bab074","displayName":"QA 0811a8bab074","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-14bf913b-6296-447a-a69e-bdc875a1c5b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-0811a8bab074
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a4f91881-9112-4ff3-a6ee-8e0dbf1c52d7","handle":"qa-0811a8bab074","displayName":"QA 0811a8bab074","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.040197242Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3f3a7a9f-9f0a-460f-b435-a6c643994bd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f3a7a9f-9f0a-460f-b435-a6c643994bd0
Content-Type: application/json

--- request body ---
{"handle":"qa-4f45d3fb819c","displayName":"QA 4f45d3fb819c","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f3a7a9f-9f0a-460f-b435-a6c643994bd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Location: /v1/accounts/qa-4f45d3fb819c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5c8e3613-f175-4259-b1c8-862ee7ef6039","handle":"qa-4f45d3fb819c","displayName":"QA 4f45d3fb819c","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.080459920Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-d0dc3b03-d27b-4449-9245-beba8e253adc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0dc3b03-d27b-4449-9245-beba8e253adc
Content-Type: application/json

--- request body ---
{"handle":"qa-3dff71850fa0","displayName":"QA 3dff71850fa0","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0dc3b03-d27b-4449-9245-beba8e253adc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-3dff71850fa0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ddc1e913-0239-4d16-b6ee-8776869eb994","handle":"qa-3dff71850fa0","displayName":"QA 3dff71850fa0","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.120853535Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b7a4e96f-012d-44ae-a993-15188017ddec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7a4e96f-012d-44ae-a993-15188017ddec
Content-Type: application/json

--- request body ---
{"handle":"qa-0811a8bab074","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7a4e96f-012d-44ae-a993-15188017ddec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a4f91881-9112-4ff3-a6ee-8e0dbf1c52d7"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-abf6db40-c238-449e-8c13-1648e6ed73a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abf6db40-c238-449e-8c13-1648e6ed73a0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4f45d3fb819c","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-abf6db40-c238-449e-8c13-1648e6ed73a0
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
Location: /v1/conversations/cnv_5065d72f-da0b-49ed-95c2-474ef65266db
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5065d72f-da0b-49ed-95c2-474ef65266db","subject":"Error contract","status":"open","region":"eu","participants":["qa-0811a8bab074","qa-4f45d3fb819c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.203830189Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-521db021-319f-4634-bb57-2428c176ff6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-521db021-319f-4634-bb57-2428c176ff6b
Content-Type: application/json

--- request body ---
{"handle":"qa-3dff71850fa0","password":"****"}

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-521db021-319f-4634-bb57-2428c176ff6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ddc1e913-0239-4d16-b6ee-8776869eb994"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5065d72f-da0b-49ed-95c2-474ef65266db/read
correlation: qa-efe3b2e4-2ba0-4bda-b2e5-0f96586f2f8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efe3b2e4-2ba0-4bda-b2e5-0f96586f2f8e
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-efe3b2e4-2ba0-4bda-b2e5-0f96586f2f8e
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_5065d72f-da0b-49ed-95c2-474ef65266db/read","correlationId":"qa-efe3b2e4-2ba0-4bda-b2e5-0f96586f2f8e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f0285c89-9469-4785-ae9e-f21500596ec0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0285c89-9469-4785-ae9e-f21500596ec0
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f0285c89-9469-4785-ae9e-f21500596ec0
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-311c531f-8cde-4413-8b24-d16c2edc67ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-311c531f-8cde-4413-8b24-d16c2edc67ca
Content-Type: application/json

--- request body ---
{"handle":"qa-3dff71850fa0","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-311c531f-8cde-4413-8b24-d16c2edc67ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-311c531f-8cde-4413-8b24-d16c2edc67ca"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7cf5ba69-ca21-408d-83fa-05e3826c4a4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cf5ba69-ca21-408d-83fa-05e3826c4a4a
Content-Type: application/json

--- request body ---
{"handle":"qa-4f45d3fb819c","password":"****"}

--- response: 200 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cf5ba69-ca21-408d-83fa-05e3826c4a4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5c8e3613-f175-4259-b1c8-862ee7ef6039"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dab00779-3cf3-4fcf-8c68-eae24b186095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dab00779-3cf3-4fcf-8c68-eae24b186095
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dab00779-3cf3-4fcf-8c68-eae24b186095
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-d264b4a7-7a9f-4f36-b08f-8fe4e1958cac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d264b4a7-7a9f-4f36-b08f-8fe4e1958cac
Content-Type: application/json

--- request body ---
{"handle":"qa-4f45d3fb819c","password":"****"}

--- response: 401 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d264b4a7-7a9f-4f36-b08f-8fe4e1958cac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d264b4a7-7a9f-4f36-b08f-8fe4e1958cac"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ee7a0e1-c37c-4f8d-87d8-4ad85c280d35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ee7a0e1-c37c-4f8d-87d8-4ad85c280d35
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ee7a0e1-c37c-4f8d-87d8-4ad85c280d35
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-0f3040af-2dd8-45a4-ad79-137ef8eaa22c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f3040af-2dd8-45a4-ad79-137ef8eaa22c
Content-Type: application/json

--- request body ---
{"handle":"qa-0811a8bab074","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f3040af-2dd8-45a4-ad79-137ef8eaa22c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f3040af-2dd8-45a4-ad79-137ef8eaa22c"}
```
