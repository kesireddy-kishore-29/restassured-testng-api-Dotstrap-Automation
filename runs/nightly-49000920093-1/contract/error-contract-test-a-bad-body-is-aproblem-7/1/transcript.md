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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-d4fa4ae4-b6a5-4431-8e4b-1658085e1ffb` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-dee3b2c8-2e24-41dd-aaa4-b59d5a5fd079` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-ae75df72-3c3d-4881-abc4-1640d07e81c1` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-7fea5a37-e95a-4ab0-80f5-546430384978` |
| 5 | `PATCH /v1/accounts/me` | 415 | 14 | `qa-7594dd8c-3ecd-4b6a-ad0b-7f7ac9b3ec4b` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-9833e61f-ceb9-4df2-a382-5c41cc9e36a1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-5a617d89-7e16-4d21-a3fb-0ab12b54f727` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-f4d40809-4940-4c38-9dfc-7aba567c8373` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a45c76ee-6723-4a3c-96e0-a65174737dcb` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-e51d7f7f-d3ef-4ec3-a3f1-004bcdc0ccb9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d4fa4ae4-b6a5-4431-8e4b-1658085e1ffb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4fa4ae4-b6a5-4431-8e4b-1658085e1ffb
Content-Type: application/json

--- request body ---
{"handle":"qa-b3b6f8e9430e","displayName":"QA b3b6f8e9430e","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4fa4ae4-b6a5-4431-8e4b-1658085e1ffb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Location: /v1/accounts/qa-b3b6f8e9430e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e501e3b-21e6-4eb6-b85e-d094035d2d84","handle":"qa-b3b6f8e9430e","displayName":"QA b3b6f8e9430e","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.901347866Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dee3b2c8-2e24-41dd-aaa4-b59d5a5fd079

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dee3b2c8-2e24-41dd-aaa4-b59d5a5fd079
Content-Type: application/json

--- request body ---
{"handle":"qa-2240dfec857f","displayName":"QA 2240dfec857f","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-dee3b2c8-2e24-41dd-aaa4-b59d5a5fd079
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Location: /v1/accounts/qa-2240dfec857f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b35d37b-7cff-4140-a6d6-56915e4e4530","handle":"qa-2240dfec857f","displayName":"QA 2240dfec857f","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.960136612Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ae75df72-3c3d-4881-abc4-1640d07e81c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae75df72-3c3d-4881-abc4-1640d07e81c1
Content-Type: application/json

--- request body ---
{"handle":"qa-b3b6f8e9430e","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae75df72-3c3d-4881-abc4-1640d07e81c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e501e3b-21e6-4eb6-b85e-d094035d2d84"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7fea5a37-e95a-4ab0-80f5-546430384978

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fea5a37-e95a-4ab0-80f5-546430384978
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2240dfec857f","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fea5a37-e95a-4ab0-80f5-546430384978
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
Location: /v1/conversations/cnv_406e83e9-c1b6-4da6-be80-58f1ae08a402
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_406e83e9-c1b6-4da6-be80-58f1ae08a402","subject":"Error contract","status":"open","region":"eu","participants":["qa-b3b6f8e9430e","qa-2240dfec857f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.039858173Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-7594dd8c-3ecd-4b6a-ad0b-7f7ac9b3ec4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7594dd8c-3ecd-4b6a-ad0b-7f7ac9b3ec4b
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7594dd8c-3ecd-4b6a-ad0b-7f7ac9b3ec4b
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-7594dd8c-3ecd-4b6a-ad0b-7f7ac9b3ec4b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9833e61f-ceb9-4df2-a382-5c41cc9e36a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9833e61f-ceb9-4df2-a382-5c41cc9e36a1
Content-Type: application/json

--- request body ---
{"handle":"qa-2240dfec857f","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-9833e61f-ceb9-4df2-a382-5c41cc9e36a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b35d37b-7cff-4140-a6d6-56915e4e4530"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a617d89-7e16-4d21-a3fb-0ab12b54f727

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a617d89-7e16-4d21-a3fb-0ab12b54f727
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a617d89-7e16-4d21-a3fb-0ab12b54f727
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
correlation: qa-f4d40809-4940-4c38-9dfc-7aba567c8373

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4d40809-4940-4c38-9dfc-7aba567c8373
Content-Type: application/json

--- request body ---
{"handle":"qa-2240dfec857f","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4d40809-4940-4c38-9dfc-7aba567c8373
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4d40809-4940-4c38-9dfc-7aba567c8373"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a45c76ee-6723-4a3c-96e0-a65174737dcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a45c76ee-6723-4a3c-96e0-a65174737dcb
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a45c76ee-6723-4a3c-96e0-a65174737dcb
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
correlation: qa-e51d7f7f-d3ef-4ec3-a3f1-004bcdc0ccb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e51d7f7f-d3ef-4ec3-a3f1-004bcdc0ccb9
Content-Type: application/json

--- request body ---
{"handle":"qa-b3b6f8e9430e","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e51d7f7f-d3ef-4ec3-a3f1-004bcdc0ccb9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e51d7f7f-d3ef-4ec3-a3f1-004bcdc0ccb9"}
```
