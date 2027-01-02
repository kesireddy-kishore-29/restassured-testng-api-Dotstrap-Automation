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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-b5970703-4b8e-4b58-99ff-ad5c68914291` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-7c1be8a0-f679-48c7-a4b1-1e64db8be2c2` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-1245fdf5-4d96-4428-929c-eab0377f40a7` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-d8b3015f-104c-4c88-87f8-cc88b8568418` |
| 5 | `PATCH /v1/accounts/me` | 415 | 26 | `qa-93f646c9-e683-4fb4-b460-75e2640133ab` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-a008ff22-7486-408f-bbeb-f002753652ce` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-0b25a391-35f7-41d3-89a1-68be097a7101` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-19050d18-f71c-4224-894e-8a0cb81169b3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-a9832d28-5a1f-458f-b94d-cc16bc603691` |
| 10 | `POST /v1/auth/token` | 401 | 59 | `qa-d0ae7c6b-f1d8-4739-a247-301b149beea6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5970703-4b8e-4b58-99ff-ad5c68914291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5970703-4b8e-4b58-99ff-ad5c68914291
Content-Type: application/json

--- request body ---
{"handle":"qa-bcd90db4acce","displayName":"QA bcd90db4acce","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5970703-4b8e-4b58-99ff-ad5c68914291
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Location: /v1/accounts/qa-bcd90db4acce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_950fdc8d-ca3d-4518-ba7f-5f5f56c848fb","handle":"qa-bcd90db4acce","displayName":"QA bcd90db4acce","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.772600436Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7c1be8a0-f679-48c7-a4b1-1e64db8be2c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c1be8a0-f679-48c7-a4b1-1e64db8be2c2
Content-Type: application/json

--- request body ---
{"handle":"qa-fb15a0ee3dca","displayName":"QA fb15a0ee3dca","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c1be8a0-f679-48c7-a4b1-1e64db8be2c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Location: /v1/accounts/qa-fb15a0ee3dca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e08b94aa-47ed-475e-b8d3-cda286be801c","handle":"qa-fb15a0ee3dca","displayName":"QA fb15a0ee3dca","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.851027444Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1245fdf5-4d96-4428-929c-eab0377f40a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1245fdf5-4d96-4428-929c-eab0377f40a7
Content-Type: application/json

--- request body ---
{"handle":"qa-bcd90db4acce","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-1245fdf5-4d96-4428-929c-eab0377f40a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_950fdc8d-ca3d-4518-ba7f-5f5f56c848fb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d8b3015f-104c-4c88-87f8-cc88b8568418

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8b3015f-104c-4c88-87f8-cc88b8568418
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fb15a0ee3dca","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8b3015f-104c-4c88-87f8-cc88b8568418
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
Location: /v1/conversations/cnv_fe9a375c-c46b-4126-8ac8-dc1ac56f1fc0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fe9a375c-c46b-4126-8ac8-dc1ac56f1fc0","subject":"Error contract","status":"open","region":"eu","participants":["qa-bcd90db4acce","qa-fb15a0ee3dca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:54.912493959Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-93f646c9-e683-4fb4-b460-75e2640133ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93f646c9-e683-4fb4-b460-75e2640133ab
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93f646c9-e683-4fb4-b460-75e2640133ab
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-93f646c9-e683-4fb4-b460-75e2640133ab"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a008ff22-7486-408f-bbeb-f002753652ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a008ff22-7486-408f-bbeb-f002753652ce
Content-Type: application/json

--- request body ---
{"handle":"qa-fb15a0ee3dca","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a008ff22-7486-408f-bbeb-f002753652ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e08b94aa-47ed-475e-b8d3-cda286be801c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b25a391-35f7-41d3-89a1-68be097a7101

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b25a391-35f7-41d3-89a1-68be097a7101
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b25a391-35f7-41d3-89a1-68be097a7101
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
correlation: qa-19050d18-f71c-4224-894e-8a0cb81169b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19050d18-f71c-4224-894e-8a0cb81169b3
Content-Type: application/json

--- request body ---
{"handle":"qa-fb15a0ee3dca","password":"****"}

--- response: 401 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19050d18-f71c-4224-894e-8a0cb81169b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19050d18-f71c-4224-894e-8a0cb81169b3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a9832d28-5a1f-458f-b94d-cc16bc603691

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9832d28-5a1f-458f-b94d-cc16bc603691
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a9832d28-5a1f-458f-b94d-cc16bc603691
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
correlation: qa-d0ae7c6b-f1d8-4739-a247-301b149beea6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0ae7c6b-f1d8-4739-a247-301b149beea6
Content-Type: application/json

--- request body ---
{"handle":"qa-bcd90db4acce","password":"****"}

--- response: 401 in 59 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0ae7c6b-f1d8-4739-a247-301b149beea6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0ae7c6b-f1d8-4739-a247-301b149beea6"}
```
