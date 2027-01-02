# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 583 | `qa-52d00c07-2c67-463d-924a-be9c36872a8a` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-e56d3de3-e604-4e74-86bf-9dc4ec5251ea` |
| 3 | `POST /v1/accounts` | 201 | 55 | `qa-776d1d8f-98b2-4a46-9100-c344e1ae3e6e` |
| 4 | `POST /v1/auth/token` | 200 | 57 | `qa-c6aa39d7-0998-4276-963f-92f0c789f394` |
| 5 | `POST /v1/conversations` | 201 | 51 | `qa-0334fdc8-12b6-43f5-ae5d-0baee9352b11` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-54a84b82-5524-447f-8fcc-ad9de5c13e10` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 20 | `qa-cc57130f-0f64-4b2b-b9ab-51885a0fd8b7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-9d6269cd-d0be-499b-ab40-c82e618ccb35` |
| 9 | `POST /v1/auth/token` | 401 | 27 | `qa-b3cff858-147c-48ac-bb61-d58407fb33a9` |
| 10 | `POST /v1/auth/token` | 200 | 47 | `qa-240a2668-2b28-443b-ba2b-4278634dbde8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-72340995-621c-4e80-af93-65841d303a5a` |
| 12 | `POST /v1/auth/token` | 401 | 32 | `qa-6401d24e-c964-4f68-b82a-590134a95ab4` |
| 13 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-3f88a641-6f23-4efc-8d51-5b644740fdc0` |
| 14 | `POST /v1/auth/token` | 401 | 24 | `qa-4977a5a4-f156-42f3-9f68-ab0038293e1f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-52d00c07-2c67-463d-924a-be9c36872a8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52d00c07-2c67-463d-924a-be9c36872a8a
Content-Type: application/json

--- request body ---
{"handle":"qa-ef1e8a14030b","displayName":"QA ef1e8a14030b","password":"****","region":"eu"}

--- response: 201 in 583 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-52d00c07-2c67-463d-924a-be9c36872a8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 11
Location: /v1/accounts/qa-ef1e8a14030b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b05a6a70-1f8a-4feb-afce-762f9823242f","handle":"qa-ef1e8a14030b","displayName":"QA ef1e8a14030b","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.210561668Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e56d3de3-e604-4e74-86bf-9dc4ec5251ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e56d3de3-e604-4e74-86bf-9dc4ec5251ea
Content-Type: application/json

--- request body ---
{"handle":"qa-95213d5d89ec","displayName":"QA 95213d5d89ec","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e56d3de3-e604-4e74-86bf-9dc4ec5251ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-95213d5d89ec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1f8dec75-faf7-45d4-8d9f-1fbd2a82a5fe","handle":"qa-95213d5d89ec","displayName":"QA 95213d5d89ec","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.644967700Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-776d1d8f-98b2-4a46-9100-c344e1ae3e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-776d1d8f-98b2-4a46-9100-c344e1ae3e6e
Content-Type: application/json

--- request body ---
{"handle":"qa-9169d32556a9","displayName":"QA 9169d32556a9","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-776d1d8f-98b2-4a46-9100-c344e1ae3e6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-9169d32556a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6eb27fe0-de27-46cc-b447-922e55d651f3","handle":"qa-9169d32556a9","displayName":"QA 9169d32556a9","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.693680804Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-c6aa39d7-0998-4276-963f-92f0c789f394

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6aa39d7-0998-4276-963f-92f0c789f394
Content-Type: application/json

--- request body ---
{"handle":"qa-ef1e8a14030b","password":"****"}

--- response: 200 in 57 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6aa39d7-0998-4276-963f-92f0c789f394
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b05a6a70-1f8a-4feb-afce-762f9823242f"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-0334fdc8-12b6-43f5-ae5d-0baee9352b11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0334fdc8-12b6-43f5-ae5d-0baee9352b11
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-95213d5d89ec","subject":"Error contract","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0334fdc8-12b6-43f5-ae5d-0baee9352b11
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
Location: /v1/conversations/cnv_c8838a1d-2aaf-43f0-a022-44d9e77bc1ea
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8838a1d-2aaf-43f0-a022-44d9e77bc1ea","subject":"Error contract","status":"open","region":"eu","participants":["qa-ef1e8a14030b","qa-95213d5d89ec"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.872968045Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-54a84b82-5524-447f-8fcc-ad9de5c13e10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54a84b82-5524-447f-8fcc-ad9de5c13e10
Content-Type: application/json

--- request body ---
{"handle":"qa-9169d32556a9","password":"****"}

--- response: 200 in 54 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-54a84b82-5524-447f-8fcc-ad9de5c13e10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6eb27fe0-de27-46cc-b447-922e55d651f3"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_c8838a1d-2aaf-43f0-a022-44d9e77bc1ea/messages
correlation: qa-cc57130f-0f64-4b2b-b9ab-51885a0fd8b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc57130f-0f64-4b2b-b9ab-51885a0fd8b7
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc57130f-0f64-4b2b-b9ab-51885a0fd8b7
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c8838a1d-2aaf-43f0-a022-44d9e77bc1ea/messages","correlationId":"qa-cc57130f-0f64-4b2b-b9ab-51885a0fd8b7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9d6269cd-d0be-499b-ab40-c82e618ccb35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d6269cd-d0be-499b-ab40-c82e618ccb35
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9d6269cd-d0be-499b-ab40-c82e618ccb35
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
correlation: qa-b3cff858-147c-48ac-bb61-d58407fb33a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3cff858-147c-48ac-bb61-d58407fb33a9
Content-Type: application/json

--- request body ---
{"handle":"qa-9169d32556a9","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3cff858-147c-48ac-bb61-d58407fb33a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3cff858-147c-48ac-bb61-d58407fb33a9"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-240a2668-2b28-443b-ba2b-4278634dbde8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-240a2668-2b28-443b-ba2b-4278634dbde8
Content-Type: application/json

--- request body ---
{"handle":"qa-95213d5d89ec","password":"****"}

--- response: 200 in 47 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-240a2668-2b28-443b-ba2b-4278634dbde8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1f8dec75-faf7-45d4-8d9f-1fbd2a82a5fe"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72340995-621c-4e80-af93-65841d303a5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72340995-621c-4e80-af93-65841d303a5a
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72340995-621c-4e80-af93-65841d303a5a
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
correlation: qa-6401d24e-c964-4f68-b82a-590134a95ab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6401d24e-c964-4f68-b82a-590134a95ab4
Content-Type: application/json

--- request body ---
{"handle":"qa-95213d5d89ec","password":"****"}

--- response: 401 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6401d24e-c964-4f68-b82a-590134a95ab4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6401d24e-c964-4f68-b82a-590134a95ab4"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3f88a641-6f23-4efc-8d51-5b644740fdc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f88a641-6f23-4efc-8d51-5b644740fdc0
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3f88a641-6f23-4efc-8d51-5b644740fdc0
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
correlation: qa-4977a5a4-f156-42f3-9f68-ab0038293e1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4977a5a4-f156-42f3-9f68-ab0038293e1f
Content-Type: application/json

--- request body ---
{"handle":"qa-ef1e8a14030b","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4977a5a4-f156-42f3-9f68-ab0038293e1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4977a5a4-f156-42f3-9f68-ab0038293e1f"}
```
