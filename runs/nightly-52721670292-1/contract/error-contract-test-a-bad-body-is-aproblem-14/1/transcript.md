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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-3e1d7981-cb24-43fa-9a63-502cc66a196b` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-21baf3e5-c24d-40cb-8cc4-b51fb0d242c8` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-def3e5a3-ee46-42c3-94cd-cee101817bb2` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-076149a9-45d0-47a6-a731-a1322c85c890` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 23 | `qa-950dd7b9-ad53-491a-acfc-8aa493d223b9` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-7c196963-8eba-4af2-98ef-95def49e34be` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-93981acf-b7c8-429f-a4de-e65239e53212` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-a30cf329-2066-406b-8ca7-1f1c6f74be51` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-65e8d431-381d-4697-85fc-e83d8b23c2a2` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-27705892-37c0-45b3-9a8b-d22abb3d5683` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3e1d7981-cb24-43fa-9a63-502cc66a196b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e1d7981-cb24-43fa-9a63-502cc66a196b
Content-Type: application/json

--- request body ---
{"handle":"qa-d5ac3c299a37","displayName":"QA d5ac3c299a37","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e1d7981-cb24-43fa-9a63-502cc66a196b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Location: /v1/accounts/qa-d5ac3c299a37
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0380930-1d33-4efd-b05c-0ac2af58bed7","handle":"qa-d5ac3c299a37","displayName":"QA d5ac3c299a37","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.017491939Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-21baf3e5-c24d-40cb-8cc4-b51fb0d242c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21baf3e5-c24d-40cb-8cc4-b51fb0d242c8
Content-Type: application/json

--- request body ---
{"handle":"qa-86a6c49e8e5c","displayName":"QA 86a6c49e8e5c","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-21baf3e5-c24d-40cb-8cc4-b51fb0d242c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 8
Location: /v1/accounts/qa-86a6c49e8e5c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_13e40102-a669-4b22-b0c5-3910e8ff53c6","handle":"qa-86a6c49e8e5c","displayName":"QA 86a6c49e8e5c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.058079434Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-def3e5a3-ee46-42c3-94cd-cee101817bb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-def3e5a3-ee46-42c3-94cd-cee101817bb2
Content-Type: application/json

--- request body ---
{"handle":"qa-d5ac3c299a37","password":"****"}

--- response: 200 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-def3e5a3-ee46-42c3-94cd-cee101817bb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0380930-1d33-4efd-b05c-0ac2af58bed7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-076149a9-45d0-47a6-a731-a1322c85c890

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-076149a9-45d0-47a6-a731-a1322c85c890
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-86a6c49e8e5c","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-076149a9-45d0-47a6-a731-a1322c85c890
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
Location: /v1/conversations/cnv_fedd8845-8911-4b34-ad14-de5e97e8f479
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fedd8845-8911-4b34-ad14-de5e97e8f479","subject":"Error contract","status":"open","region":"eu","participants":["qa-d5ac3c299a37","qa-86a6c49e8e5c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.146981232Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_fedd8845-8911-4b34-ad14-de5e97e8f479/messages
correlation: qa-950dd7b9-ad53-491a-acfc-8aa493d223b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-950dd7b9-ad53-491a-acfc-8aa493d223b9
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-950dd7b9-ad53-491a-acfc-8aa493d223b9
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_fedd8845-8911-4b34-ad14-de5e97e8f479/messages","correlationId":"qa-950dd7b9-ad53-491a-acfc-8aa493d223b9","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7c196963-8eba-4af2-98ef-95def49e34be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c196963-8eba-4af2-98ef-95def49e34be
Content-Type: application/json

--- request body ---
{"handle":"qa-86a6c49e8e5c","password":"****"}

--- response: 200 in 34 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c196963-8eba-4af2-98ef-95def49e34be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13e40102-a669-4b22-b0c5-3910e8ff53c6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-93981acf-b7c8-429f-a4de-e65239e53212

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93981acf-b7c8-429f-a4de-e65239e53212
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-93981acf-b7c8-429f-a4de-e65239e53212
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
correlation: qa-a30cf329-2066-406b-8ca7-1f1c6f74be51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a30cf329-2066-406b-8ca7-1f1c6f74be51
Content-Type: application/json

--- request body ---
{"handle":"qa-86a6c49e8e5c","password":"****"}

--- response: 401 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a30cf329-2066-406b-8ca7-1f1c6f74be51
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a30cf329-2066-406b-8ca7-1f1c6f74be51"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65e8d431-381d-4697-85fc-e83d8b23c2a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65e8d431-381d-4697-85fc-e83d8b23c2a2
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65e8d431-381d-4697-85fc-e83d8b23c2a2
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
correlation: qa-27705892-37c0-45b3-9a8b-d22abb3d5683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27705892-37c0-45b3-9a8b-d22abb3d5683
Content-Type: application/json

--- request body ---
{"handle":"qa-d5ac3c299a37","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27705892-37c0-45b3-9a8b-d22abb3d5683
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-27705892-37c0-45b3-9a8b-d22abb3d5683"}
```
