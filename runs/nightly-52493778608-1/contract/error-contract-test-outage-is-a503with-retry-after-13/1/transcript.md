# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-34470915-f0f0-43ed-a277-169e9300559f` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-89c3c2da-66cb-4a5d-955e-55ec69f850a9` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-3caa6044-c98a-4ef7-8552-86ffaf878f7a` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-33bb5261-dd52-4d46-963d-2a36955876b2` |
| 5 | `GET /v1/credits/balance` | 503 | 19 | `qa-518f45ca-a366-4877-a52a-e7e37112eb08` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-314f6293-286e-4c8e-951a-bfe76a04ec87` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-56393a32-f6a1-491e-8e3a-78c2f0bf52b8` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-f1972ae6-f0b7-4fae-bd85-5418e4a79062` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-8a074a1f-f16a-43fd-ade1-904ba1fe223c` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-dc4feced-2569-457e-bb5d-54426f962a45` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34470915-f0f0-43ed-a277-169e9300559f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34470915-f0f0-43ed-a277-169e9300559f
Content-Type: application/json

--- request body ---
{"handle":"qa-794d91645aad","displayName":"QA 794d91645aad","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-34470915-f0f0-43ed-a277-169e9300559f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Location: /v1/accounts/qa-794d91645aad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04011739-9242-4c2d-ae9e-2e2cfa309bd6","handle":"qa-794d91645aad","displayName":"QA 794d91645aad","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.174657383Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-89c3c2da-66cb-4a5d-955e-55ec69f850a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89c3c2da-66cb-4a5d-955e-55ec69f850a9
Content-Type: application/json

--- request body ---
{"handle":"qa-a433f7682290","displayName":"QA a433f7682290","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-89c3c2da-66cb-4a5d-955e-55ec69f850a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Location: /v1/accounts/qa-a433f7682290
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d30d515-3526-4661-a973-683f826c9b44","handle":"qa-a433f7682290","displayName":"QA a433f7682290","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.220126745Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3caa6044-c98a-4ef7-8552-86ffaf878f7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3caa6044-c98a-4ef7-8552-86ffaf878f7a
Content-Type: application/json

--- request body ---
{"handle":"qa-794d91645aad","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3caa6044-c98a-4ef7-8552-86ffaf878f7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04011739-9242-4c2d-ae9e-2e2cfa309bd6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-33bb5261-dd52-4d46-963d-2a36955876b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33bb5261-dd52-4d46-963d-2a36955876b2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a433f7682290","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-33bb5261-dd52-4d46-963d-2a36955876b2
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
Location: /v1/conversations/cnv_b3d9bae0-c98d-46ed-84dd-988bbf24915f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b3d9bae0-c98d-46ed-84dd-988bbf24915f","subject":"Error contract","status":"open","region":"eu","participants":["qa-794d91645aad","qa-a433f7682290"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.298383715Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-518f45ca-a366-4877-a52a-e7e37112eb08

--- request headers ---
Accept: application/json
X-Fault-Key: b6ffe441-fa26-4d28-8a66-f0397ddf6d04
X-Fault: unavailable-once
X-Correlation-Id: qa-518f45ca-a366-4877-a52a-e7e37112eb08
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-518f45ca-a366-4877-a52a-e7e37112eb08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-518f45ca-a366-4877-a52a-e7e37112eb08"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-314f6293-286e-4c8e-951a-bfe76a04ec87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-314f6293-286e-4c8e-951a-bfe76a04ec87
Content-Type: application/json

--- request body ---
{"handle":"qa-a433f7682290","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-314f6293-286e-4c8e-951a-bfe76a04ec87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d30d515-3526-4661-a973-683f826c9b44"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56393a32-f6a1-491e-8e3a-78c2f0bf52b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56393a32-f6a1-491e-8e3a-78c2f0bf52b8
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56393a32-f6a1-491e-8e3a-78c2f0bf52b8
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
correlation: qa-f1972ae6-f0b7-4fae-bd85-5418e4a79062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1972ae6-f0b7-4fae-bd85-5418e4a79062
Content-Type: application/json

--- request body ---
{"handle":"qa-a433f7682290","password":"****"}

--- response: 401 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1972ae6-f0b7-4fae-bd85-5418e4a79062
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1972ae6-f0b7-4fae-bd85-5418e4a79062"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8a074a1f-f16a-43fd-ade1-904ba1fe223c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a074a1f-f16a-43fd-ade1-904ba1fe223c
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8a074a1f-f16a-43fd-ade1-904ba1fe223c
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-dc4feced-2569-457e-bb5d-54426f962a45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc4feced-2569-457e-bb5d-54426f962a45
Content-Type: application/json

--- request body ---
{"handle":"qa-794d91645aad","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc4feced-2569-457e-bb5d-54426f962a45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc4feced-2569-457e-bb5d-54426f962a45"}
```
