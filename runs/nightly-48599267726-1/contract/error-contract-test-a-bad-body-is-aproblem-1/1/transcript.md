# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 80 | `qa-5c8e0db8-39df-4921-9a93-68edaea0cc57` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-e7914fa6-9e31-4c17-b11c-cf5be359412b` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-c53e6c37-94b7-4174-a8ae-472043b21a9d` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-20e32e57-3fe6-4a53-98d4-3e97ca3a4e27` |
| 5 | `POST /v1/auth/token` | 415 | 40 | `qa-dffcf548-72df-4053-8347-da2499ea4dee` |
| 6 | `POST /v1/auth/token` | 200 | 57 | `qa-7f3236fa-174f-4e50-83c4-bd1c7fb052b0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-f5cf8034-2735-4115-8aec-5bffe2c70f2e` |
| 8 | `POST /v1/auth/token` | 401 | 43 | `qa-90c9c301-bf3e-486a-95a3-37ed6acc9ef6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-05d5b56f-7e4f-48e8-aafd-be898e1638ca` |
| 10 | `POST /v1/auth/token` | 401 | 57 | `qa-9884434f-d482-4f29-83e1-a10bf42d436e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5c8e0db8-39df-4921-9a93-68edaea0cc57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c8e0db8-39df-4921-9a93-68edaea0cc57
Content-Type: application/json

--- request body ---
{"handle":"qa-f024ad17afcd","displayName":"QA f024ad17afcd","password":"****","region":"eu"}

--- response: 201 in 80 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c8e0db8-39df-4921-9a93-68edaea0cc57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-f024ad17afcd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a75e6e4a-d55f-43f3-9d6f-6ba3f240c276","handle":"qa-f024ad17afcd","displayName":"QA f024ad17afcd","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.729944389Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e7914fa6-9e31-4c17-b11c-cf5be359412b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7914fa6-9e31-4c17-b11c-cf5be359412b
Content-Type: application/json

--- request body ---
{"handle":"qa-8f4c1dfac939","displayName":"QA 8f4c1dfac939","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7914fa6-9e31-4c17-b11c-cf5be359412b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Location: /v1/accounts/qa-8f4c1dfac939
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81fa8cc7-fb1c-4fbb-b235-c74093f52253","handle":"qa-8f4c1dfac939","displayName":"QA 8f4c1dfac939","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.794705112Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c53e6c37-94b7-4174-a8ae-472043b21a9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c53e6c37-94b7-4174-a8ae-472043b21a9d
Content-Type: application/json

--- request body ---
{"handle":"qa-f024ad17afcd","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c53e6c37-94b7-4174-a8ae-472043b21a9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a75e6e4a-d55f-43f3-9d6f-6ba3f240c276"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-20e32e57-3fe6-4a53-98d4-3e97ca3a4e27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20e32e57-3fe6-4a53-98d4-3e97ca3a4e27
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8f4c1dfac939","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-20e32e57-3fe6-4a53-98d4-3e97ca3a4e27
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
Location: /v1/conversations/cnv_0e261d99-0663-4ef8-9760-2bab4f1969cb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0e261d99-0663-4ef8-9760-2bab4f1969cb","subject":"Error contract","status":"open","region":"eu","participants":["qa-f024ad17afcd","qa-8f4c1dfac939"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.932121771Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-dffcf548-72df-4053-8347-da2499ea4dee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dffcf548-72df-4053-8347-da2499ea4dee
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 40 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dffcf548-72df-4053-8347-da2499ea4dee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-dffcf548-72df-4053-8347-da2499ea4dee"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7f3236fa-174f-4e50-83c4-bd1c7fb052b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f3236fa-174f-4e50-83c4-bd1c7fb052b0
Content-Type: application/json

--- request body ---
{"handle":"qa-8f4c1dfac939","password":"****"}

--- response: 200 in 57 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f3236fa-174f-4e50-83c4-bd1c7fb052b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81fa8cc7-fb1c-4fbb-b235-c74093f52253"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f5cf8034-2735-4115-8aec-5bffe2c70f2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5cf8034-2735-4115-8aec-5bffe2c70f2e
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f5cf8034-2735-4115-8aec-5bffe2c70f2e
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
correlation: qa-90c9c301-bf3e-486a-95a3-37ed6acc9ef6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90c9c301-bf3e-486a-95a3-37ed6acc9ef6
Content-Type: application/json

--- request body ---
{"handle":"qa-8f4c1dfac939","password":"****"}

--- response: 401 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90c9c301-bf3e-486a-95a3-37ed6acc9ef6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-90c9c301-bf3e-486a-95a3-37ed6acc9ef6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05d5b56f-7e4f-48e8-aafd-be898e1638ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05d5b56f-7e4f-48e8-aafd-be898e1638ca
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05d5b56f-7e4f-48e8-aafd-be898e1638ca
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9884434f-d482-4f29-83e1-a10bf42d436e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9884434f-d482-4f29-83e1-a10bf42d436e
Content-Type: application/json

--- request body ---
{"handle":"qa-f024ad17afcd","password":"****"}

--- response: 401 in 57 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9884434f-d482-4f29-83e1-a10bf42d436e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9884434f-d482-4f29-83e1-a10bf42d436e"}
```
