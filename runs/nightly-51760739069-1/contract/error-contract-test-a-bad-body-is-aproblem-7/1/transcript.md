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
| 1 | `POST /v1/accounts` | 201 | 58 | `qa-9faaf510-ef20-46c5-8d56-3b265a11cab7` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-6ed11290-d71e-490c-b818-6b864c25d570` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-3ecb8d8b-f01e-4eee-9167-9bfcc9df2603` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-63ca8413-f217-4ab6-81de-a774dce3a568` |
| 5 | `PATCH /v1/accounts/me` | 415 | 104 | `qa-e8f756e4-0d24-4a18-b360-5a3a8720cbf9` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-66cb5c7d-0739-4507-b64f-b6c6a1be751e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-abcf5f2b-7095-485c-bb80-49ec3d92d5ec` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-b5717a4b-46d1-49de-a26b-9f0b82d5c9a7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-7586832c-980d-46d7-9ee8-048bff53f721` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-e3624406-35fb-4720-899c-c391e128414d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9faaf510-ef20-46c5-8d56-3b265a11cab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9faaf510-ef20-46c5-8d56-3b265a11cab7
Content-Type: application/json

--- request body ---
{"handle":"qa-40f25c121400","displayName":"QA 40f25c121400","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9faaf510-ef20-46c5-8d56-3b265a11cab7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Location: /v1/accounts/qa-40f25c121400
X-Served-Region: eu
Content-Length: 181

{"id":"acc_27ea7b2b-3ac6-497a-a3b8-e2b6c8ee9086","handle":"qa-40f25c121400","displayName":"QA 40f25c121400","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.522450512Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6ed11290-d71e-490c-b818-6b864c25d570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ed11290-d71e-490c-b818-6b864c25d570
Content-Type: application/json

--- request body ---
{"handle":"qa-533ed33fa170","displayName":"QA 533ed33fa170","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ed11290-d71e-490c-b818-6b864c25d570
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Location: /v1/accounts/qa-533ed33fa170
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4c9c26f-d034-44ba-8dd1-45e3f04fdd54","handle":"qa-533ed33fa170","displayName":"QA 533ed33fa170","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.619577066Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3ecb8d8b-f01e-4eee-9167-9bfcc9df2603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ecb8d8b-f01e-4eee-9167-9bfcc9df2603
Content-Type: application/json

--- request body ---
{"handle":"qa-40f25c121400","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ecb8d8b-f01e-4eee-9167-9bfcc9df2603
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27ea7b2b-3ac6-497a-a3b8-e2b6c8ee9086"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-63ca8413-f217-4ab6-81de-a774dce3a568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63ca8413-f217-4ab6-81de-a774dce3a568
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-533ed33fa170","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-63ca8413-f217-4ab6-81de-a774dce3a568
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
Location: /v1/conversations/cnv_af5efca4-5027-4604-81fd-52355279574e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_af5efca4-5027-4604-81fd-52355279574e","subject":"Error contract","status":"open","region":"eu","participants":["qa-40f25c121400","qa-533ed33fa170"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.719699563Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-e8f756e4-0d24-4a18-b360-5a3a8720cbf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8f756e4-0d24-4a18-b360-5a3a8720cbf9
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 104 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8f756e4-0d24-4a18-b360-5a3a8720cbf9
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-e8f756e4-0d24-4a18-b360-5a3a8720cbf9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-66cb5c7d-0739-4507-b64f-b6c6a1be751e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66cb5c7d-0739-4507-b64f-b6c6a1be751e
Content-Type: application/json

--- request body ---
{"handle":"qa-533ed33fa170","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-66cb5c7d-0739-4507-b64f-b6c6a1be751e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4c9c26f-d034-44ba-8dd1-45e3f04fdd54"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-abcf5f2b-7095-485c-bb80-49ec3d92d5ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abcf5f2b-7095-485c-bb80-49ec3d92d5ec
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-abcf5f2b-7095-485c-bb80-49ec3d92d5ec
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
correlation: qa-b5717a4b-46d1-49de-a26b-9f0b82d5c9a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5717a4b-46d1-49de-a26b-9f0b82d5c9a7
Content-Type: application/json

--- request body ---
{"handle":"qa-533ed33fa170","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5717a4b-46d1-49de-a26b-9f0b82d5c9a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5717a4b-46d1-49de-a26b-9f0b82d5c9a7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7586832c-980d-46d7-9ee8-048bff53f721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7586832c-980d-46d7-9ee8-048bff53f721
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7586832c-980d-46d7-9ee8-048bff53f721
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
correlation: qa-e3624406-35fb-4720-899c-c391e128414d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3624406-35fb-4720-899c-c391e128414d
Content-Type: application/json

--- request body ---
{"handle":"qa-40f25c121400","password":"****"}

--- response: 401 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3624406-35fb-4720-899c-c391e128414d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e3624406-35fb-4720-899c-c391e128414d"}
```
