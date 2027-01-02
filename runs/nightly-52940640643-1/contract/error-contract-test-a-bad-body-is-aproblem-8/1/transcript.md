# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-14cbc46c-fed3-4b0d-a98a-cb936674252b` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-c98d3e5d-df32-48f9-841c-89da8fe71a25` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-0def9a3e-5394-4416-964c-b7010a38e9b0` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-f92e9190-78a4-4cd8-b9a2-f86b2598ae0e` |
| 5 | `PATCH /v1/accounts/me` | 422 | 18 | `qa-455ab386-4276-46cd-9548-0972e1d27870` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-98cb0817-1954-46c1-9c8e-f7894ca149d4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ef712ca8-6de2-4909-85ae-b02f87b11a98` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-83869746-1f61-47ab-a9fa-2c7ffc00623c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-f508fc95-a48e-4269-ae71-c83395c27bed` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-c6264926-765d-44a2-8d48-f228718a2863` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-14cbc46c-fed3-4b0d-a98a-cb936674252b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14cbc46c-fed3-4b0d-a98a-cb936674252b
Content-Type: application/json

--- request body ---
{"handle":"qa-0241f9238fef","displayName":"QA 0241f9238fef","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-14cbc46c-fed3-4b0d-a98a-cb936674252b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 7
Location: /v1/accounts/qa-0241f9238fef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c29ad47-395f-468b-8999-061cdcd04392","handle":"qa-0241f9238fef","displayName":"QA 0241f9238fef","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.494898840Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c98d3e5d-df32-48f9-841c-89da8fe71a25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c98d3e5d-df32-48f9-841c-89da8fe71a25
Content-Type: application/json

--- request body ---
{"handle":"qa-2a7841f5807d","displayName":"QA 2a7841f5807d","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c98d3e5d-df32-48f9-841c-89da8fe71a25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Location: /v1/accounts/qa-2a7841f5807d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6cd43758-209d-4ebb-ba86-b614413cf740","handle":"qa-2a7841f5807d","displayName":"QA 2a7841f5807d","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.578554577Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0def9a3e-5394-4416-964c-b7010a38e9b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0def9a3e-5394-4416-964c-b7010a38e9b0
Content-Type: application/json

--- request body ---
{"handle":"qa-0241f9238fef","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-0def9a3e-5394-4416-964c-b7010a38e9b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c29ad47-395f-468b-8999-061cdcd04392"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f92e9190-78a4-4cd8-b9a2-f86b2598ae0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f92e9190-78a4-4cd8-b9a2-f86b2598ae0e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a7841f5807d","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f92e9190-78a4-4cd8-b9a2-f86b2598ae0e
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
Location: /v1/conversations/cnv_87cdba48-93ab-48c0-b65a-f395c37aaa3c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_87cdba48-93ab-48c0-b65a-f395c37aaa3c","subject":"Error contract","status":"open","region":"eu","participants":["qa-0241f9238fef","qa-2a7841f5807d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.683862183Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-455ab386-4276-46cd-9548-0972e1d27870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-455ab386-4276-46cd-9548-0972e1d27870
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-455ab386-4276-46cd-9548-0972e1d27870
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-455ab386-4276-46cd-9548-0972e1d27870","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-98cb0817-1954-46c1-9c8e-f7894ca149d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98cb0817-1954-46c1-9c8e-f7894ca149d4
Content-Type: application/json

--- request body ---
{"handle":"qa-2a7841f5807d","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-98cb0817-1954-46c1-9c8e-f7894ca149d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6cd43758-209d-4ebb-ba86-b614413cf740"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ef712ca8-6de2-4909-85ae-b02f87b11a98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef712ca8-6de2-4909-85ae-b02f87b11a98
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ef712ca8-6de2-4909-85ae-b02f87b11a98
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
correlation: qa-83869746-1f61-47ab-a9fa-2c7ffc00623c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83869746-1f61-47ab-a9fa-2c7ffc00623c
Content-Type: application/json

--- request body ---
{"handle":"qa-2a7841f5807d","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83869746-1f61-47ab-a9fa-2c7ffc00623c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-83869746-1f61-47ab-a9fa-2c7ffc00623c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f508fc95-a48e-4269-ae71-c83395c27bed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f508fc95-a48e-4269-ae71-c83395c27bed
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f508fc95-a48e-4269-ae71-c83395c27bed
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
correlation: qa-c6264926-765d-44a2-8d48-f228718a2863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6264926-765d-44a2-8d48-f228718a2863
Content-Type: application/json

--- request body ---
{"handle":"qa-0241f9238fef","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6264926-765d-44a2-8d48-f228718a2863
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c6264926-765d-44a2-8d48-f228718a2863"}
```
