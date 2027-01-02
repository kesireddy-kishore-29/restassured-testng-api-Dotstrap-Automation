# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 592 | `qa-239049e9-7d1b-4328-b0f9-409ac7cae041` |
| 2 | `POST /v1/accounts` | 201 | 64 | `qa-ea1a20e6-7385-4cc5-9884-47c833c5da29` |
| 3 | `POST /v1/accounts` | 201 | 63 | `qa-623bd807-7190-485a-8418-dba737caed21` |
| 4 | `POST /v1/auth/token` | 200 | 23 | `qa-06a167b5-a240-41e8-9f39-6ebf8260329a` |
| 5 | `POST /v1/conversations` | 201 | 52 | `qa-db0db4d7-d9a6-421e-8090-669d9b37c72a` |
| 6 | `POST /v1/auth/token` | 200 | 67 | `qa-525e14f5-1d2c-474a-ad24-f8059b932ec6` |
| 7 | `GET /v1/conversations/{id}` | 403 | 45 | `qa-77536cb4-91ed-47a0-bdd0-8327704e3cab` |
| 8 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-3feb0b1c-13f2-4662-8835-2515f003265a` |
| 9 | `POST /v1/auth/token` | 401 | 24 | `qa-4e929568-c885-4e3f-8548-4b66722504ef` |
| 10 | `POST /v1/auth/token` | 200 | 26 | `qa-e2fd5b9b-d953-4acb-920a-ce39663d8865` |
| 11 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-11b1278a-0ba9-4261-a275-5ca5bf7ca4d5` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-c0e0f75e-399e-421b-b5c6-aa912ddd5d9d` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-1c4991b7-398a-4637-9047-d6e34e71490e` |
| 14 | `POST /v1/auth/token` | 401 | 19 | `qa-db69a346-6ae8-47ba-9447-16d92e789cc7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-239049e9-7d1b-4328-b0f9-409ac7cae041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-239049e9-7d1b-4328-b0f9-409ac7cae041
Content-Type: application/json

--- request body ---
{"handle":"qa-390b4f938c77","displayName":"QA 390b4f938c77","password":"****","region":"eu"}

--- response: 201 in 592 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-239049e9-7d1b-4328-b0f9-409ac7cae041
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-390b4f938c77
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cafb5044-3aef-4912-984b-51c84499cca0","handle":"qa-390b4f938c77","displayName":"QA 390b4f938c77","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.620597845Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ea1a20e6-7385-4cc5-9884-47c833c5da29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea1a20e6-7385-4cc5-9884-47c833c5da29
Content-Type: application/json

--- request body ---
{"handle":"qa-3c0217e1bf79","displayName":"QA 3c0217e1bf79","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea1a20e6-7385-4cc5-9884-47c833c5da29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-3c0217e1bf79
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6b6f142-c251-4614-b93c-a504768e5337","handle":"qa-3c0217e1bf79","displayName":"QA 3c0217e1bf79","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.937377881Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-623bd807-7190-485a-8418-dba737caed21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-623bd807-7190-485a-8418-dba737caed21
Content-Type: application/json

--- request body ---
{"handle":"qa-4a90bd8caa0e","displayName":"QA 4a90bd8caa0e","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-623bd807-7190-485a-8418-dba737caed21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-4a90bd8caa0e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4448e65-20e7-4384-8f54-78254bcd5311","handle":"qa-4a90bd8caa0e","displayName":"QA 4a90bd8caa0e","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.009307130Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-06a167b5-a240-41e8-9f39-6ebf8260329a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06a167b5-a240-41e8-9f39-6ebf8260329a
Content-Type: application/json

--- request body ---
{"handle":"qa-390b4f938c77","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-06a167b5-a240-41e8-9f39-6ebf8260329a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cafb5044-3aef-4912-984b-51c84499cca0"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-db0db4d7-d9a6-421e-8090-669d9b37c72a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db0db4d7-d9a6-421e-8090-669d9b37c72a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3c0217e1bf79","subject":"Error contract","message":"Hi"}

--- response: 201 in 52 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-db0db4d7-d9a6-421e-8090-669d9b37c72a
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
Location: /v1/conversations/cnv_d9d616f8-a6fe-4061-942b-dbc978362da3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d9d616f8-a6fe-4061-942b-dbc978362da3","subject":"Error contract","status":"open","region":"eu","participants":["qa-390b4f938c77","qa-3c0217e1bf79"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.186006127Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-525e14f5-1d2c-474a-ad24-f8059b932ec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-525e14f5-1d2c-474a-ad24-f8059b932ec6
Content-Type: application/json

--- request body ---
{"handle":"qa-4a90bd8caa0e","password":"****"}

--- response: 200 in 67 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-525e14f5-1d2c-474a-ad24-f8059b932ec6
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4448e65-20e7-4384-8f54-78254bcd5311"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_d9d616f8-a6fe-4061-942b-dbc978362da3
correlation: qa-77536cb4-91ed-47a0-bdd0-8327704e3cab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77536cb4-91ed-47a0-bdd0-8327704e3cab
Content-Type: application/json

--- response: 403 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77536cb4-91ed-47a0-bdd0-8327704e3cab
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d9d616f8-a6fe-4061-942b-dbc978362da3","correlationId":"qa-77536cb4-91ed-47a0-bdd0-8327704e3cab"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3feb0b1c-13f2-4662-8835-2515f003265a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3feb0b1c-13f2-4662-8835-2515f003265a
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3feb0b1c-13f2-4662-8835-2515f003265a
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
correlation: qa-4e929568-c885-4e3f-8548-4b66722504ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e929568-c885-4e3f-8548-4b66722504ef
Content-Type: application/json

--- request body ---
{"handle":"qa-4a90bd8caa0e","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e929568-c885-4e3f-8548-4b66722504ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e929568-c885-4e3f-8548-4b66722504ef"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e2fd5b9b-d953-4acb-920a-ce39663d8865

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2fd5b9b-d953-4acb-920a-ce39663d8865
Content-Type: application/json

--- request body ---
{"handle":"qa-3c0217e1bf79","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2fd5b9b-d953-4acb-920a-ce39663d8865
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6b6f142-c251-4614-b93c-a504768e5337"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-11b1278a-0ba9-4261-a275-5ca5bf7ca4d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11b1278a-0ba9-4261-a275-5ca5bf7ca4d5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-11b1278a-0ba9-4261-a275-5ca5bf7ca4d5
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
correlation: qa-c0e0f75e-399e-421b-b5c6-aa912ddd5d9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0e0f75e-399e-421b-b5c6-aa912ddd5d9d
Content-Type: application/json

--- request body ---
{"handle":"qa-3c0217e1bf79","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0e0f75e-399e-421b-b5c6-aa912ddd5d9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0e0f75e-399e-421b-b5c6-aa912ddd5d9d"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1c4991b7-398a-4637-9047-d6e34e71490e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c4991b7-398a-4637-9047-d6e34e71490e
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1c4991b7-398a-4637-9047-d6e34e71490e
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-db69a346-6ae8-47ba-9447-16d92e789cc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db69a346-6ae8-47ba-9447-16d92e789cc7
Content-Type: application/json

--- request body ---
{"handle":"qa-390b4f938c77","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db69a346-6ae8-47ba-9447-16d92e789cc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db69a346-6ae8-47ba-9447-16d92e789cc7"}
```
