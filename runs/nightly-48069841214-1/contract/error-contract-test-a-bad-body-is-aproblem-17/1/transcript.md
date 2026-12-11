# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-d5043e0c-6f86-40e7-b4d8-58008b158e5e` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-f312a2e6-664e-4182-85f9-cf65d9bbcdc8` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-1001cfe4-1d3f-4add-a3ae-26fa999e6ab4` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-43672934-3673-44fb-89e6-3ac2bca26087` |
| 5 | `POST /v1/credits/purchases` | 422 | 10 | `qa-1a5c9da3-5094-4ee2-8f05-ef5ca22a7b63` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-7bbf1f17-6c6c-41c1-8dca-b8cd860276b9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-67c76324-aee2-47de-b50b-214dbe378e22` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-ca38868d-9541-4f80-9361-adbd506f0e17` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-2d066bbd-d4c2-4040-b5a2-5dbe70fce627` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-2389b40a-8c14-4693-97d3-a7e069cc2f44` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5043e0c-6f86-40e7-b4d8-58008b158e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5043e0c-6f86-40e7-b4d8-58008b158e5e
Content-Type: application/json

--- request body ---
{"handle":"qa-236f6021e4b2","displayName":"QA 236f6021e4b2","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5043e0c-6f86-40e7-b4d8-58008b158e5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Location: /v1/accounts/qa-236f6021e4b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68118b8b-8037-47a8-a311-4a473990ddb5","handle":"qa-236f6021e4b2","displayName":"QA 236f6021e4b2","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.807578662Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f312a2e6-664e-4182-85f9-cf65d9bbcdc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f312a2e6-664e-4182-85f9-cf65d9bbcdc8
Content-Type: application/json

--- request body ---
{"handle":"qa-d9afd33ae155","displayName":"QA d9afd33ae155","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f312a2e6-664e-4182-85f9-cf65d9bbcdc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Location: /v1/accounts/qa-d9afd33ae155
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d49dea38-56c2-4730-84e3-afcbe427aea1","handle":"qa-d9afd33ae155","displayName":"QA d9afd33ae155","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.868516177Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1001cfe4-1d3f-4add-a3ae-26fa999e6ab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1001cfe4-1d3f-4add-a3ae-26fa999e6ab4
Content-Type: application/json

--- request body ---
{"handle":"qa-236f6021e4b2","password":"****"}

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1001cfe4-1d3f-4add-a3ae-26fa999e6ab4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68118b8b-8037-47a8-a311-4a473990ddb5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-43672934-3673-44fb-89e6-3ac2bca26087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43672934-3673-44fb-89e6-3ac2bca26087
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d9afd33ae155","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-43672934-3673-44fb-89e6-3ac2bca26087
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
Location: /v1/conversations/cnv_79bfa40a-4476-40bf-af7f-804f8374ed23
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_79bfa40a-4476-40bf-af7f-804f8374ed23","subject":"Error contract","status":"open","region":"eu","participants":["qa-236f6021e4b2","qa-d9afd33ae155"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.911629581Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1a5c9da3-5094-4ee2-8f05-ef5ca22a7b63

--- request headers ---
Accept: application/json
Idempotency-Key: qa-eca2035d455a4ef28c427777633720f6
X-Correlation-Id: qa-1a5c9da3-5094-4ee2-8f05-ef5ca22a7b63
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a5c9da3-5094-4ee2-8f05-ef5ca22a7b63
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-1a5c9da3-5094-4ee2-8f05-ef5ca22a7b63","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7bbf1f17-6c6c-41c1-8dca-b8cd860276b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bbf1f17-6c6c-41c1-8dca-b8cd860276b9
Content-Type: application/json

--- request body ---
{"handle":"qa-d9afd33ae155","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bbf1f17-6c6c-41c1-8dca-b8cd860276b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d49dea38-56c2-4730-84e3-afcbe427aea1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67c76324-aee2-47de-b50b-214dbe378e22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67c76324-aee2-47de-b50b-214dbe378e22
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-67c76324-aee2-47de-b50b-214dbe378e22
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
correlation: qa-ca38868d-9541-4f80-9361-adbd506f0e17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca38868d-9541-4f80-9361-adbd506f0e17
Content-Type: application/json

--- request body ---
{"handle":"qa-d9afd33ae155","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca38868d-9541-4f80-9361-adbd506f0e17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ca38868d-9541-4f80-9361-adbd506f0e17"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2d066bbd-d4c2-4040-b5a2-5dbe70fce627

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d066bbd-d4c2-4040-b5a2-5dbe70fce627
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2d066bbd-d4c2-4040-b5a2-5dbe70fce627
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
correlation: qa-2389b40a-8c14-4693-97d3-a7e069cc2f44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2389b40a-8c14-4693-97d3-a7e069cc2f44
Content-Type: application/json

--- request body ---
{"handle":"qa-236f6021e4b2","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2389b40a-8c14-4693-97d3-a7e069cc2f44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2389b40a-8c14-4693-97d3-a7e069cc2f44"}
```
