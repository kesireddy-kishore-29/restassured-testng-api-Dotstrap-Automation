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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-2dbafc51-1972-4f05-858c-9307b236fcf8` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-aad93054-bfd5-44cf-80d4-a02110fb0589` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-5fdd6890-2d9d-4092-b3b6-e044e18b8493` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-d1c80cda-d509-4cd8-9da0-999beb4d649e` |
| 5 | `POST /v1/credits/purchases` | 415 | 12 | `qa-d8f05d3c-6998-4547-9fc9-efe032da855e` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-8e12dd84-0cb6-4fcc-974a-fc0e61e0386b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-6f59cb6a-3716-46f3-b45e-cb737165d327` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-06e6c2e0-4974-4c82-a1fd-0b285dbad723` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-48dc35a8-784b-475e-b5b6-69c5ebf6ebe1` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-0e6d566e-0e3f-46f1-8093-283591cecf6c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2dbafc51-1972-4f05-858c-9307b236fcf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dbafc51-1972-4f05-858c-9307b236fcf8
Content-Type: application/json

--- request body ---
{"handle":"qa-95e4533319e2","displayName":"QA 95e4533319e2","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dbafc51-1972-4f05-858c-9307b236fcf8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 8
Location: /v1/accounts/qa-95e4533319e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b827629f-a74f-40ea-a391-6b3fa7c3257f","handle":"qa-95e4533319e2","displayName":"QA 95e4533319e2","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.592289183Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-aad93054-bfd5-44cf-80d4-a02110fb0589

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aad93054-bfd5-44cf-80d4-a02110fb0589
Content-Type: application/json

--- request body ---
{"handle":"qa-43c75f49929c","displayName":"QA 43c75f49929c","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-aad93054-bfd5-44cf-80d4-a02110fb0589
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 8
Location: /v1/accounts/qa-43c75f49929c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d672a59d-ca20-42a0-96f7-09a26f00665f","handle":"qa-43c75f49929c","displayName":"QA 43c75f49929c","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.633999342Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5fdd6890-2d9d-4092-b3b6-e044e18b8493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fdd6890-2d9d-4092-b3b6-e044e18b8493
Content-Type: application/json

--- request body ---
{"handle":"qa-95e4533319e2","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fdd6890-2d9d-4092-b3b6-e044e18b8493
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b827629f-a74f-40ea-a391-6b3fa7c3257f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d1c80cda-d509-4cd8-9da0-999beb4d649e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1c80cda-d509-4cd8-9da0-999beb4d649e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-43c75f49929c","subject":"Error contract","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1c80cda-d509-4cd8-9da0-999beb4d649e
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
Location: /v1/conversations/cnv_ddfc22c1-a826-4514-9eaa-cc7008031b19
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ddfc22c1-a826-4514-9eaa-cc7008031b19","subject":"Error contract","status":"open","region":"eu","participants":["qa-95e4533319e2","qa-43c75f49929c"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.720258211Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d8f05d3c-6998-4547-9fc9-efe032da855e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-dda9ef601a4449fe87c24caa43abacbe
X-Correlation-Id: qa-d8f05d3c-6998-4547-9fc9-efe032da855e
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8f05d3c-6998-4547-9fc9-efe032da855e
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-d8f05d3c-6998-4547-9fc9-efe032da855e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8e12dd84-0cb6-4fcc-974a-fc0e61e0386b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e12dd84-0cb6-4fcc-974a-fc0e61e0386b
Content-Type: application/json

--- request body ---
{"handle":"qa-43c75f49929c","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e12dd84-0cb6-4fcc-974a-fc0e61e0386b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d672a59d-ca20-42a0-96f7-09a26f00665f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6f59cb6a-3716-46f3-b45e-cb737165d327

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f59cb6a-3716-46f3-b45e-cb737165d327
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6f59cb6a-3716-46f3-b45e-cb737165d327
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
correlation: qa-06e6c2e0-4974-4c82-a1fd-0b285dbad723

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06e6c2e0-4974-4c82-a1fd-0b285dbad723
Content-Type: application/json

--- request body ---
{"handle":"qa-43c75f49929c","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06e6c2e0-4974-4c82-a1fd-0b285dbad723
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06e6c2e0-4974-4c82-a1fd-0b285dbad723"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48dc35a8-784b-475e-b5b6-69c5ebf6ebe1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48dc35a8-784b-475e-b5b6-69c5ebf6ebe1
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48dc35a8-784b-475e-b5b6-69c5ebf6ebe1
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
correlation: qa-0e6d566e-0e3f-46f1-8093-283591cecf6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e6d566e-0e3f-46f1-8093-283591cecf6c
Content-Type: application/json

--- request body ---
{"handle":"qa-95e4533319e2","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e6d566e-0e3f-46f1-8093-283591cecf6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e6d566e-0e3f-46f1-8093-283591cecf6c"}
```
