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
| 1 | `POST /v1/accounts` | 201 | 88 | `qa-8a66e3c7-92aa-4dc6-9f91-ef499a00d4c0` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-762bf3d8-3145-4c6f-a0b5-0dbe2c071138` |
| 3 | `POST /v1/accounts` | 201 | 65 | `qa-3244025d-96cc-4f15-ab0f-9f3ffa34d462` |
| 4 | `POST /v1/auth/token` | 200 | 26 | `qa-bc1812a8-3758-4960-a071-9c58935e9e09` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-32eaa80b-8f90-45a4-ac6d-3aa100dd53d0` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-1b13cb33-43b9-4da1-93d9-da1f65700312` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 16 | `qa-aad28da3-9929-4f86-a108-eb0e5a38ce90` |
| 8 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-0d491c82-767a-4b8d-add1-4f188c4a1e79` |
| 9 | `POST /v1/auth/token` | 401 | 39 | `qa-f42d428b-36c1-40d5-8149-5f3574d1ff9b` |
| 10 | `POST /v1/auth/token` | 200 | 41 | `qa-b20683ed-2ad2-49c4-a08c-deb0d4433337` |
| 11 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-2567b892-e196-44b9-b015-04e77f66f25f` |
| 12 | `POST /v1/auth/token` | 401 | 11 | `qa-aed14c13-7709-4d0e-997d-ec934f2089bc` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-4fcb28b1-05cc-4d53-b85f-2c34968d4624` |
| 14 | `POST /v1/auth/token` | 401 | 19 | `qa-9bd38331-c113-4e85-b450-8fdc4d53893d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8a66e3c7-92aa-4dc6-9f91-ef499a00d4c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a66e3c7-92aa-4dc6-9f91-ef499a00d4c0
Content-Type: application/json

--- request body ---
{"handle":"qa-e06439646ec0","displayName":"QA e06439646ec0","password":"****","region":"eu"}

--- response: 201 in 88 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a66e3c7-92aa-4dc6-9f91-ef499a00d4c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 7
Location: /v1/accounts/qa-e06439646ec0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d782065-cb67-45ca-acfd-30b07b8cff28","handle":"qa-e06439646ec0","displayName":"QA e06439646ec0","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.077644372Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-762bf3d8-3145-4c6f-a0b5-0dbe2c071138

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-762bf3d8-3145-4c6f-a0b5-0dbe2c071138
Content-Type: application/json

--- request body ---
{"handle":"qa-fd590f638b5f","displayName":"QA fd590f638b5f","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-762bf3d8-3145-4c6f-a0b5-0dbe2c071138
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 7
Location: /v1/accounts/qa-fd590f638b5f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6c14e824-8aa8-4e41-be36-051ab22b1a99","handle":"qa-fd590f638b5f","displayName":"QA fd590f638b5f","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.153158758Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3244025d-96cc-4f15-ab0f-9f3ffa34d462

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3244025d-96cc-4f15-ab0f-9f3ffa34d462
Content-Type: application/json

--- request body ---
{"handle":"qa-6b58f02805b1","displayName":"QA 6b58f02805b1","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3244025d-96cc-4f15-ab0f-9f3ffa34d462
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 7
Location: /v1/accounts/qa-6b58f02805b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c34a710-f173-4dab-b994-0e1730cd982b","handle":"qa-6b58f02805b1","displayName":"QA 6b58f02805b1","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.234970513Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-bc1812a8-3758-4960-a071-9c58935e9e09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc1812a8-3758-4960-a071-9c58935e9e09
Content-Type: application/json

--- request body ---
{"handle":"qa-e06439646ec0","password":"****"}

--- response: 200 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc1812a8-3758-4960-a071-9c58935e9e09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d782065-cb67-45ca-acfd-30b07b8cff28"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-32eaa80b-8f90-45a4-ac6d-3aa100dd53d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32eaa80b-8f90-45a4-ac6d-3aa100dd53d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fd590f638b5f","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-32eaa80b-8f90-45a4-ac6d-3aa100dd53d0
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
Location: /v1/conversations/cnv_837f9a4b-50ed-4946-a154-556df1ecd254
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_837f9a4b-50ed-4946-a154-556df1ecd254","subject":"Error contract","status":"open","region":"eu","participants":["qa-e06439646ec0","qa-fd590f638b5f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.324206004Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1b13cb33-43b9-4da1-93d9-da1f65700312

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b13cb33-43b9-4da1-93d9-da1f65700312
Content-Type: application/json

--- request body ---
{"handle":"qa-6b58f02805b1","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b13cb33-43b9-4da1-93d9-da1f65700312
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c34a710-f173-4dab-b994-0e1730cd982b"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_837f9a4b-50ed-4946-a154-556df1ecd254/close
correlation: qa-aad28da3-9929-4f86-a108-eb0e5a38ce90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aad28da3-9929-4f86-a108-eb0e5a38ce90
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aad28da3-9929-4f86-a108-eb0e5a38ce90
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_837f9a4b-50ed-4946-a154-556df1ecd254/close","correlationId":"qa-aad28da3-9929-4f86-a108-eb0e5a38ce90"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d491c82-767a-4b8d-add1-4f188c4a1e79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d491c82-767a-4b8d-add1-4f188c4a1e79
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d491c82-767a-4b8d-add1-4f188c4a1e79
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
correlation: qa-f42d428b-36c1-40d5-8149-5f3574d1ff9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f42d428b-36c1-40d5-8149-5f3574d1ff9b
Content-Type: application/json

--- request body ---
{"handle":"qa-6b58f02805b1","password":"****"}

--- response: 401 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f42d428b-36c1-40d5-8149-5f3574d1ff9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f42d428b-36c1-40d5-8149-5f3574d1ff9b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b20683ed-2ad2-49c4-a08c-deb0d4433337

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b20683ed-2ad2-49c4-a08c-deb0d4433337
Content-Type: application/json

--- request body ---
{"handle":"qa-fd590f638b5f","password":"****"}

--- response: 200 in 41 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b20683ed-2ad2-49c4-a08c-deb0d4433337
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c14e824-8aa8-4e41-be36-051ab22b1a99"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2567b892-e196-44b9-b015-04e77f66f25f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2567b892-e196-44b9-b015-04e77f66f25f
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2567b892-e196-44b9-b015-04e77f66f25f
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
correlation: qa-aed14c13-7709-4d0e-997d-ec934f2089bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aed14c13-7709-4d0e-997d-ec934f2089bc
Content-Type: application/json

--- request body ---
{"handle":"qa-fd590f638b5f","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aed14c13-7709-4d0e-997d-ec934f2089bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aed14c13-7709-4d0e-997d-ec934f2089bc"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4fcb28b1-05cc-4d53-b85f-2c34968d4624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fcb28b1-05cc-4d53-b85f-2c34968d4624
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4fcb28b1-05cc-4d53-b85f-2c34968d4624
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
correlation: qa-9bd38331-c113-4e85-b450-8fdc4d53893d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bd38331-c113-4e85-b450-8fdc4d53893d
Content-Type: application/json

--- request body ---
{"handle":"qa-e06439646ec0","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9bd38331-c113-4e85-b450-8fdc4d53893d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9bd38331-c113-4e85-b450-8fdc4d53893d"}
```
