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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-96c86528-3714-41eb-a910-7d915accbbc7` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-91784d54-a5c7-4b09-bf4c-56cb0cffbd9e` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-6b984578-6447-4b2b-b244-7d2c929193dc` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-b3a613e0-d1dd-47f5-8256-9f2a1c3d10c0` |
| 5 | `POST /v1/auth/token` | 200 | 19 | `qa-69094ee4-6081-44e0-ba28-111d600ff948` |
| 6 | `GET /v1/admin/stats` | 200 | 12 | `qa-fede9b46-ec29-4bff-9d29-624d373084d2` |
| 7 | `POST /v1/auth/token` | 200 | 15 | `qa-2f7fb10f-fa23-492d-8e86-cbbcf1cd7f49` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-6a8303b0-2b3a-4066-a495-f87f279722a5` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-354b0604-3b0d-4c8f-817e-5684f94ddab7` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-fff5b8bb-67f5-4c48-bb9b-e3f201e9336d` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-f3d62c07-b27c-4adf-861a-7d7150ca09c9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-96c86528-3714-41eb-a910-7d915accbbc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c86528-3714-41eb-a910-7d915accbbc7
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b147668887","displayName":"QA d7b147668887","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-96c86528-3714-41eb-a910-7d915accbbc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 6
Location: /v1/accounts/qa-d7b147668887
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60d06260-4ac7-43aa-ab25-352046acc1bd","handle":"qa-d7b147668887","displayName":"QA d7b147668887","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.095753953Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-91784d54-a5c7-4b09-bf4c-56cb0cffbd9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91784d54-a5c7-4b09-bf4c-56cb0cffbd9e
Content-Type: application/json

--- request body ---
{"handle":"qa-8f60ada64d64","displayName":"QA 8f60ada64d64","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-91784d54-a5c7-4b09-bf4c-56cb0cffbd9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 6
Location: /v1/accounts/qa-8f60ada64d64
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3614a84e-56b8-4b05-a0a4-be241c34048e","handle":"qa-8f60ada64d64","displayName":"QA 8f60ada64d64","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.129260502Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6b984578-6447-4b2b-b244-7d2c929193dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b984578-6447-4b2b-b244-7d2c929193dc
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b147668887","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b984578-6447-4b2b-b244-7d2c929193dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60d06260-4ac7-43aa-ab25-352046acc1bd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b3a613e0-d1dd-47f5-8256-9f2a1c3d10c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3a613e0-d1dd-47f5-8256-9f2a1c3d10c0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8f60ada64d64","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3a613e0-d1dd-47f5-8256-9f2a1c3d10c0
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
Location: /v1/conversations/cnv_628b4ecd-5fcd-47a6-9475-09ebc1ece582
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_628b4ecd-5fcd-47a6-9475-09ebc1ece582","subject":"Error contract","status":"open","region":"eu","participants":["qa-d7b147668887","qa-8f60ada64d64"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:21.186318126Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-69094ee4-6081-44e0-ba28-111d600ff948

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69094ee4-6081-44e0-ba28-111d600ff948
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-69094ee4-6081-44e0-ba28-111d600ff948
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd8ab77d-aaa6-4a34-9e4d-bc337988b6ea"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-fede9b46-ec29-4bff-9d29-624d373084d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fede9b46-ec29-4bff-9d29-624d373084d2
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fede9b46-ec29-4bff-9d29-624d373084d2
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

{"accounts":9,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-2f7fb10f-fa23-492d-8e86-cbbcf1cd7f49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f7fb10f-fa23-492d-8e86-cbbcf1cd7f49
Content-Type: application/json

--- request body ---
{"handle":"qa-8f60ada64d64","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f7fb10f-fa23-492d-8e86-cbbcf1cd7f49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3614a84e-56b8-4b05-a0a4-be241c34048e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a8303b0-2b3a-4066-a495-f87f279722a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a8303b0-2b3a-4066-a495-f87f279722a5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a8303b0-2b3a-4066-a495-f87f279722a5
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
correlation: qa-354b0604-3b0d-4c8f-817e-5684f94ddab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-354b0604-3b0d-4c8f-817e-5684f94ddab7
Content-Type: application/json

--- request body ---
{"handle":"qa-8f60ada64d64","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-354b0604-3b0d-4c8f-817e-5684f94ddab7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-354b0604-3b0d-4c8f-817e-5684f94ddab7"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fff5b8bb-67f5-4c48-bb9b-e3f201e9336d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fff5b8bb-67f5-4c48-bb9b-e3f201e9336d
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fff5b8bb-67f5-4c48-bb9b-e3f201e9336d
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
correlation: qa-f3d62c07-b27c-4adf-861a-7d7150ca09c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3d62c07-b27c-4adf-861a-7d7150ca09c9
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b147668887","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3d62c07-b27c-4adf-861a-7d7150ca09c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3d62c07-b27c-4adf-861a-7d7150ca09c9"}
```
