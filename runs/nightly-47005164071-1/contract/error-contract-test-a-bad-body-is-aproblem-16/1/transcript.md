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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-ce82f007-f96a-428f-9294-5cad2fe15582` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-11a19899-d500-403c-a662-cf62d6966247` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-225c7874-075e-4bad-b17d-d5c5deec3553` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-7121d734-a928-483c-a02b-8618a1170dd2` |
| 5 | `POST /v1/credits/purchases` | 415 | 8 | `qa-806c3b3c-c378-4c6e-8458-8e2630006eb8` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-cc39a0f0-8759-477e-a86e-7ebf8eac6591` |
| 7 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-4174017c-0fc4-410f-b242-3dfa0abc64b9` |
| 8 | `POST /v1/auth/token` | 401 | 2 | `qa-ab16a936-6c12-4cf1-bf3f-8c9ceffbcbd9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-6e1a931c-6421-4047-8879-01cf41b06a03` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-1dd79fdf-c776-4181-8540-023330a23927` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ce82f007-f96a-428f-9294-5cad2fe15582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce82f007-f96a-428f-9294-5cad2fe15582
Content-Type: application/json

--- request body ---
{"handle":"qa-858ba52ea91e","displayName":"QA 858ba52ea91e","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce82f007-f96a-428f-9294-5cad2fe15582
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
Location: /v1/accounts/qa-858ba52ea91e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d1d74ff7-d17b-4bbb-b1f9-82c5ef764348","handle":"qa-858ba52ea91e","displayName":"QA 858ba52ea91e","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.134137533Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-11a19899-d500-403c-a662-cf62d6966247

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11a19899-d500-403c-a662-cf62d6966247
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2d951bbfd8","displayName":"QA ca2d951bbfd8","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-11a19899-d500-403c-a662-cf62d6966247
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 7
Location: /v1/accounts/qa-ca2d951bbfd8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a3c3348-ef6f-427e-a5e1-0634db239576","handle":"qa-ca2d951bbfd8","displayName":"QA ca2d951bbfd8","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.164031321Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-225c7874-075e-4bad-b17d-d5c5deec3553

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-225c7874-075e-4bad-b17d-d5c5deec3553
Content-Type: application/json

--- request body ---
{"handle":"qa-858ba52ea91e","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-225c7874-075e-4bad-b17d-d5c5deec3553
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1d74ff7-d17b-4bbb-b1f9-82c5ef764348"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7121d734-a928-483c-a02b-8618a1170dd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7121d734-a928-483c-a02b-8618a1170dd2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ca2d951bbfd8","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7121d734-a928-483c-a02b-8618a1170dd2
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
Location: /v1/conversations/cnv_b2e17e4d-3442-48d1-a2fa-ce77b35c229b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b2e17e4d-3442-48d1-a2fa-ce77b35c229b","subject":"Error contract","status":"open","region":"eu","participants":["qa-858ba52ea91e","qa-ca2d951bbfd8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:42.216411950Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-806c3b3c-c378-4c6e-8458-8e2630006eb8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f50bc6a2185a4c4e9a3b3ccbd41d52c7
X-Correlation-Id: qa-806c3b3c-c378-4c6e-8458-8e2630006eb8
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-806c3b3c-c378-4c6e-8458-8e2630006eb8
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-806c3b3c-c378-4c6e-8458-8e2630006eb8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cc39a0f0-8759-477e-a86e-7ebf8eac6591

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc39a0f0-8759-477e-a86e-7ebf8eac6591
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2d951bbfd8","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc39a0f0-8759-477e-a86e-7ebf8eac6591
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a3c3348-ef6f-427e-a5e1-0634db239576"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4174017c-0fc4-410f-b242-3dfa0abc64b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4174017c-0fc4-410f-b242-3dfa0abc64b9
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4174017c-0fc4-410f-b242-3dfa0abc64b9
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
correlation: qa-ab16a936-6c12-4cf1-bf3f-8c9ceffbcbd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab16a936-6c12-4cf1-bf3f-8c9ceffbcbd9
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2d951bbfd8","password":"****"}

--- response: 401 in 2 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab16a936-6c12-4cf1-bf3f-8c9ceffbcbd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ab16a936-6c12-4cf1-bf3f-8c9ceffbcbd9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e1a931c-6421-4047-8879-01cf41b06a03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e1a931c-6421-4047-8879-01cf41b06a03
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e1a931c-6421-4047-8879-01cf41b06a03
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
correlation: qa-1dd79fdf-c776-4181-8540-023330a23927

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dd79fdf-c776-4181-8540-023330a23927
Content-Type: application/json

--- request body ---
{"handle":"qa-858ba52ea91e","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1dd79fdf-c776-4181-8540-023330a23927
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1dd79fdf-c776-4181-8540-023330a23927"}
```
