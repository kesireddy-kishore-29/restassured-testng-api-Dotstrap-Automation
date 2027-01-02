# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 556 | `qa-d87f7fad-815b-48ee-9b37-e25ec67f3806` |
| 2 | `POST /v1/accounts` | 201 | 75 | `qa-d241d8d6-0fc1-473f-99d1-9e4c49a87386` |
| 3 | `POST /v1/accounts` | 201 | 53 | `qa-275d3050-ab2a-4ed7-bd6c-d52b312087c3` |
| 4 | `POST /v1/auth/token` | 200 | 74 | `qa-2b3c2589-bb74-415f-821d-da67808b0474` |
| 5 | `POST /v1/conversations` | 201 | 85 | `qa-fe67e0b0-1db1-4c90-bf18-7f9fdf2fc941` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-3e4c73ee-afbd-4aaf-97b4-661e4b5be409` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 22 | `qa-48481ff4-a11c-4889-818d-786da8a6fbc0` |
| 8 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-f5c29f78-a250-41ab-b978-ba5ca69c8599` |
| 9 | `POST /v1/auth/token` | 401 | 57 | `qa-0518a372-b2b7-4b4e-9c94-0045fc168687` |
| 10 | `POST /v1/auth/token` | 200 | 23 | `qa-1d014227-b0f9-4a89-9bd9-b7a8c27f0a0d` |
| 11 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-d00d0964-0f1c-441a-b93b-72fb76a051fb` |
| 12 | `POST /v1/auth/token` | 401 | 44 | `qa-5a9a01da-9a1e-48b0-8eed-da1319687374` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-9183abc3-7161-4636-b4c6-1bc5f7a8effa` |
| 14 | `POST /v1/auth/token` | 401 | 28 | `qa-418b35f3-732d-4e5a-a182-5d0c23989c67` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d87f7fad-815b-48ee-9b37-e25ec67f3806

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d87f7fad-815b-48ee-9b37-e25ec67f3806
Content-Type: application/json

--- request body ---
{"handle":"qa-7f8b32bfeb6e","displayName":"QA 7f8b32bfeb6e","password":"****","region":"eu"}

--- response: 201 in 556 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d87f7fad-815b-48ee-9b37-e25ec67f3806
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-7f8b32bfeb6e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bee1008d-d0a1-4d4c-86c3-5013aa5d2048","handle":"qa-7f8b32bfeb6e","displayName":"QA 7f8b32bfeb6e","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.570610314Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d241d8d6-0fc1-473f-99d1-9e4c49a87386

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d241d8d6-0fc1-473f-99d1-9e4c49a87386
Content-Type: application/json

--- request body ---
{"handle":"qa-923733b971d4","displayName":"QA 923733b971d4","password":"****","region":"eu"}

--- response: 201 in 75 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d241d8d6-0fc1-473f-99d1-9e4c49a87386
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-923733b971d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c443eebe-efef-4108-ac8c-754b922c1ef9","handle":"qa-923733b971d4","displayName":"QA 923733b971d4","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.005444145Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-275d3050-ab2a-4ed7-bd6c-d52b312087c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-275d3050-ab2a-4ed7-bd6c-d52b312087c3
Content-Type: application/json

