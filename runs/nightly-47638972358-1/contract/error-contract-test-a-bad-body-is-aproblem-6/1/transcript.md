# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-e468ff9c-8ed9-449b-961a-d584103dd531` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-baa4c40d-0a97-4c3c-b39f-d42bfaf5df3b` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-033a4330-9426-4473-9a58-83349c2b646e` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-a7922e11-97a4-4175-ab89-cb9c45c0a099` |
| 5 | `PATCH /v1/accounts/me` | 400 | 20 | `qa-8ed0dc7a-2c1f-4629-8e44-abfb1659e14d` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-bf7d5d86-c18e-4f20-9ed8-effe7cbd6ca0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-af56bfd5-56a6-4b5e-a9af-bac6769563a0` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-9b35b1bd-4f81-491e-a4cf-5ca8a276a8d0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-9d1b2988-569b-4a13-9834-3d325df12b46` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-49cfd3f9-429d-4b3d-b296-98e0b4641c2e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e468ff9c-8ed9-449b-961a-d584103dd531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e468ff9c-8ed9-449b-961a-d584103dd531
Content-Type: application/json

--- request body ---
{"handle":"qa-60ddf4f8142b","displayName":"QA 60ddf4f8142b","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-e468ff9c-8ed9-449b-961a-d584103dd531
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Location: /v1/accounts/qa-60ddf4f8142b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9a1b768-5003-4da7-9980-bb5aa85c3661","handle":"qa-60ddf4f8142b","displayName":"QA 60ddf4f8142b","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.391041408Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-baa4c40d-0a97-4c3c-b39f-d42bfaf5df3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baa4c40d-0a97-4c3c-b39f-d42bfaf5df3b
Content-Type: application/json

--- request body ---
{"handle":"qa-5e5e58add7f8","displayName":"QA 5e5e58add7f8","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-baa4c40d-0a97-4c3c-b39f-d42bfaf5df3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Location: /v1/accounts/qa-5e5e58add7f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_24f6c7c3-acd6-48a8-94cb-ad5900dfba10","handle":"qa-5e5e58add7f8","displayName":"QA 5e5e58add7f8","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.430664614Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-033a4330-9426-4473-9a58-83349c2b646e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-033a4330-9426-4473-9a58-83349c2b646e
Content-Type: application/json

--- request body ---
{"handle":"qa-60ddf4f8142b","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-033a4330-9426-4473-9a58-83349c2b646e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9a1b768-5003-4da7-9980-bb5aa85c3661"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a7922e11-97a4-4175-ab89-cb9c45c0a099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7922e11-97a4-4175-ab89-cb9c45c0a099
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5e5e58add7f8","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7922e11-97a4-4175-ab89-cb9c45c0a099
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
Location: /v1/conversations/cnv_c7c8c76b-a94a-4cf0-aa59-aa370540f049
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c7c8c76b-a94a-4cf0-aa59-aa370540f049","subject":"Error contract","status":"open","region":"eu","participants":["qa-60ddf4f8142b","qa-5e5e58add7f8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.503804138Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-8ed0dc7a-2c1f-4629-8e44-abfb1659e14d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ed0dc7a-2c1f-4629-8e44-abfb1659e14d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ed0dc7a-2c1f-4629-8e44-abfb1659e14d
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-8ed0dc7a-2c1f-4629-8e44-abfb1659e14d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf7d5d86-c18e-4f20-9ed8-effe7cbd6ca0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf7d5d86-c18e-4f20-9ed8-effe7cbd6ca0
Content-Type: application/json

--- request body ---
{"handle":"qa-5e5e58add7f8","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf7d5d86-c18e-4f20-9ed8-effe7cbd6ca0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_24f6c7c3-acd6-48a8-94cb-ad5900dfba10"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af56bfd5-56a6-4b5e-a9af-bac6769563a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af56bfd5-56a6-4b5e-a9af-bac6769563a0
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af56bfd5-56a6-4b5e-a9af-bac6769563a0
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
correlation: qa-9b35b1bd-4f81-491e-a4cf-5ca8a276a8d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b35b1bd-4f81-491e-a4cf-5ca8a276a8d0
Content-Type: application/json

--- request body ---
{"handle":"qa-5e5e58add7f8","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b35b1bd-4f81-491e-a4cf-5ca8a276a8d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b35b1bd-4f81-491e-a4cf-5ca8a276a8d0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9d1b2988-569b-4a13-9834-3d325df12b46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d1b2988-569b-4a13-9834-3d325df12b46
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9d1b2988-569b-4a13-9834-3d325df12b46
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
correlation: qa-49cfd3f9-429d-4b3d-b296-98e0b4641c2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49cfd3f9-429d-4b3d-b296-98e0b4641c2e
Content-Type: application/json

--- request body ---
{"handle":"qa-60ddf4f8142b","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49cfd3f9-429d-4b3d-b296-98e0b4641c2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-49cfd3f9-429d-4b3d-b296-98e0b4641c2e"}
```
