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
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-6390f763-ad90-4fad-b394-05f61baf011e` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-ff8bc2f3-4040-47b6-b7fb-749bb00eddd5` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-cf692c37-4e71-4de7-ad53-6940c645c9cb` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-453678b6-2cce-4ecf-9d3c-7cf2a0ae6c6c` |
| 5 | `POST /v1/credits/purchases` | 415 | 7 | `qa-913d5b83-b0b2-4c6e-9a17-99e7b7ad8980` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-7353b51f-9e58-4041-b3e9-78a529c9e69c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-27a612e0-f7f3-4276-8842-37d92f6f55fc` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-0d7ce43c-5ddc-4dd6-b54d-6d6d7662068b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-f93f3a4e-02c6-4a27-918a-90a776b10d0f` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-f899ca5b-b5d1-4878-886b-53deee6eb52e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6390f763-ad90-4fad-b394-05f61baf011e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6390f763-ad90-4fad-b394-05f61baf011e
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb3897821a1","displayName":"QA 2cb3897821a1","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6390f763-ad90-4fad-b394-05f61baf011e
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
Location: /v1/accounts/qa-2cb3897821a1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba170228-6d11-40bb-86cb-c37101e59d26","handle":"qa-2cb3897821a1","displayName":"QA 2cb3897821a1","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.962935845Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ff8bc2f3-4040-47b6-b7fb-749bb00eddd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff8bc2f3-4040-47b6-b7fb-749bb00eddd5
Content-Type: application/json

--- request body ---
{"handle":"qa-d75aded61999","displayName":"QA d75aded61999","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff8bc2f3-4040-47b6-b7fb-749bb00eddd5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Location: /v1/accounts/qa-d75aded61999
X-Served-Region: eu
Content-Length: 181

{"id":"acc_00e2daf4-3c70-45e2-b483-be2cba2b6059","handle":"qa-d75aded61999","displayName":"QA d75aded61999","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.014352539Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cf692c37-4e71-4de7-ad53-6940c645c9cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf692c37-4e71-4de7-ad53-6940c645c9cb
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb3897821a1","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf692c37-4e71-4de7-ad53-6940c645c9cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba170228-6d11-40bb-86cb-c37101e59d26"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-453678b6-2cce-4ecf-9d3c-7cf2a0ae6c6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-453678b6-2cce-4ecf-9d3c-7cf2a0ae6c6c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d75aded61999","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-453678b6-2cce-4ecf-9d3c-7cf2a0ae6c6c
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
Location: /v1/conversations/cnv_8715cf2e-0e6a-4612-9050-340ee55d94a4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8715cf2e-0e6a-4612-9050-340ee55d94a4","subject":"Error contract","status":"open","region":"eu","participants":["qa-2cb3897821a1","qa-d75aded61999"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:42.071903393Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-913d5b83-b0b2-4c6e-9a17-99e7b7ad8980

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ebc643c22fd349ac868fb7402212bf1a
X-Correlation-Id: qa-913d5b83-b0b2-4c6e-9a17-99e7b7ad8980
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-913d5b83-b0b2-4c6e-9a17-99e7b7ad8980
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-913d5b83-b0b2-4c6e-9a17-99e7b7ad8980"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7353b51f-9e58-4041-b3e9-78a529c9e69c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7353b51f-9e58-4041-b3e9-78a529c9e69c
Content-Type: application/json

--- request body ---
{"handle":"qa-d75aded61999","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7353b51f-9e58-4041-b3e9-78a529c9e69c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_00e2daf4-3c70-45e2-b483-be2cba2b6059"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27a612e0-f7f3-4276-8842-37d92f6f55fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27a612e0-f7f3-4276-8842-37d92f6f55fc
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27a612e0-f7f3-4276-8842-37d92f6f55fc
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
correlation: qa-0d7ce43c-5ddc-4dd6-b54d-6d6d7662068b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d7ce43c-5ddc-4dd6-b54d-6d6d7662068b
Content-Type: application/json

--- request body ---
{"handle":"qa-d75aded61999","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d7ce43c-5ddc-4dd6-b54d-6d6d7662068b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0d7ce43c-5ddc-4dd6-b54d-6d6d7662068b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f93f3a4e-02c6-4a27-918a-90a776b10d0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93f3a4e-02c6-4a27-918a-90a776b10d0f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f93f3a4e-02c6-4a27-918a-90a776b10d0f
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
correlation: qa-f899ca5b-b5d1-4878-886b-53deee6eb52e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f899ca5b-b5d1-4878-886b-53deee6eb52e
Content-Type: application/json

--- request body ---
{"handle":"qa-2cb3897821a1","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f899ca5b-b5d1-4878-886b-53deee6eb52e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f899ca5b-b5d1-4878-886b-53deee6eb52e"}
```