--- request body ---
{"handle":"qa-5a2f277ef650","displayName":"QA 5a2f277ef650","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-275d3050-ab2a-4ed7-bd6c-d52b312087c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-5a2f277ef650
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc08d6a5-3011-4535-9b1f-914bbe1a720f","handle":"qa-5a2f277ef650","displayName":"QA 5a2f277ef650","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.103590349Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-2b3c2589-bb74-415f-821d-da67808b0474

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b3c2589-bb74-415f-821d-da67808b0474
Content-Type: application/json

--- request body ---
{"handle":"qa-7f8b32bfeb6e","password":"****"}

--- response: 200 in 74 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b3c2589-bb74-415f-821d-da67808b0474
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bee1008d-d0a1-4d4c-86c3-5013aa5d2048"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-fe67e0b0-1db1-4c90-bf18-7f9fdf2fc941

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe67e0b0-1db1-4c90-bf18-7f9fdf2fc941
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-923733b971d4","subject":"Error contract","message":"Hi"}

--- response: 201 in 85 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe67e0b0-1db1-4c90-bf18-7f9fdf2fc941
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
Location: /v1/conversations/cnv_24ff2f69-c9e2-4cb4-a745-63d1235fb473
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_24ff2f69-c9e2-4cb4-a745-63d1235fb473","subject":"Error contract","status":"open","region":"eu","participants":["qa-7f8b32bfeb6e","qa-923733b971d4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.316812990Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3e4c73ee-afbd-4aaf-97b4-661e4b5be409

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e4c73ee-afbd-4aaf-97b4-661e4b5be409
Content-Type: application/json

--- request body ---
{"handle":"qa-5a2f277ef650","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e4c73ee-afbd-4aaf-97b4-661e4b5be409
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dc08d6a5-3011-4535-9b1f-914bbe1a720f"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_24ff2f69-c9e2-4cb4-a745-63d1235fb473/messages
correlation: qa-48481ff4-a11c-4889-818d-786da8a6fbc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48481ff4-a11c-4889-818d-786da8a6fbc0
Content-Type: application/json

--- response: 403 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48481ff4-a11c-4889-818d-786da8a6fbc0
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_24ff2f69-c9e2-4cb4-a745-63d1235fb473/messages","correlationId":"qa-48481ff4-a11c-4889-818d-786da8a6fbc0"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f5c29f78-a250-41ab-b978-ba5ca69c8599

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5c29f78-a250-41ab-b978-ba5ca69c8599
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f5c29f78-a250-41ab-b978-ba5ca69c8599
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
correlation: qa-0518a372-b2b7-4b4e-9c94-0045fc168687

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0518a372-b2b7-4b4e-9c94-0045fc168687
Content-Type: application/json

--- request body ---
{"handle":"qa-5a2f277ef650","password":"****"}

--- response: 401 in 57 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0518a372-b2b7-4b4e-9c94-0045fc168687
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0518a372-b2b7-4b4e-9c94-0045fc168687"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1d014227-b0f9-4a89-9bd9-b7a8c27f0a0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d014227-b0f9-4a89-9bd9-b7a8c27f0a0d
Content-Type: application/json

--- request body ---
{"handle":"qa-923733b971d4","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d014227-b0f9-4a89-9bd9-b7a8c27f0a0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c443eebe-efef-4108-ac8c-754b922c1ef9"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d00d0964-0f1c-441a-b93b-72fb76a051fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d00d0964-0f1c-441a-b93b-72fb76a051fb
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d00d0964-0f1c-441a-b93b-72fb76a051fb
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
correlation: qa-5a9a01da-9a1e-48b0-8eed-da1319687374

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a9a01da-9a1e-48b0-8eed-da1319687374
Content-Type: application/json

--- request body ---
{"handle":"qa-923733b971d4","password":"****"}

--- response: 401 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a9a01da-9a1e-48b0-8eed-da1319687374
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5a9a01da-9a1e-48b0-8eed-da1319687374"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9183abc3-7161-4636-b4c6-1bc5f7a8effa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9183abc3-7161-4636-b4c6-1bc5f7a8effa
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9183abc3-7161-4636-b4c6-1bc5f7a8effa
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
correlation: qa-418b35f3-732d-4e5a-a182-5d0c23989c67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-418b35f3-732d-4e5a-a182-5d0c23989c67
Content-Type: application/json

--- request body ---
{"handle":"qa-7f8b32bfeb6e","password":"****"}

--- response: 401 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-418b35f3-732d-4e5a-a182-5d0c23989c67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-418b35f3-732d-4e5a-a182-5d0c23989c67"}
```
