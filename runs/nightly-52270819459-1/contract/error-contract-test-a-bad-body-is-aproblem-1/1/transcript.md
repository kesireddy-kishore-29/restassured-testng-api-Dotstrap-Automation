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
| 1 | `POST /v1/accounts` | 201 | 476 | `qa-c447be83-fdb7-4f5b-8eec-cbd98fcee981` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-cf515efa-0b63-42a7-8ac7-c0ae4236edc4` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-2e5cd5c9-25f5-459e-bda3-960eff1eb23c` |
| 4 | `POST /v1/conversations` | 201 | 61 | `qa-f4343949-0062-4cd7-8a09-1bd9b5370513` |
| 5 | `POST /v1/auth/token` | 415 | 31 | `qa-705ef468-6cd8-442d-94ba-69c79ab471bf` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-0f93c339-6816-4b48-a7d0-cc8cfe248d85` |
| 7 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-3c437318-62b1-4254-bc88-0a69976a532a` |
| 8 | `POST /v1/auth/token` | 401 | 40 | `qa-79785e4e-6ed2-4454-b61c-4e1c2794871b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-ea028b2d-c954-491c-b296-9725d0503efe` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-52ee86e8-2bac-484d-a69a-6a322a74bf3d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c447be83-fdb7-4f5b-8eec-cbd98fcee981

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c447be83-fdb7-4f5b-8eec-cbd98fcee981
Content-Type: application/json

--- request body ---
{"handle":"qa-ac4c5374f27a","displayName":"QA ac4c5374f27a","password":"****","region":"eu"}

--- response: 201 in 476 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c447be83-fdb7-4f5b-8eec-cbd98fcee981
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-ac4c5374f27a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d126747d-8386-4705-b1f2-d9f9805d83f6","handle":"qa-ac4c5374f27a","displayName":"QA ac4c5374f27a","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.968193933Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cf515efa-0b63-42a7-8ac7-c0ae4236edc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf515efa-0b63-42a7-8ac7-c0ae4236edc4
Content-Type: application/json

--- request body ---
{"handle":"qa-6bd7f291b655","displayName":"QA 6bd7f291b655","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf515efa-0b63-42a7-8ac7-c0ae4236edc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-6bd7f291b655
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae118e4e-4e39-4054-b585-2d15798511e0","handle":"qa-6bd7f291b655","displayName":"QA 6bd7f291b655","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.361893219Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2e5cd5c9-25f5-459e-bda3-960eff1eb23c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e5cd5c9-25f5-459e-bda3-960eff1eb23c
Content-Type: application/json

--- request body ---
{"handle":"qa-ac4c5374f27a","password":"****"}

--- response: 200 in 49 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e5cd5c9-25f5-459e-bda3-960eff1eb23c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d126747d-8386-4705-b1f2-d9f9805d83f6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f4343949-0062-4cd7-8a09-1bd9b5370513

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4343949-0062-4cd7-8a09-1bd9b5370513
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6bd7f291b655","subject":"Error contract","message":"Hi"}

--- response: 201 in 61 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4343949-0062-4cd7-8a09-1bd9b5370513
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
Location: /v1/conversations/cnv_abfb5c92-2c61-4b51-b65a-e9c7a784bcbf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_abfb5c92-2c61-4b51-b65a-e9c7a784bcbf","subject":"Error contract","status":"open","region":"eu","participants":["qa-ac4c5374f27a","qa-6bd7f291b655"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.557501648Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-705ef468-6cd8-442d-94ba-69c79ab471bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-705ef468-6cd8-442d-94ba-69c79ab471bf
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-705ef468-6cd8-442d-94ba-69c79ab471bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-705ef468-6cd8-442d-94ba-69c79ab471bf"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0f93c339-6816-4b48-a7d0-cc8cfe248d85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f93c339-6816-4b48-a7d0-cc8cfe248d85
Content-Type: application/json

--- request body ---
{"handle":"qa-6bd7f291b655","password":"****"}

--- response: 200 in 46 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f93c339-6816-4b48-a7d0-cc8cfe248d85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae118e4e-4e39-4054-b585-2d15798511e0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c437318-62b1-4254-bc88-0a69976a532a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c437318-62b1-4254-bc88-0a69976a532a
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c437318-62b1-4254-bc88-0a69976a532a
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
correlation: qa-79785e4e-6ed2-4454-b61c-4e1c2794871b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79785e4e-6ed2-4454-b61c-4e1c2794871b
Content-Type: application/json

--- request body ---
{"handle":"qa-6bd7f291b655","password":"****"}

--- response: 401 in 40 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79785e4e-6ed2-4454-b61c-4e1c2794871b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-79785e4e-6ed2-4454-b61c-4e1c2794871b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ea028b2d-c954-491c-b296-9725d0503efe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea028b2d-c954-491c-b296-9725d0503efe
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ea028b2d-c954-491c-b296-9725d0503efe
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
correlation: qa-52ee86e8-2bac-484d-a69a-6a322a74bf3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52ee86e8-2bac-484d-a69a-6a322a74bf3d
Content-Type: application/json

--- request body ---
{"handle":"qa-ac4c5374f27a","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52ee86e8-2bac-484d-a69a-6a322a74bf3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-52ee86e8-2bac-484d-a69a-6a322a74bf3d"}
```
