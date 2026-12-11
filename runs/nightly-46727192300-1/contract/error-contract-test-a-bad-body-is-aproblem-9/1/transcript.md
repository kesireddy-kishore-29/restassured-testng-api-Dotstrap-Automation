# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-c3beb200-787d-4edc-b820-6921366df184` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-28f38ba7-d220-4c87-a3d5-1142770a1231` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-dd143f0f-2da3-4b21-850c-9a24b1012f86` |
| 4 | `POST /v1/conversations` | 201 | 53 | `qa-3531e754-5a23-46fb-b414-31862ce0910a` |
| 5 | `POST /v1/conversations` | 400 | 16 | `qa-bd083348-5703-4944-8792-4c94027075a4` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-f39eaada-9dca-4394-834f-cc4553ff7adb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-100f998e-dde9-448d-929f-56118834132c` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-28b995ea-61af-418a-86c2-5bfded343cf9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-ba78cd44-7844-4094-91b1-f9f4d1e18478` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-2019753c-08cb-493b-b226-30f96bedff07` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c3beb200-787d-4edc-b820-6921366df184

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3beb200-787d-4edc-b820-6921366df184
Content-Type: application/json

--- request body ---
{"handle":"qa-f7324537a763","displayName":"QA f7324537a763","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3beb200-787d-4edc-b820-6921366df184
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Location: /v1/accounts/qa-f7324537a763
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4dfb211f-4c28-4a0c-a591-879784e7d199","handle":"qa-f7324537a763","displayName":"QA f7324537a763","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.537643704Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-28f38ba7-d220-4c87-a3d5-1142770a1231

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28f38ba7-d220-4c87-a3d5-1142770a1231
Content-Type: application/json

--- request body ---
{"handle":"qa-e589aeb69e06","displayName":"QA e589aeb69e06","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-28f38ba7-d220-4c87-a3d5-1142770a1231
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Location: /v1/accounts/qa-e589aeb69e06
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7044b941-a76c-4a84-848e-0db9786f9050","handle":"qa-e589aeb69e06","displayName":"QA e589aeb69e06","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.603726254Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dd143f0f-2da3-4b21-850c-9a24b1012f86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd143f0f-2da3-4b21-850c-9a24b1012f86
Content-Type: application/json

--- request body ---
{"handle":"qa-f7324537a763","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd143f0f-2da3-4b21-850c-9a24b1012f86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4dfb211f-4c28-4a0c-a591-879784e7d199"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3531e754-5a23-46fb-b414-31862ce0910a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3531e754-5a23-46fb-b414-31862ce0910a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e589aeb69e06","subject":"Error contract","message":"Hi"}

--- response: 201 in 53 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3531e754-5a23-46fb-b414-31862ce0910a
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
Location: /v1/conversations/cnv_98fc3ebb-3e8d-47c8-9ef9-49fc48cab76d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_98fc3ebb-3e8d-47c8-9ef9-49fc48cab76d","subject":"Error contract","status":"open","region":"eu","participants":["qa-f7324537a763","qa-e589aeb69e06"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.716214447Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-bd083348-5703-4944-8792-4c94027075a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd083348-5703-4944-8792-4c94027075a4
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd083348-5703-4944-8792-4c94027075a4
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-bd083348-5703-4944-8792-4c94027075a4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f39eaada-9dca-4394-834f-cc4553ff7adb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f39eaada-9dca-4394-834f-cc4553ff7adb
Content-Type: application/json

--- request body ---
{"handle":"qa-e589aeb69e06","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f39eaada-9dca-4394-834f-cc4553ff7adb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7044b941-a76c-4a84-848e-0db9786f9050"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-100f998e-dde9-448d-929f-56118834132c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-100f998e-dde9-448d-929f-56118834132c
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-100f998e-dde9-448d-929f-56118834132c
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
correlation: qa-28b995ea-61af-418a-86c2-5bfded343cf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28b995ea-61af-418a-86c2-5bfded343cf9
Content-Type: application/json

--- request body ---
{"handle":"qa-e589aeb69e06","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28b995ea-61af-418a-86c2-5bfded343cf9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28b995ea-61af-418a-86c2-5bfded343cf9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba78cd44-7844-4094-91b1-f9f4d1e18478

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba78cd44-7844-4094-91b1-f9f4d1e18478
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba78cd44-7844-4094-91b1-f9f4d1e18478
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
correlation: qa-2019753c-08cb-493b-b226-30f96bedff07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2019753c-08cb-493b-b226-30f96bedff07
Content-Type: application/json

--- request body ---
{"handle":"qa-f7324537a763","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2019753c-08cb-493b-b226-30f96bedff07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2019753c-08cb-493b-b226-30f96bedff07"}
```
