# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-153f7404-db14-4f10-a143-06454de4ceda` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-7ff12de0-c764-47dc-bbee-3a271c31e607` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-23513896-4cc2-4c44-82df-27e37fe05ee2` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-1666d313-995e-40da-add3-ed0b8d99c65b` |
| 5 | `POST /v1/auth/token` | 200 | 20 | `qa-4a546d9a-d373-4f6f-a0d2-9b081d77f1cb` |
| 6 | `GET /v1/admin/stats` | 200 | 25 | `qa-0810ea2c-ec6a-48af-b087-d6b6f9e4fb08` |
| 7 | `POST /v1/auth/token` | 200 | 24 | `qa-82a2b32e-7cf3-4b8c-88ec-681eddc1c676` |
| 8 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-65bc3745-26e8-4f6d-998d-7d298af13c1d` |
| 9 | `POST /v1/auth/token` | 401 | 19 | `qa-58439041-7e64-465f-87da-b98a535208b8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-9df215be-feaa-4c01-94ab-54969eeb9b0b` |
| 11 | `POST /v1/auth/token` | 401 | 16 | `qa-09a28a1c-463e-4954-b7ed-a25887284d25` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-153f7404-db14-4f10-a143-06454de4ceda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-153f7404-db14-4f10-a143-06454de4ceda
Content-Type: application/json

--- request body ---
{"handle":"qa-1191da6a55fd","displayName":"QA 1191da6a55fd","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-153f7404-db14-4f10-a143-06454de4ceda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 5
Location: /v1/accounts/qa-1191da6a55fd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2309556e-5156-46e3-a4e8-9c28f6a2e08d","handle":"qa-1191da6a55fd","displayName":"QA 1191da6a55fd","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.100124728Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7ff12de0-c764-47dc-bbee-3a271c31e607

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ff12de0-c764-47dc-bbee-3a271c31e607
Content-Type: application/json

--- request body ---
{"handle":"qa-a5baa01486cb","displayName":"QA a5baa01486cb","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ff12de0-c764-47dc-bbee-3a271c31e607
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 5
Location: /v1/accounts/qa-a5baa01486cb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_386ff1bf-0512-4a03-9420-28bf800c530e","handle":"qa-a5baa01486cb","displayName":"QA a5baa01486cb","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.129849006Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-23513896-4cc2-4c44-82df-27e37fe05ee2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23513896-4cc2-4c44-82df-27e37fe05ee2
Content-Type: application/json

--- request body ---
{"handle":"qa-1191da6a55fd","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-23513896-4cc2-4c44-82df-27e37fe05ee2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2309556e-5156-46e3-a4e8-9c28f6a2e08d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1666d313-995e-40da-add3-ed0b8d99c65b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1666d313-995e-40da-add3-ed0b8d99c65b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a5baa01486cb","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1666d313-995e-40da-add3-ed0b8d99c65b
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
Location: /v1/conversations/cnv_17c918d2-2e04-4401-9fe0-7fde58161a5d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_17c918d2-2e04-4401-9fe0-7fde58161a5d","subject":"Error contract","status":"open","region":"eu","participants":["qa-1191da6a55fd","qa-a5baa01486cb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:42.168991310Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4a546d9a-d373-4f6f-a0d2-9b081d77f1cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a546d9a-d373-4f6f-a0d2-9b081d77f1cb
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a546d9a-d373-4f6f-a0d2-9b081d77f1cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a7df8aa-0053-480c-b583-a3aa287bdd08"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-0810ea2c-ec6a-48af-b087-d6b6f9e4fb08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0810ea2c-ec6a-48af-b087-d6b6f9e4fb08
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-0810ea2c-ec6a-48af-b087-d6b6f9e4fb08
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
Content-Length: 46

{"accounts":7,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-82a2b32e-7cf3-4b8c-88ec-681eddc1c676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82a2b32e-7cf3-4b8c-88ec-681eddc1c676
Content-Type: application/json

--- request body ---
{"handle":"qa-a5baa01486cb","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-82a2b32e-7cf3-4b8c-88ec-681eddc1c676
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_386ff1bf-0512-4a03-9420-28bf800c530e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65bc3745-26e8-4f6d-998d-7d298af13c1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65bc3745-26e8-4f6d-998d-7d298af13c1d
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65bc3745-26e8-4f6d-998d-7d298af13c1d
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-58439041-7e64-465f-87da-b98a535208b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58439041-7e64-465f-87da-b98a535208b8
Content-Type: application/json

--- request body ---
{"handle":"qa-a5baa01486cb","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58439041-7e64-465f-87da-b98a535208b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-58439041-7e64-465f-87da-b98a535208b8"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9df215be-feaa-4c01-94ab-54969eeb9b0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9df215be-feaa-4c01-94ab-54969eeb9b0b
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9df215be-feaa-4c01-94ab-54969eeb9b0b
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-09a28a1c-463e-4954-b7ed-a25887284d25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09a28a1c-463e-4954-b7ed-a25887284d25
Content-Type: application/json

--- request body ---
{"handle":"qa-1191da6a55fd","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09a28a1c-463e-4954-b7ed-a25887284d25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-09a28a1c-463e-4954-b7ed-a25887284d25"}
```
