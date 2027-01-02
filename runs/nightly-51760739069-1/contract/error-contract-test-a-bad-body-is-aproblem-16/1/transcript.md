# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-da5bc02a-0abd-4b6b-999a-1c4c3a3b346d` |
| 2 | `POST /v1/accounts` | 201 | 77 | `qa-3d2c070c-efcf-476c-b403-30c54ccdeeb1` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-8c22b67f-c0bf-4b90-b8cc-e5524d15da8e` |
| 4 | `POST /v1/conversations` | 201 | 35 | `qa-922cb7e7-0100-4e7f-b621-65cc33fe050e` |
| 5 | `POST /v1/credits/purchases` | 415 | 28 | `qa-f543334a-dede-4172-b711-6dbeaeb6dfec` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-7e8aefb1-72f8-49b6-9aa4-3cffb3cbf736` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-216e2bd9-7bb9-40e6-8d89-df4bea572846` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-709fc868-d2b9-49a4-9369-de72c25a76ed` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-6f7f6a73-4108-4d26-b878-25ec8606df77` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-37a43332-4f81-4fc6-bce1-a402106975f1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-da5bc02a-0abd-4b6b-999a-1c4c3a3b346d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da5bc02a-0abd-4b6b-999a-1c4c3a3b346d
Content-Type: application/json

--- request body ---
{"handle":"qa-b7cf2f1fa6dc","displayName":"QA b7cf2f1fa6dc","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-da5bc02a-0abd-4b6b-999a-1c4c3a3b346d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Location: /v1/accounts/qa-b7cf2f1fa6dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95756b55-326a-44a0-a61c-f8fe1b3a2c2e","handle":"qa-b7cf2f1fa6dc","displayName":"QA b7cf2f1fa6dc","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.213636439Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3d2c070c-efcf-476c-b403-30c54ccdeeb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d2c070c-efcf-476c-b403-30c54ccdeeb1
Content-Type: application/json

--- request body ---
{"handle":"qa-7d33460cb2ad","displayName":"QA 7d33460cb2ad","password":"****","region":"eu"}

--- response: 201 in 77 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d2c070c-efcf-476c-b403-30c54ccdeeb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Location: /v1/accounts/qa-7d33460cb2ad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_10cb13ab-8cda-458e-bc94-a478cbe3ceac","handle":"qa-7d33460cb2ad","displayName":"QA 7d33460cb2ad","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.322659158Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8c22b67f-c0bf-4b90-b8cc-e5524d15da8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c22b67f-c0bf-4b90-b8cc-e5524d15da8e
Content-Type: application/json

--- request body ---
{"handle":"qa-b7cf2f1fa6dc","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c22b67f-c0bf-4b90-b8cc-e5524d15da8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95756b55-326a-44a0-a61c-f8fe1b3a2c2e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-922cb7e7-0100-4e7f-b621-65cc33fe050e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-922cb7e7-0100-4e7f-b621-65cc33fe050e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7d33460cb2ad","subject":"Error contract","message":"Hi"}

--- response: 201 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-922cb7e7-0100-4e7f-b621-65cc33fe050e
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
Location: /v1/conversations/cnv_89f29590-b2aa-4c0d-875b-45e58b2cb021
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_89f29590-b2aa-4c0d-875b-45e58b2cb021","subject":"Error contract","status":"open","region":"eu","participants":["qa-b7cf2f1fa6dc","qa-7d33460cb2ad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.413431573Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f543334a-dede-4172-b711-6dbeaeb6dfec

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3e0f94c9839542d494ad27a4ce865c35
X-Correlation-Id: qa-f543334a-dede-4172-b711-6dbeaeb6dfec
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f543334a-dede-4172-b711-6dbeaeb6dfec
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-f543334a-dede-4172-b711-6dbeaeb6dfec"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7e8aefb1-72f8-49b6-9aa4-3cffb3cbf736

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e8aefb1-72f8-49b6-9aa4-3cffb3cbf736
Content-Type: application/json

--- request body ---
{"handle":"qa-7d33460cb2ad","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e8aefb1-72f8-49b6-9aa4-3cffb3cbf736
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_10cb13ab-8cda-458e-bc94-a478cbe3ceac"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-216e2bd9-7bb9-40e6-8d89-df4bea572846

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-216e2bd9-7bb9-40e6-8d89-df4bea572846
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-216e2bd9-7bb9-40e6-8d89-df4bea572846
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
correlation: qa-709fc868-d2b9-49a4-9369-de72c25a76ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-709fc868-d2b9-49a4-9369-de72c25a76ed
Content-Type: application/json

--- request body ---
{"handle":"qa-7d33460cb2ad","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-709fc868-d2b9-49a4-9369-de72c25a76ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-709fc868-d2b9-49a4-9369-de72c25a76ed"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6f7f6a73-4108-4d26-b878-25ec8606df77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f7f6a73-4108-4d26-b878-25ec8606df77
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6f7f6a73-4108-4d26-b878-25ec8606df77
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
correlation: qa-37a43332-4f81-4fc6-bce1-a402106975f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37a43332-4f81-4fc6-bce1-a402106975f1
Content-Type: application/json

--- request body ---
{"handle":"qa-b7cf2f1fa6dc","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37a43332-4f81-4fc6-bce1-a402106975f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37a43332-4f81-4fc6-bce1-a402106975f1"}
```
