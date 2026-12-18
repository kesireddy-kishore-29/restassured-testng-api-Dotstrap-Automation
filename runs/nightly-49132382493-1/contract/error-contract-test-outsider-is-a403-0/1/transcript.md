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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-6a8ea561-ad2e-4680-bbf0-052745861da2` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-53bd6814-cc6d-4797-b189-3b935a675bea` |
| 3 | `POST /v1/accounts` | 201 | 27 | `qa-dd01dff3-eccf-46f5-83a1-cf9c438c24e7` |
| 4 | `POST /v1/auth/token` | 200 | 22 | `qa-57d858ca-0800-433e-9867-1e83cf386eb3` |
| 5 | `POST /v1/conversations` | 201 | 13 | `qa-63f6365a-c7f7-4838-9b2f-1267c3e3d13c` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-f034e6e0-9c7b-438c-a024-770c67eecdfc` |
| 7 | `GET /v1/conversations/{id}` | 403 | 13 | `qa-282e6de7-2fac-40ae-b8c9-156fed8ec65e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-9a98b0bc-766f-4dc8-b5d9-cd26fe93535c` |
| 9 | `POST /v1/auth/token` | 401 | 36 | `qa-6c931f4b-84ce-4b71-8570-800f067580ff` |
| 10 | `POST /v1/auth/token` | 200 | 73 | `qa-02f69270-f8da-4b4f-8b87-17f72729c939` |
| 11 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-d606dbca-9624-4b54-9976-712da49f2158` |
| 12 | `POST /v1/auth/token` | 401 | 56 | `qa-635b54a4-164f-4af6-b72f-ad205e96c831` |
| 13 | `DELETE /v1/accounts/me` | 204 | 69 | `qa-a1fb2e6b-a6a8-4952-ae4f-2e16ec90bbde` |
| 14 | `POST /v1/auth/token` | 401 | 24 | `qa-d7a02512-88a4-4cb1-ba27-ad54b49ea0ff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6a8ea561-ad2e-4680-bbf0-052745861da2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a8ea561-ad2e-4680-bbf0-052745861da2
Content-Type: application/json

--- request body ---
{"handle":"qa-0578d49c3f18","displayName":"QA 0578d49c3f18","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a8ea561-ad2e-4680-bbf0-052745861da2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Location: /v1/accounts/qa-0578d49c3f18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b4b33c9d-f891-407d-99c1-d5dc2baa5b8c","handle":"qa-0578d49c3f18","displayName":"QA 0578d49c3f18","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.553173762Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-53bd6814-cc6d-4797-b189-3b935a675bea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53bd6814-cc6d-4797-b189-3b935a675bea
Content-Type: application/json

--- request body ---
{"handle":"qa-c68e1987673a","displayName":"QA c68e1987673a","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-53bd6814-cc6d-4797-b189-3b935a675bea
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
Location: /v1/accounts/qa-c68e1987673a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ecf86196-dadb-4c92-b0d0-603edd0bfe40","handle":"qa-c68e1987673a","displayName":"QA c68e1987673a","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.615474058Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-dd01dff3-eccf-46f5-83a1-cf9c438c24e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd01dff3-eccf-46f5-83a1-cf9c438c24e7
Content-Type: application/json

--- request body ---
{"handle":"qa-3f4c54b864d0","displayName":"QA 3f4c54b864d0","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd01dff3-eccf-46f5-83a1-cf9c438c24e7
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
Location: /v1/accounts/qa-3f4c54b864d0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76b00875-a4fb-4770-9da6-be712821bd51","handle":"qa-3f4c54b864d0","displayName":"QA 3f4c54b864d0","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.650539320Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-57d858ca-0800-433e-9867-1e83cf386eb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57d858ca-0800-433e-9867-1e83cf386eb3
Content-Type: application/json

--- request body ---
{"handle":"qa-0578d49c3f18","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-57d858ca-0800-433e-9867-1e83cf386eb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b4b33c9d-f891-407d-99c1-d5dc2baa5b8c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-63f6365a-c7f7-4838-9b2f-1267c3e3d13c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63f6365a-c7f7-4838-9b2f-1267c3e3d13c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c68e1987673a","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-63f6365a-c7f7-4838-9b2f-1267c3e3d13c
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
Location: /v1/conversations/cnv_b9110573-9872-4d49-8da1-3d6ff6b7bd2f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b9110573-9872-4d49-8da1-3d6ff6b7bd2f","subject":"Error contract","status":"open","region":"eu","participants":["qa-0578d49c3f18","qa-c68e1987673a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.725317755Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f034e6e0-9c7b-438c-a024-770c67eecdfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f034e6e0-9c7b-438c-a024-770c67eecdfc
Content-Type: application/json

--- request body ---
{"handle":"qa-3f4c54b864d0","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-f034e6e0-9c7b-438c-a024-770c67eecdfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76b00875-a4fb-4770-9da6-be712821bd51"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_b9110573-9872-4d49-8da1-3d6ff6b7bd2f
correlation: qa-282e6de7-2fac-40ae-b8c9-156fed8ec65e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-282e6de7-2fac-40ae-b8c9-156fed8ec65e
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-282e6de7-2fac-40ae-b8c9-156fed8ec65e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_b9110573-9872-4d49-8da1-3d6ff6b7bd2f","correlationId":"qa-282e6de7-2fac-40ae-b8c9-156fed8ec65e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9a98b0bc-766f-4dc8-b5d9-cd26fe93535c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a98b0bc-766f-4dc8-b5d9-cd26fe93535c
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9a98b0bc-766f-4dc8-b5d9-cd26fe93535c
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
correlation: qa-6c931f4b-84ce-4b71-8570-800f067580ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c931f4b-84ce-4b71-8570-800f067580ff
Content-Type: application/json

--- request body ---
{"handle":"qa-3f4c54b864d0","password":"****"}

--- response: 401 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c931f4b-84ce-4b71-8570-800f067580ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c931f4b-84ce-4b71-8570-800f067580ff"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-02f69270-f8da-4b4f-8b87-17f72729c939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02f69270-f8da-4b4f-8b87-17f72729c939
Content-Type: application/json

--- request body ---
{"handle":"qa-c68e1987673a","password":"****"}

--- response: 200 in 73 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-02f69270-f8da-4b4f-8b87-17f72729c939
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ecf86196-dadb-4c92-b0d0-603edd0bfe40"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d606dbca-9624-4b54-9976-712da49f2158

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d606dbca-9624-4b54-9976-712da49f2158
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d606dbca-9624-4b54-9976-712da49f2158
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
correlation: qa-635b54a4-164f-4af6-b72f-ad205e96c831

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-635b54a4-164f-4af6-b72f-ad205e96c831
Content-Type: application/json

--- request body ---
{"handle":"qa-c68e1987673a","password":"****"}

--- response: 401 in 56 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-635b54a4-164f-4af6-b72f-ad205e96c831
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-635b54a4-164f-4af6-b72f-ad205e96c831"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a1fb2e6b-a6a8-4952-ae4f-2e16ec90bbde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1fb2e6b-a6a8-4952-ae4f-2e16ec90bbde
Content-Type: application/json

--- response: 204 in 69 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a1fb2e6b-a6a8-4952-ae4f-2e16ec90bbde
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
correlation: qa-d7a02512-88a4-4cb1-ba27-ad54b49ea0ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7a02512-88a4-4cb1-ba27-ad54b49ea0ff
Content-Type: application/json

--- request body ---
{"handle":"qa-0578d49c3f18","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7a02512-88a4-4cb1-ba27-ad54b49ea0ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7a02512-88a4-4cb1-ba27-ad54b49ea0ff"}
```
