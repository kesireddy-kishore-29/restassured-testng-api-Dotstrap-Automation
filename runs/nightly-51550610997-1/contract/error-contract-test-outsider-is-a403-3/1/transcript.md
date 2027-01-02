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
| 1 | `POST /v1/accounts` | 201 | 496 | `qa-85431ba4-512c-40f5-a4cc-218b34e595d5` |
| 2 | `POST /v1/accounts` | 201 | 97 | `qa-e595c4b5-f3ae-428f-9c33-b9340b1b26fd` |
| 3 | `POST /v1/accounts` | 201 | 45 | `qa-30b19f13-75a8-40dd-ab16-d5f3de358f62` |
| 4 | `POST /v1/auth/token` | 200 | 12 | `qa-263716a2-8869-4021-b068-4a9ca9381108` |
| 5 | `POST /v1/conversations` | 201 | 78 | `qa-a4eeb1cd-cd05-4278-bcc7-8e66c4b25a8b` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-3e47051f-a0cb-48c7-94d7-3f91cb9b2f24` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 25 | `qa-8ae71456-f33a-418c-935b-60684de3b291` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c1bb6351-ae78-49b8-ab9d-6c69dfb03a0b` |
| 9 | `POST /v1/auth/token` | 401 | 26 | `qa-916adb75-b79c-4b21-891b-ba6fda242894` |
| 10 | `POST /v1/auth/token` | 200 | 70 | `qa-c3ffc52f-a64f-4f5c-ac7b-ae6be479c0d9` |
| 11 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-79698bd3-9eb7-477e-a696-4b593f424b89` |
| 12 | `POST /v1/auth/token` | 401 | 38 | `qa-fe620185-f2be-44b6-a235-292f8723b316` |
| 13 | `DELETE /v1/accounts/me` | 204 | 47 | `qa-b5922972-332c-4dea-aff6-3c2c49ed9e85` |
| 14 | `POST /v1/auth/token` | 401 | 43 | `qa-0bcaa118-5472-41bc-b6a3-8d40f6740dc2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-85431ba4-512c-40f5-a4cc-218b34e595d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85431ba4-512c-40f5-a4cc-218b34e595d5
Content-Type: application/json

--- request body ---
{"handle":"qa-e53154e04f83","displayName":"QA e53154e04f83","password":"****","region":"eu"}

--- response: 201 in 496 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-85431ba4-512c-40f5-a4cc-218b34e595d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Location: /v1/accounts/qa-e53154e04f83
X-Served-Region: eu
Content-Length: 181

