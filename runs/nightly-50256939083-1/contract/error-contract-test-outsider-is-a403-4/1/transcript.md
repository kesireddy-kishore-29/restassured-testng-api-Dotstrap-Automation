# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-cfa76df9-154e-4182-8516-f2131cdf3e7e` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-fc2dbe0e-0874-4694-ba13-98d9980ecf07` |
| 3 | `POST /v1/accounts` | 201 | 15 | `qa-44767abb-2629-4573-aab7-7a474945d3c8` |
| 4 | `POST /v1/auth/token` | 200 | 22 | `qa-1d494ef6-9dcc-4c6f-af32-63f201996443` |
| 5 | `POST /v1/conversations` | 201 | 10 | `qa-921c57a0-4195-4a10-bd6b-0413c98c4557` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-92033afe-6ad8-4847-91c7-3d39f513ccb4` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 34 | `qa-2973709b-6fd3-4169-a581-11471234383f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-32b68774-5211-442e-abdb-01c0ec7da953` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-146030d5-7ba0-4349-99c0-f8afda6f1cda` |
| 10 | `POST /v1/auth/token` | 200 | 8 | `qa-bf34993b-eb59-466e-8077-d1d5890fc03c` |
| 11 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-377f9324-5bec-4c85-a6cf-bab970a50fd9` |
| 12 | `POST /v1/auth/token` | 401 | 26 | `qa-91082c95-6039-4cc2-82ae-e2c880837f96` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-ac85ce35-a602-4fae-a00a-6469fbcf9743` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-9e379fe3-7c65-49b8-9d38-5238e7dc832f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cfa76df9-154e-4182-8516-f2131cdf3e7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfa76df9-154e-4182-8516-f2131cdf3e7e
Content-Type: application/json

--- request body ---
{"handle":"qa-07004fd2f797","displayName":"QA 07004fd2f797","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfa76df9-154e-4182-8516-f2131cdf3e7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 9
Location: /v1/accounts/qa-07004fd2f797
X-Served-Region: eu
Content-Length: 181

{"id":"acc_903db94b-8e34-4475-b399-81a7b0e7f920","handle":"qa-07004fd2f797","displayName":"QA 07004fd2f797","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.624913572Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fc2dbe0e-0874-4694-ba13-98d9980ecf07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc2dbe0e-0874-4694-ba13-98d9980ecf07
Content-Type: application/json

--- request body ---
{"handle":"qa-6cd216c59a91","displayName":"QA 6cd216c59a91","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc2dbe0e-0874-4694-ba13-98d9980ecf07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 9
Location: /v1/accounts/qa-6cd216c59a91
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c68fa2c0-8bdd-4bad-bc6d-803052d32d30","handle":"qa-6cd216c59a91","displayName":"QA 6cd216c59a91","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.693788047Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-44767abb-2629-4573-aab7-7a474945d3c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44767abb-2629-4573-aab7-7a474945d3c8
Content-Type: application/json

--- request body ---
{"handle":"qa-3d457f659e43","displayName":"QA 3d457f659e43","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-44767abb-2629-4573-aab7-7a474945d3c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 9
Location: /v1/accounts/qa-3d457f659e43
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e28d1eb7-6b84-4814-99cb-ea233fc22e9b","handle":"qa-3d457f659e43","displayName":"QA 3d457f659e43","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.730071431Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-1d494ef6-9dcc-4c6f-af32-63f201996443

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d494ef6-9dcc-4c6f-af32-63f201996443
Content-Type: application/json

--- request body ---
{"handle":"qa-07004fd2f797","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d494ef6-9dcc-4c6f-af32-63f201996443
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_903db94b-8e34-4475-b399-81a7b0e7f920"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-921c57a0-4195-4a10-bd6b-0413c98c4557

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-921c57a0-4195-4a10-bd6b-0413c98c4557
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6cd216c59a91","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-921c57a0-4195-4a10-bd6b-0413c98c4557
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
Location: /v1/conversations/cnv_b19fff86-a590-489f-a9c1-51c260c20e48
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b19fff86-a590-489f-a9c1-51c260c20e48","subject":"Error contract","status":"open","region":"eu","participants":["qa-07004fd2f797","qa-6cd216c59a91"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.798956051Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-92033afe-6ad8-4847-91c7-3d39f513ccb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92033afe-6ad8-4847-91c7-3d39f513ccb4
Content-Type: application/json

--- request body ---
{"handle":"qa-3d457f659e43","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-92033afe-6ad8-4847-91c7-3d39f513ccb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e28d1eb7-6b84-4814-99cb-ea233fc22e9b"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_b19fff86-a590-489f-a9c1-51c260c20e48/close
correlation: qa-2973709b-6fd3-4169-a581-11471234383f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2973709b-6fd3-4169-a581-11471234383f
Content-Type: application/json

--- response: 403 in 34 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2973709b-6fd3-4169-a581-11471234383f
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_b19fff86-a590-489f-a9c1-51c260c20e48/close","correlationId":"qa-2973709b-6fd3-4169-a581-11471234383f"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-32b68774-5211-442e-abdb-01c0ec7da953

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32b68774-5211-442e-abdb-01c0ec7da953
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-32b68774-5211-442e-abdb-01c0ec7da953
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-146030d5-7ba0-4349-99c0-f8afda6f1cda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-146030d5-7ba0-4349-99c0-f8afda6f1cda
Content-Type: application/json

--- request body ---
{"handle":"qa-3d457f659e43","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-146030d5-7ba0-4349-99c0-f8afda6f1cda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-146030d5-7ba0-4349-99c0-f8afda6f1cda"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-bf34993b-eb59-466e-8077-d1d5890fc03c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf34993b-eb59-466e-8077-d1d5890fc03c
Content-Type: application/json

--- request body ---
{"handle":"qa-6cd216c59a91","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf34993b-eb59-466e-8077-d1d5890fc03c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c68fa2c0-8bdd-4bad-bc6d-803052d32d30"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-377f9324-5bec-4c85-a6cf-bab970a50fd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-377f9324-5bec-4c85-a6cf-bab970a50fd9
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-377f9324-5bec-4c85-a6cf-bab970a50fd9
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-91082c95-6039-4cc2-82ae-e2c880837f96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91082c95-6039-4cc2-82ae-e2c880837f96
Content-Type: application/json

--- request body ---
{"handle":"qa-6cd216c59a91","password":"****"}

--- response: 401 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91082c95-6039-4cc2-82ae-e2c880837f96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91082c95-6039-4cc2-82ae-e2c880837f96"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac85ce35-a602-4fae-a00a-6469fbcf9743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac85ce35-a602-4fae-a00a-6469fbcf9743
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac85ce35-a602-4fae-a00a-6469fbcf9743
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-9e379fe3-7c65-49b8-9d38-5238e7dc832f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e379fe3-7c65-49b8-9d38-5238e7dc832f
Content-Type: application/json

--- request body ---
{"handle":"qa-07004fd2f797","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e379fe3-7c65-49b8-9d38-5238e7dc832f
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e379fe3-7c65-49b8-9d38-5238e7dc832f"}
```
