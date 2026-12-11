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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-fde1419a-64f5-44d3-929f-31097774a0d1` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-f7110cca-9326-4542-b8e4-095ea5151463` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-879bc8c7-b2db-4148-a7de-cf57d797e126` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-7447ccd1-527f-4e4d-9140-ad9a92446870` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 36 | `qa-4d2d0747-9ebe-4090-a16f-1e1cc2987d83` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-6948af34-0110-4604-bef4-807c6d769b66` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-9dd0ab07-313b-4d2b-9bf6-4b5e5f9f6847` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-7d00d9d6-9c41-42ca-b5a2-4a2040630cad` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-b9127183-a870-442c-81f4-d0c57e0933bc` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-b5222ac0-dcc6-4f75-89aa-58a29bfa4d29` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fde1419a-64f5-44d3-929f-31097774a0d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fde1419a-64f5-44d3-929f-31097774a0d1
Content-Type: application/json

--- request body ---
{"handle":"qa-04cf564534f6","displayName":"QA 04cf564534f6","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-fde1419a-64f5-44d3-929f-31097774a0d1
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
Location: /v1/accounts/qa-04cf564534f6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ef2fb800-6c8d-412a-a65d-7e303b98d8a6","handle":"qa-04cf564534f6","displayName":"QA 04cf564534f6","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.909375205Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f7110cca-9326-4542-b8e4-095ea5151463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7110cca-9326-4542-b8e4-095ea5151463
Content-Type: application/json

--- request body ---
{"handle":"qa-eea94faa9530","displayName":"QA eea94faa9530","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7110cca-9326-4542-b8e4-095ea5151463
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Location: /v1/accounts/qa-eea94faa9530
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c17ab9ef-af5d-4db8-b644-49d36c7c74a1","handle":"qa-eea94faa9530","displayName":"QA eea94faa9530","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.949269903Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-879bc8c7-b2db-4148-a7de-cf57d797e126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-879bc8c7-b2db-4148-a7de-cf57d797e126
Content-Type: application/json

--- request body ---
{"handle":"qa-04cf564534f6","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-879bc8c7-b2db-4148-a7de-cf57d797e126
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ef2fb800-6c8d-412a-a65d-7e303b98d8a6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7447ccd1-527f-4e4d-9140-ad9a92446870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7447ccd1-527f-4e4d-9140-ad9a92446870
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-eea94faa9530","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7447ccd1-527f-4e4d-9140-ad9a92446870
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
Location: /v1/conversations/cnv_544ef58d-f168-4ce6-b3fa-d9e94a1e6041
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_544ef58d-f168-4ce6-b3fa-d9e94a1e6041","subject":"Error contract","status":"open","region":"eu","participants":["qa-04cf564534f6","qa-eea94faa9530"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.020707820Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_544ef58d-f168-4ce6-b3fa-d9e94a1e6041/messages
correlation: qa-4d2d0747-9ebe-4090-a16f-1e1cc2987d83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d2d0747-9ebe-4090-a16f-1e1cc2987d83
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d2d0747-9ebe-4090-a16f-1e1cc2987d83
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_544ef58d-f168-4ce6-b3fa-d9e94a1e6041/messages","correlationId":"qa-4d2d0747-9ebe-4090-a16f-1e1cc2987d83","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6948af34-0110-4604-bef4-807c6d769b66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6948af34-0110-4604-bef4-807c6d769b66
Content-Type: application/json

--- request body ---
{"handle":"qa-eea94faa9530","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6948af34-0110-4604-bef4-807c6d769b66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c17ab9ef-af5d-4db8-b644-49d36c7c74a1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9dd0ab07-313b-4d2b-9bf6-4b5e5f9f6847

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dd0ab07-313b-4d2b-9bf6-4b5e5f9f6847
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9dd0ab07-313b-4d2b-9bf6-4b5e5f9f6847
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
correlation: qa-7d00d9d6-9c41-42ca-b5a2-4a2040630cad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d00d9d6-9c41-42ca-b5a2-4a2040630cad
Content-Type: application/json

--- request body ---
{"handle":"qa-eea94faa9530","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d00d9d6-9c41-42ca-b5a2-4a2040630cad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d00d9d6-9c41-42ca-b5a2-4a2040630cad"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9127183-a870-442c-81f4-d0c57e0933bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9127183-a870-442c-81f4-d0c57e0933bc
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9127183-a870-442c-81f4-d0c57e0933bc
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
correlation: qa-b5222ac0-dcc6-4f75-89aa-58a29bfa4d29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5222ac0-dcc6-4f75-89aa-58a29bfa4d29
Content-Type: application/json

--- request body ---
{"handle":"qa-04cf564534f6","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5222ac0-dcc6-4f75-89aa-58a29bfa4d29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5222ac0-dcc6-4f75-89aa-58a29bfa4d29"}
```