{"id":"acc_88284ae0-fc79-4ed9-bac1-290cb81831ef","handle":"qa-e53154e04f83","displayName":"QA e53154e04f83","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.396346757Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e595c4b5-f3ae-428f-9c33-b9340b1b26fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e595c4b5-f3ae-428f-9c33-b9340b1b26fd
Content-Type: application/json

--- request body ---
{"handle":"qa-31bff5cec342","displayName":"QA 31bff5cec342","password":"****","region":"eu"}

--- response: 201 in 97 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e595c4b5-f3ae-428f-9c33-b9340b1b26fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-31bff5cec342
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2610267-4f30-4be4-afb3-4e13fb628945","handle":"qa-31bff5cec342","displayName":"QA 31bff5cec342","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.895732518Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-30b19f13-75a8-40dd-ab16-d5f3de358f62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30b19f13-75a8-40dd-ab16-d5f3de358f62
Content-Type: application/json

--- request body ---
{"handle":"qa-962c5019f116","displayName":"QA 962c5019f116","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-30b19f13-75a8-40dd-ab16-d5f3de358f62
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
Location: /v1/accounts/qa-962c5019f116
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dab8a758-d96a-47c2-8696-ee8f7877b761","handle":"qa-962c5019f116","displayName":"QA 962c5019f116","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.979878297Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-263716a2-8869-4021-b068-4a9ca9381108

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-263716a2-8869-4021-b068-4a9ca9381108
Content-Type: application/json

--- request body ---
{"handle":"qa-e53154e04f83","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-263716a2-8869-4021-b068-4a9ca9381108
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88284ae0-fc79-4ed9-bac1-290cb81831ef"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-a4eeb1cd-cd05-4278-bcc7-8e66c4b25a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4eeb1cd-cd05-4278-bcc7-8e66c4b25a8b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-31bff5cec342","subject":"Error contract","message":"Hi"}

--- response: 201 in 78 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4eeb1cd-cd05-4278-bcc7-8e66c4b25a8b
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
Location: /v1/conversations/cnv_391fda8f-49a0-41db-8406-b3f1bd48d03c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_391fda8f-49a0-41db-8406-b3f1bd48d03c","subject":"Error contract","status":"open","region":"eu","participants":["qa-e53154e04f83","qa-31bff5cec342"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.095302672Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3e47051f-a0cb-48c7-94d7-3f91cb9b2f24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e47051f-a0cb-48c7-94d7-3f91cb9b2f24
Content-Type: application/json

--- request body ---
{"handle":"qa-962c5019f116","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e47051f-a0cb-48c7-94d7-3f91cb9b2f24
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dab8a758-d96a-47c2-8696-ee8f7877b761"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_391fda8f-49a0-41db-8406-b3f1bd48d03c/read
correlation: qa-8ae71456-f33a-418c-935b-60684de3b291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ae71456-f33a-418c-935b-60684de3b291
Content-Type: application/json

--- response: 403 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ae71456-f33a-418c-935b-60684de3b291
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_391fda8f-49a0-41db-8406-b3f1bd48d03c/read","correlationId":"qa-8ae71456-f33a-418c-935b-60684de3b291"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1bb6351-ae78-49b8-ab9d-6c69dfb03a0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1bb6351-ae78-49b8-ab9d-6c69dfb03a0b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1bb6351-ae78-49b8-ab9d-6c69dfb03a0b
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
correlation: qa-916adb75-b79c-4b21-891b-ba6fda242894

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-916adb75-b79c-4b21-891b-ba6fda242894
Content-Type: application/json

--- request body ---
{"handle":"qa-962c5019f116","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-916adb75-b79c-4b21-891b-ba6fda242894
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-916adb75-b79c-4b21-891b-ba6fda242894"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c3ffc52f-a64f-4f5c-ac7b-ae6be479c0d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3ffc52f-a64f-4f5c-ac7b-ae6be479c0d9
Content-Type: application/json

--- request body ---
{"handle":"qa-31bff5cec342","password":"****"}

--- response: 200 in 70 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3ffc52f-a64f-4f5c-ac7b-ae6be479c0d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2610267-4f30-4be4-afb3-4e13fb628945"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79698bd3-9eb7-477e-a696-4b593f424b89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79698bd3-9eb7-477e-a696-4b593f424b89
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79698bd3-9eb7-477e-a696-4b593f424b89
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
correlation: qa-fe620185-f2be-44b6-a235-292f8723b316

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe620185-f2be-44b6-a235-292f8723b316
Content-Type: application/json

--- request body ---
{"handle":"qa-31bff5cec342","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe620185-f2be-44b6-a235-292f8723b316
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe620185-f2be-44b6-a235-292f8723b316"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b5922972-332c-4dea-aff6-3c2c49ed9e85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5922972-332c-4dea-aff6-3c2c49ed9e85
Content-Type: application/json

--- response: 204 in 47 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b5922972-332c-4dea-aff6-3c2c49ed9e85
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
correlation: qa-0bcaa118-5472-41bc-b6a3-8d40f6740dc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bcaa118-5472-41bc-b6a3-8d40f6740dc2
Content-Type: application/json

--- request body ---
{"handle":"qa-e53154e04f83","password":"****"}

--- response: 401 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bcaa118-5472-41bc-b6a3-8d40f6740dc2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0bcaa118-5472-41bc-b6a3-8d40f6740dc2"}
```
