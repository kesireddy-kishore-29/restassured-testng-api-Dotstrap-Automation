# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-bc28045d-cacc-44da-8415-98e45d3867cc` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-80197e1e-0ced-43c5-8964-33c790c64680` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-7e5d9f2d-a727-4821-9cda-4926b60e24ed` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-a6d8894f-f1f0-41f4-882a-6ed4fc3690c0` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 20 | `qa-27635a45-62ff-4e39-9dfb-1bb4c421b06d` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-b82f797f-3cfe-49c4-93f0-24beb81719c3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-d43c8f85-9fe6-4820-ad79-ffc08d3ab892` |
| 8 | `POST /v1/auth/token` | 401 | 49 | `qa-7222a9c1-3d56-4a25-ae48-7cb319012241` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8ffaaeab-a72d-48c1-8634-85d5181fb852` |
| 10 | `POST /v1/auth/token` | 401 | 36 | `qa-e4a9bed7-2c7a-42cb-91aa-266e51c49072` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc28045d-cacc-44da-8415-98e45d3867cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc28045d-cacc-44da-8415-98e45d3867cc
Content-Type: application/json

--- request body ---
{"handle":"qa-b49dbc0d3c40","displayName":"QA b49dbc0d3c40","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc28045d-cacc-44da-8415-98e45d3867cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Location: /v1/accounts/qa-b49dbc0d3c40
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ecabe269-26f7-434c-8d70-d5dbe80f0c19","handle":"qa-b49dbc0d3c40","displayName":"QA b49dbc0d3c40","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.685409489Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-80197e1e-0ced-43c5-8964-33c790c64680

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80197e1e-0ced-43c5-8964-33c790c64680
Content-Type: application/json

--- request body ---
{"handle":"qa-457c45f925af","displayName":"QA 457c45f925af","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-80197e1e-0ced-43c5-8964-33c790c64680
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Location: /v1/accounts/qa-457c45f925af
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18917240-f0c8-40da-bd40-a29624b70902","handle":"qa-457c45f925af","displayName":"QA 457c45f925af","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.736783989Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7e5d9f2d-a727-4821-9cda-4926b60e24ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e5d9f2d-a727-4821-9cda-4926b60e24ed
Content-Type: application/json

--- request body ---
{"handle":"qa-b49dbc0d3c40","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e5d9f2d-a727-4821-9cda-4926b60e24ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ecabe269-26f7-434c-8d70-d5dbe80f0c19"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a6d8894f-f1f0-41f4-882a-6ed4fc3690c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6d8894f-f1f0-41f4-882a-6ed4fc3690c0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-457c45f925af","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6d8894f-f1f0-41f4-882a-6ed4fc3690c0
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
Location: /v1/conversations/cnv_38cf5338-39d1-4470-9b9e-5ecdf1d1c0ad
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_38cf5338-39d1-4470-9b9e-5ecdf1d1c0ad","subject":"Error contract","status":"open","region":"eu","participants":["qa-b49dbc0d3c40","qa-457c45f925af"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.823913222Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_38cf5338-39d1-4470-9b9e-5ecdf1d1c0ad/messages
correlation: qa-27635a45-62ff-4e39-9dfb-1bb4c421b06d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27635a45-62ff-4e39-9dfb-1bb4c421b06d
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27635a45-62ff-4e39-9dfb-1bb4c421b06d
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_38cf5338-39d1-4470-9b9e-5ecdf1d1c0ad/messages","correlationId":"qa-27635a45-62ff-4e39-9dfb-1bb4c421b06d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b82f797f-3cfe-49c4-93f0-24beb81719c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b82f797f-3cfe-49c4-93f0-24beb81719c3
Content-Type: application/json

--- request body ---
{"handle":"qa-457c45f925af","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b82f797f-3cfe-49c4-93f0-24beb81719c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18917240-f0c8-40da-bd40-a29624b70902"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d43c8f85-9fe6-4820-ad79-ffc08d3ab892

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d43c8f85-9fe6-4820-ad79-ffc08d3ab892
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d43c8f85-9fe6-4820-ad79-ffc08d3ab892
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
correlation: qa-7222a9c1-3d56-4a25-ae48-7cb319012241

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7222a9c1-3d56-4a25-ae48-7cb319012241
Content-Type: application/json

--- request body ---
{"handle":"qa-457c45f925af","password":"****"}

--- response: 401 in 49 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7222a9c1-3d56-4a25-ae48-7cb319012241
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7222a9c1-3d56-4a25-ae48-7cb319012241"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ffaaeab-a72d-48c1-8634-85d5181fb852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ffaaeab-a72d-48c1-8634-85d5181fb852
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ffaaeab-a72d-48c1-8634-85d5181fb852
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
correlation: qa-e4a9bed7-2c7a-42cb-91aa-266e51c49072

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4a9bed7-2c7a-42cb-91aa-266e51c49072
Content-Type: application/json

--- request body ---
{"handle":"qa-b49dbc0d3c40","password":"****"}

--- response: 401 in 36 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4a9bed7-2c7a-42cb-91aa-266e51c49072
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4a9bed7-2c7a-42cb-91aa-266e51c49072"}
```
