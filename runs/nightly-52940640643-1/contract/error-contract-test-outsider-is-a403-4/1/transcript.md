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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-7735a256-92d1-4820-b9a1-83272e1e9c80` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-0dff7cdb-7d83-432b-a7e9-ea04451b66b9` |
| 3 | `POST /v1/accounts` | 201 | 52 | `qa-4e02132c-0c7b-4d18-85c4-ccf4e80b64ce` |
| 4 | `POST /v1/auth/token` | 200 | 41 | `qa-ef9b4f32-f25a-4ca0-9340-8ed64c3468f8` |
| 5 | `POST /v1/conversations` | 201 | 33 | `qa-c7dfe519-6f3a-438a-bec6-862c8c08f12e` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-d9e00f02-d58c-4864-a334-5718a08429f8` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 19 | `qa-e723e6e8-24e5-453b-988d-c8086a001dd9` |
| 8 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-8f057b49-e7c0-4a16-9747-886923d389aa` |
| 9 | `POST /v1/auth/token` | 401 | 15 | `qa-467c1cb7-31ce-4be4-b405-5bfd7c5c026a` |
| 10 | `POST /v1/auth/token` | 200 | 31 | `qa-154f6731-5ebe-4930-a1d2-64cda8652a2e` |
| 11 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-07fe0f6c-a358-452a-b775-23aa45b9a4e7` |
| 12 | `POST /v1/auth/token` | 401 | 30 | `qa-e6dfee18-8bf9-4d4c-80f5-d73287fc2e0b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f4fea7ff-ccb4-4a94-a4b1-a3174375df82` |
| 14 | `POST /v1/auth/token` | 401 | 26 | `qa-f93184bd-36e8-427e-bfaf-80562158cbbc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7735a256-92d1-4820-b9a1-83272e1e9c80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7735a256-92d1-4820-b9a1-83272e1e9c80
Content-Type: application/json

--- request body ---
{"handle":"qa-2b84fa40b5fb","displayName":"QA 2b84fa40b5fb","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7735a256-92d1-4820-b9a1-83272e1e9c80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Location: /v1/accounts/qa-2b84fa40b5fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_79289457-86cf-4b02-8b58-6ae79b64f785","handle":"qa-2b84fa40b5fb","displayName":"QA 2b84fa40b5fb","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.784951283Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0dff7cdb-7d83-432b-a7e9-ea04451b66b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dff7cdb-7d83-432b-a7e9-ea04451b66b9
Content-Type: application/json

--- request body ---
{"handle":"qa-42878555de21","displayName":"QA 42878555de21","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dff7cdb-7d83-432b-a7e9-ea04451b66b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Location: /v1/accounts/qa-42878555de21
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47a987aa-d6a1-40e3-8dc7-d1920549a011","handle":"qa-42878555de21","displayName":"QA 42878555de21","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.839844271Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-4e02132c-0c7b-4d18-85c4-ccf4e80b64ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e02132c-0c7b-4d18-85c4-ccf4e80b64ce
Content-Type: application/json

--- request body ---
{"handle":"qa-6d6c53163d13","displayName":"QA 6d6c53163d13","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e02132c-0c7b-4d18-85c4-ccf4e80b64ce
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
Location: /v1/accounts/qa-6d6c53163d13
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b27d54c5-e8ed-497c-8c48-d2e5f9ff9c7b","handle":"qa-6d6c53163d13","displayName":"QA 6d6c53163d13","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.929748761Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ef9b4f32-f25a-4ca0-9340-8ed64c3468f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef9b4f32-f25a-4ca0-9340-8ed64c3468f8
Content-Type: application/json

--- request body ---
{"handle":"qa-2b84fa40b5fb","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef9b4f32-f25a-4ca0-9340-8ed64c3468f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_79289457-86cf-4b02-8b58-6ae79b64f785"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c7dfe519-6f3a-438a-bec6-862c8c08f12e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7dfe519-6f3a-438a-bec6-862c8c08f12e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-42878555de21","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7dfe519-6f3a-438a-bec6-862c8c08f12e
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
Location: /v1/conversations/cnv_4962fa23-391f-4366-9c31-d86baf838628
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4962fa23-391f-4366-9c31-d86baf838628","subject":"Error contract","status":"open","region":"eu","participants":["qa-2b84fa40b5fb","qa-42878555de21"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.061276108Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d9e00f02-d58c-4864-a334-5718a08429f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9e00f02-d58c-4864-a334-5718a08429f8
Content-Type: application/json

--- request body ---
{"handle":"qa-6d6c53163d13","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9e00f02-d58c-4864-a334-5718a08429f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b27d54c5-e8ed-497c-8c48-d2e5f9ff9c7b"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_4962fa23-391f-4366-9c31-d86baf838628/close
correlation: qa-e723e6e8-24e5-453b-988d-c8086a001dd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e723e6e8-24e5-453b-988d-c8086a001dd9
Content-Type: application/json

--- response: 403 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e723e6e8-24e5-453b-988d-c8086a001dd9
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4962fa23-391f-4366-9c31-d86baf838628/close","correlationId":"qa-e723e6e8-24e5-453b-988d-c8086a001dd9"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8f057b49-e7c0-4a16-9747-886923d389aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f057b49-e7c0-4a16-9747-886923d389aa
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8f057b49-e7c0-4a16-9747-886923d389aa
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
correlation: qa-467c1cb7-31ce-4be4-b405-5bfd7c5c026a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-467c1cb7-31ce-4be4-b405-5bfd7c5c026a
Content-Type: application/json

--- request body ---
{"handle":"qa-6d6c53163d13","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-467c1cb7-31ce-4be4-b405-5bfd7c5c026a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-467c1cb7-31ce-4be4-b405-5bfd7c5c026a"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-154f6731-5ebe-4930-a1d2-64cda8652a2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-154f6731-5ebe-4930-a1d2-64cda8652a2e
Content-Type: application/json

--- request body ---
{"handle":"qa-42878555de21","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-154f6731-5ebe-4930-a1d2-64cda8652a2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47a987aa-d6a1-40e3-8dc7-d1920549a011"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07fe0f6c-a358-452a-b775-23aa45b9a4e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07fe0f6c-a358-452a-b775-23aa45b9a4e7
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07fe0f6c-a358-452a-b775-23aa45b9a4e7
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
correlation: qa-e6dfee18-8bf9-4d4c-80f5-d73287fc2e0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6dfee18-8bf9-4d4c-80f5-d73287fc2e0b
Content-Type: application/json

--- request body ---
{"handle":"qa-42878555de21","password":"****"}

--- response: 401 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e6dfee18-8bf9-4d4c-80f5-d73287fc2e0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e6dfee18-8bf9-4d4c-80f5-d73287fc2e0b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4fea7ff-ccb4-4a94-a4b1-a3174375df82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4fea7ff-ccb4-4a94-a4b1-a3174375df82
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4fea7ff-ccb4-4a94-a4b1-a3174375df82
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
correlation: qa-f93184bd-36e8-427e-bfaf-80562158cbbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93184bd-36e8-427e-bfaf-80562158cbbc
Content-Type: application/json

--- request body ---
{"handle":"qa-2b84fa40b5fb","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f93184bd-36e8-427e-bfaf-80562158cbbc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f93184bd-36e8-427e-bfaf-80562158cbbc"}
```
