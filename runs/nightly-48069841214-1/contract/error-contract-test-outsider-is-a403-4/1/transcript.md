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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-ce5974d0-1827-4d99-a92e-d87a074ee250` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-4007d85c-dd17-4d3c-a842-76a73dd0b8fc` |
| 3 | `POST /v1/accounts` | 201 | 43 | `qa-0d11ed0f-0b52-45a0-a5e4-21e3d06550d7` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-5b870760-ef6b-43d4-8b65-2feeb0254069` |
| 5 | `POST /v1/conversations` | 201 | 14 | `qa-34eb239a-a0fc-41bb-b0e1-a996ffaa799d` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-40dbf4ab-ffce-4923-b66c-9eb7c3274039` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 21 | `qa-20526ef3-2d87-479d-8531-b5688ce9efcb` |
| 8 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-5a7b6682-a9a4-4655-ba77-da531145ad3e` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-4564c071-7051-4bf3-9931-414bd06b7dfa` |
| 10 | `POST /v1/auth/token` | 200 | 27 | `qa-d2ed7eb9-b8db-4c13-bc6d-87922b32f496` |
| 11 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-82565c79-a83c-41c1-9284-1abcc576e027` |
| 12 | `POST /v1/auth/token` | 401 | 9 | `qa-3f9a55eb-ea70-405d-b61b-bdaf3d3a29db` |
| 13 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1f3a2253-7a68-4f54-ad4e-3930e6c762a7` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-8a361a13-2bba-4c01-8c2f-d9b9d71debb3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ce5974d0-1827-4d99-a92e-d87a074ee250

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce5974d0-1827-4d99-a92e-d87a074ee250
Content-Type: application/json

--- request body ---
{"handle":"qa-d7a44a42355f","displayName":"QA d7a44a42355f","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce5974d0-1827-4d99-a92e-d87a074ee250
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-d7a44a42355f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8fbd137a-385c-41e0-bdc1-eebea7db1677","handle":"qa-d7a44a42355f","displayName":"QA d7a44a42355f","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.296493308Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4007d85c-dd17-4d3c-a842-76a73dd0b8fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4007d85c-dd17-4d3c-a842-76a73dd0b8fc
Content-Type: application/json

--- request body ---
{"handle":"qa-c0d8a9c9bb8a","displayName":"QA c0d8a9c9bb8a","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4007d85c-dd17-4d3c-a842-76a73dd0b8fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Location: /v1/accounts/qa-c0d8a9c9bb8a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_38b0b2d5-6f54-4854-a929-84bbb401ddb0","handle":"qa-c0d8a9c9bb8a","displayName":"QA c0d8a9c9bb8a","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.376959553Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-0d11ed0f-0b52-45a0-a5e4-21e3d06550d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d11ed0f-0b52-45a0-a5e4-21e3d06550d7
Content-Type: application/json

--- request body ---
{"handle":"qa-21b0ca58bff7","displayName":"QA 21b0ca58bff7","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d11ed0f-0b52-45a0-a5e4-21e3d06550d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Location: /v1/accounts/qa-21b0ca58bff7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_295c41ae-50a0-46bb-aaea-9d0831028c5c","handle":"qa-21b0ca58bff7","displayName":"QA 21b0ca58bff7","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.431842429Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5b870760-ef6b-43d4-8b65-2feeb0254069

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b870760-ef6b-43d4-8b65-2feeb0254069
Content-Type: application/json

--- request body ---
{"handle":"qa-d7a44a42355f","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b870760-ef6b-43d4-8b65-2feeb0254069
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8fbd137a-385c-41e0-bdc1-eebea7db1677"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-34eb239a-a0fc-41bb-b0e1-a996ffaa799d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34eb239a-a0fc-41bb-b0e1-a996ffaa799d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c0d8a9c9bb8a","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-34eb239a-a0fc-41bb-b0e1-a996ffaa799d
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
Location: /v1/conversations/cnv_21e73fe6-5ae4-4909-ae2a-22949e8a63f3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_21e73fe6-5ae4-4909-ae2a-22949e8a63f3","subject":"Error contract","status":"open","region":"eu","participants":["qa-d7a44a42355f","qa-c0d8a9c9bb8a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.523075856Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-40dbf4ab-ffce-4923-b66c-9eb7c3274039

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40dbf4ab-ffce-4923-b66c-9eb7c3274039
Content-Type: application/json

--- request body ---
{"handle":"qa-21b0ca58bff7","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-40dbf4ab-ffce-4923-b66c-9eb7c3274039
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_295c41ae-50a0-46bb-aaea-9d0831028c5c"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_21e73fe6-5ae4-4909-ae2a-22949e8a63f3/close
correlation: qa-20526ef3-2d87-479d-8531-b5688ce9efcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20526ef3-2d87-479d-8531-b5688ce9efcb
Content-Type: application/json

--- response: 403 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20526ef3-2d87-479d-8531-b5688ce9efcb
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_21e73fe6-5ae4-4909-ae2a-22949e8a63f3/close","correlationId":"qa-20526ef3-2d87-479d-8531-b5688ce9efcb"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a7b6682-a9a4-4655-ba77-da531145ad3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a7b6682-a9a4-4655-ba77-da531145ad3e
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a7b6682-a9a4-4655-ba77-da531145ad3e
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
correlation: qa-4564c071-7051-4bf3-9931-414bd06b7dfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4564c071-7051-4bf3-9931-414bd06b7dfa
Content-Type: application/json

--- request body ---
{"handle":"qa-21b0ca58bff7","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4564c071-7051-4bf3-9931-414bd06b7dfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4564c071-7051-4bf3-9931-414bd06b7dfa"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d2ed7eb9-b8db-4c13-bc6d-87922b32f496

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2ed7eb9-b8db-4c13-bc6d-87922b32f496
Content-Type: application/json

--- request body ---
{"handle":"qa-c0d8a9c9bb8a","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2ed7eb9-b8db-4c13-bc6d-87922b32f496
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_38b0b2d5-6f54-4854-a929-84bbb401ddb0"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-82565c79-a83c-41c1-9284-1abcc576e027

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82565c79-a83c-41c1-9284-1abcc576e027
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-82565c79-a83c-41c1-9284-1abcc576e027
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
correlation: qa-3f9a55eb-ea70-405d-b61b-bdaf3d3a29db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f9a55eb-ea70-405d-b61b-bdaf3d3a29db
Content-Type: application/json

--- request body ---
{"handle":"qa-c0d8a9c9bb8a","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f9a55eb-ea70-405d-b61b-bdaf3d3a29db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3f9a55eb-ea70-405d-b61b-bdaf3d3a29db"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1f3a2253-7a68-4f54-ad4e-3930e6c762a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f3a2253-7a68-4f54-ad4e-3930e6c762a7
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1f3a2253-7a68-4f54-ad4e-3930e6c762a7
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
correlation: qa-8a361a13-2bba-4c01-8c2f-d9b9d71debb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a361a13-2bba-4c01-8c2f-d9b9d71debb3
Content-Type: application/json

--- request body ---
{"handle":"qa-d7a44a42355f","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a361a13-2bba-4c01-8c2f-d9b9d71debb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a361a13-2bba-4c01-8c2f-d9b9d71debb3"}
```
