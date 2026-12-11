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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-53c38847-3284-48bd-9832-c24aa9ffb153` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-9ac95b59-295b-4bf9-afe4-9498fa7feced` |
| 3 | `POST /v1/accounts` | 201 | 35 | `qa-7db58cd4-0533-409a-b3b0-83a922582f98` |
| 4 | `POST /v1/auth/token` | 200 | 44 | `qa-5aedbf89-a83e-494f-a522-439996b6c23a` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-f34711e5-2289-4030-9114-d8d52773371a` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-528b4bf2-9fd4-4cc3-80af-1d0a61730666` |
| 7 | `GET /v1/conversations/{id}` | 403 | 22 | `qa-2dbe0845-ca36-4c36-8545-6be639816206` |
| 8 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-20fdfd5a-7b32-4eeb-8505-729672665e5c` |
| 9 | `POST /v1/auth/token` | 401 | 25 | `qa-6db4d6be-264e-4af0-8319-e24aa2a42263` |
| 10 | `POST /v1/auth/token` | 200 | 32 | `qa-39a06c0f-a8ce-401c-9fa7-e1a5198d80a7` |
| 11 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-18c41778-80f0-41c4-8fae-8dd8710a911b` |
| 12 | `POST /v1/auth/token` | 401 | 34 | `qa-a9b05f89-52d0-4578-8b02-cbbeac47cdf9` |
| 13 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-2fddb1d3-0f8b-4854-9bf0-b643b3e059bf` |
| 14 | `POST /v1/auth/token` | 401 | 28 | `qa-e7b354e7-1877-4bf9-8a09-d8d121cff342` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-53c38847-3284-48bd-9832-c24aa9ffb153

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53c38847-3284-48bd-9832-c24aa9ffb153
Content-Type: application/json

--- request body ---
{"handle":"qa-c9ec340c0d59","displayName":"QA c9ec340c0d59","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-53c38847-3284-48bd-9832-c24aa9ffb153
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-c9ec340c0d59
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f575b0e0-7c85-45dd-9a14-fe892e48cc35","handle":"qa-c9ec340c0d59","displayName":"QA c9ec340c0d59","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.768285822Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9ac95b59-295b-4bf9-afe4-9498fa7feced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ac95b59-295b-4bf9-afe4-9498fa7feced
Content-Type: application/json

--- request body ---
{"handle":"qa-d635f37ae3da","displayName":"QA d635f37ae3da","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ac95b59-295b-4bf9-afe4-9498fa7feced
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Location: /v1/accounts/qa-d635f37ae3da
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7b6b0181-55ec-4b71-b666-c7af8721d81d","handle":"qa-d635f37ae3da","displayName":"QA d635f37ae3da","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.827962627Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-7db58cd4-0533-409a-b3b0-83a922582f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7db58cd4-0533-409a-b3b0-83a922582f98
Content-Type: application/json

--- request body ---
{"handle":"qa-b4a53d65c54a","displayName":"QA b4a53d65c54a","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7db58cd4-0533-409a-b3b0-83a922582f98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Location: /v1/accounts/qa-b4a53d65c54a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2d0e4a79-6718-456c-87f2-d90b53293161","handle":"qa-b4a53d65c54a","displayName":"QA b4a53d65c54a","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.863470516Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5aedbf89-a83e-494f-a522-439996b6c23a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5aedbf89-a83e-494f-a522-439996b6c23a
Content-Type: application/json

--- request body ---
{"handle":"qa-c9ec340c0d59","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5aedbf89-a83e-494f-a522-439996b6c23a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f575b0e0-7c85-45dd-9a14-fe892e48cc35"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f34711e5-2289-4030-9114-d8d52773371a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f34711e5-2289-4030-9114-d8d52773371a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d635f37ae3da","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f34711e5-2289-4030-9114-d8d52773371a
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
Location: /v1/conversations/cnv_acc92f38-cb99-41a5-896b-8c5ecbf7d98a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_acc92f38-cb99-41a5-896b-8c5ecbf7d98a","subject":"Error contract","status":"open","region":"eu","participants":["qa-c9ec340c0d59","qa-d635f37ae3da"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.959843974Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-528b4bf2-9fd4-4cc3-80af-1d0a61730666

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-528b4bf2-9fd4-4cc3-80af-1d0a61730666
Content-Type: application/json

--- request body ---
{"handle":"qa-b4a53d65c54a","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-528b4bf2-9fd4-4cc3-80af-1d0a61730666
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2d0e4a79-6718-456c-87f2-d90b53293161"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_acc92f38-cb99-41a5-896b-8c5ecbf7d98a
correlation: qa-2dbe0845-ca36-4c36-8545-6be639816206

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dbe0845-ca36-4c36-8545-6be639816206
Content-Type: application/json

--- response: 403 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2dbe0845-ca36-4c36-8545-6be639816206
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_acc92f38-cb99-41a5-896b-8c5ecbf7d98a","correlationId":"qa-2dbe0845-ca36-4c36-8545-6be639816206"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20fdfd5a-7b32-4eeb-8505-729672665e5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20fdfd5a-7b32-4eeb-8505-729672665e5c
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20fdfd5a-7b32-4eeb-8505-729672665e5c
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
correlation: qa-6db4d6be-264e-4af0-8319-e24aa2a42263

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6db4d6be-264e-4af0-8319-e24aa2a42263
Content-Type: application/json

--- request body ---
{"handle":"qa-b4a53d65c54a","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6db4d6be-264e-4af0-8319-e24aa2a42263
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6db4d6be-264e-4af0-8319-e24aa2a42263"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-39a06c0f-a8ce-401c-9fa7-e1a5198d80a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39a06c0f-a8ce-401c-9fa7-e1a5198d80a7
Content-Type: application/json

--- request body ---
{"handle":"qa-d635f37ae3da","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-39a06c0f-a8ce-401c-9fa7-e1a5198d80a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b6b0181-55ec-4b71-b666-c7af8721d81d"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-18c41778-80f0-41c4-8fae-8dd8710a911b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18c41778-80f0-41c4-8fae-8dd8710a911b
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-18c41778-80f0-41c4-8fae-8dd8710a911b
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
correlation: qa-a9b05f89-52d0-4578-8b02-cbbeac47cdf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9b05f89-52d0-4578-8b02-cbbeac47cdf9
Content-Type: application/json

--- request body ---
{"handle":"qa-d635f37ae3da","password":"****"}

--- response: 401 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9b05f89-52d0-4578-8b02-cbbeac47cdf9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a9b05f89-52d0-4578-8b02-cbbeac47cdf9"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2fddb1d3-0f8b-4854-9bf0-b643b3e059bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fddb1d3-0f8b-4854-9bf0-b643b3e059bf
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2fddb1d3-0f8b-4854-9bf0-b643b3e059bf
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
correlation: qa-e7b354e7-1877-4bf9-8a09-d8d121cff342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7b354e7-1877-4bf9-8a09-d8d121cff342
Content-Type: application/json

--- request body ---
{"handle":"qa-c9ec340c0d59","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7b354e7-1877-4bf9-8a09-d8d121cff342
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e7b354e7-1877-4bf9-8a09-d8d121cff342"}
```
