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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-84c04fc7-6f6e-44b5-81b1-1d7c3e7f9761` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-6df7d3a2-3e00-4017-ab32-75cd31e080ea` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-6faf42f8-1ed2-4658-8e6f-828ee69c43da` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-eb89eeaf-7fff-4a35-9c3e-c67fdbead86c` |
| 5 | `POST /v1/auth/token` | 415 | 70 | `qa-2c39db4c-3a72-4e08-929d-62431c536d43` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-8e7fcd5b-6076-4cd2-98b6-e42fad47843b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c792521a-c9d0-4418-bbf4-28cff08bf7c6` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-bcf7fa59-4bfc-468f-badd-2b51f6f1f209` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-0317847b-3b21-4884-93df-8d61d625344a` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-e03b9807-5f49-4584-9e25-29554f0ecf47` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-84c04fc7-6f6e-44b5-81b1-1d7c3e7f9761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84c04fc7-6f6e-44b5-81b1-1d7c3e7f9761
Content-Type: application/json

--- request body ---
{"handle":"qa-947e4f8197ff","displayName":"QA 947e4f8197ff","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-84c04fc7-6f6e-44b5-81b1-1d7c3e7f9761
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-947e4f8197ff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_74485996-cad3-446c-87a3-b2ec2928dc4f","handle":"qa-947e4f8197ff","displayName":"QA 947e4f8197ff","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.914999516Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6df7d3a2-3e00-4017-ab32-75cd31e080ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6df7d3a2-3e00-4017-ab32-75cd31e080ea
Content-Type: application/json

--- request body ---
{"handle":"qa-fa75e2966133","displayName":"QA fa75e2966133","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6df7d3a2-3e00-4017-ab32-75cd31e080ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Location: /v1/accounts/qa-fa75e2966133
X-Served-Region: eu
Content-Length: 181

{"id":"acc_178388ab-6808-46e4-8ee1-7603952f5c95","handle":"qa-fa75e2966133","displayName":"QA fa75e2966133","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.961817257Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6faf42f8-1ed2-4658-8e6f-828ee69c43da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6faf42f8-1ed2-4658-8e6f-828ee69c43da
Content-Type: application/json

--- request body ---
{"handle":"qa-947e4f8197ff","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6faf42f8-1ed2-4658-8e6f-828ee69c43da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_74485996-cad3-446c-87a3-b2ec2928dc4f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-eb89eeaf-7fff-4a35-9c3e-c67fdbead86c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb89eeaf-7fff-4a35-9c3e-c67fdbead86c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fa75e2966133","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb89eeaf-7fff-4a35-9c3e-c67fdbead86c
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
Location: /v1/conversations/cnv_e35d3e50-43aa-4e91-b562-73aa59915a48
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e35d3e50-43aa-4e91-b562-73aa59915a48","subject":"Error contract","status":"open","region":"eu","participants":["qa-947e4f8197ff","qa-fa75e2966133"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.060270466Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2c39db4c-3a72-4e08-929d-62431c536d43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c39db4c-3a72-4e08-929d-62431c536d43
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 70 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c39db4c-3a72-4e08-929d-62431c536d43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 10
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-2c39db4c-3a72-4e08-929d-62431c536d43"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8e7fcd5b-6076-4cd2-98b6-e42fad47843b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e7fcd5b-6076-4cd2-98b6-e42fad47843b
Content-Type: application/json

--- request body ---
{"handle":"qa-fa75e2966133","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e7fcd5b-6076-4cd2-98b6-e42fad47843b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_178388ab-6808-46e4-8ee1-7603952f5c95"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c792521a-c9d0-4418-bbf4-28cff08bf7c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c792521a-c9d0-4418-bbf4-28cff08bf7c6
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c792521a-c9d0-4418-bbf4-28cff08bf7c6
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
correlation: qa-bcf7fa59-4bfc-468f-badd-2b51f6f1f209

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf7fa59-4bfc-468f-badd-2b51f6f1f209
Content-Type: application/json

--- request body ---
{"handle":"qa-fa75e2966133","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcf7fa59-4bfc-468f-badd-2b51f6f1f209
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcf7fa59-4bfc-468f-badd-2b51f6f1f209"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0317847b-3b21-4884-93df-8d61d625344a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0317847b-3b21-4884-93df-8d61d625344a
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0317847b-3b21-4884-93df-8d61d625344a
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
correlation: qa-e03b9807-5f49-4584-9e25-29554f0ecf47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e03b9807-5f49-4584-9e25-29554f0ecf47
Content-Type: application/json

--- request body ---
{"handle":"qa-947e4f8197ff","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e03b9807-5f49-4584-9e25-29554f0ecf47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e03b9807-5f49-4584-9e25-29554f0ecf47"}
```
