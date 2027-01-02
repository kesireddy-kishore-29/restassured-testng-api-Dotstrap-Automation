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
| 1 | `POST /v1/accounts` | 201 | 383 | `qa-c02e7b7d-2bdc-4572-8d7c-de7f9c602bbc` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-2e0e6b2c-3f1d-46a5-9b04-0cf44f503420` |
| 3 | `POST /v1/accounts` | 201 | 21 | `qa-a59bb2ef-d058-4547-b802-49ed6191763b` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-550ca614-7201-4b98-97bd-edcbeea81ff5` |
| 5 | `POST /v1/conversations` | 201 | 40 | `qa-4400a797-fd75-4799-ad72-4c7536fadc3c` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-b562684e-104e-4e47-a873-c180309ca2bd` |
| 7 | `GET /v1/conversations/{id}` | 403 | 8 | `qa-272d4481-3d8e-43d4-902c-e828ae0195ce` |
| 8 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-6441b9d1-61fd-4cc6-989d-9698205b0613` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-b44e131f-e6dc-45aa-92e9-220430d58748` |
| 10 | `POST /v1/auth/token` | 200 | 42 | `qa-905b8946-8b17-49f4-8f39-91912b5129fa` |
| 11 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-4769746f-c2e2-4e7a-93f0-5971bf6a00ce` |
| 12 | `POST /v1/auth/token` | 401 | 9 | `qa-a99604d4-032a-4158-9097-8566b44beb90` |
| 13 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-49496ae4-a796-41a3-b710-ff5005e13c8e` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-2f7addb0-aa47-4172-8a0d-c1044ee1ea0f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c02e7b7d-2bdc-4572-8d7c-de7f9c602bbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c02e7b7d-2bdc-4572-8d7c-de7f9c602bbc
Content-Type: application/json

--- request body ---
{"handle":"qa-e93b166bfd39","displayName":"QA e93b166bfd39","password":"****","region":"eu"}

--- response: 201 in 383 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-c02e7b7d-2bdc-4572-8d7c-de7f9c602bbc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-e93b166bfd39
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55ab898a-bb6f-4a24-a56c-028539f926bd","handle":"qa-e93b166bfd39","displayName":"QA e93b166bfd39","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.067949350Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2e0e6b2c-3f1d-46a5-9b04-0cf44f503420

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e0e6b2c-3f1d-46a5-9b04-0cf44f503420
Content-Type: application/json

--- request body ---
{"handle":"qa-60d7f0a0722c","displayName":"QA 60d7f0a0722c","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e0e6b2c-3f1d-46a5-9b04-0cf44f503420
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
Location: /v1/accounts/qa-60d7f0a0722c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7ba4792f-5f16-4b12-9dc4-0683f1e6f1b6","handle":"qa-60d7f0a0722c","displayName":"QA 60d7f0a0722c","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.388422480Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-a59bb2ef-d058-4547-b802-49ed6191763b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a59bb2ef-d058-4547-b802-49ed6191763b
Content-Type: application/json

--- request body ---
{"handle":"qa-b624dbeeef5c","displayName":"QA b624dbeeef5c","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-a59bb2ef-d058-4547-b802-49ed6191763b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Location: /v1/accounts/qa-b624dbeeef5c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aeb09030-7e7b-4689-a80c-48c36bee633b","handle":"qa-b624dbeeef5c","displayName":"QA b624dbeeef5c","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.432564252Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-550ca614-7201-4b98-97bd-edcbeea81ff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-550ca614-7201-4b98-97bd-edcbeea81ff5
Content-Type: application/json

--- request body ---
{"handle":"qa-e93b166bfd39","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-550ca614-7201-4b98-97bd-edcbeea81ff5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55ab898a-bb6f-4a24-a56c-028539f926bd"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4400a797-fd75-4799-ad72-4c7536fadc3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4400a797-fd75-4799-ad72-4c7536fadc3c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-60d7f0a0722c","subject":"Error contract","message":"Hi"}

--- response: 201 in 40 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-4400a797-fd75-4799-ad72-4c7536fadc3c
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
Location: /v1/conversations/cnv_db01f7c0-8f4c-4f6a-96b8-546d259c2998
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_db01f7c0-8f4c-4f6a-96b8-546d259c2998","subject":"Error contract","status":"open","region":"eu","participants":["qa-e93b166bfd39","qa-60d7f0a0722c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.533232612Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b562684e-104e-4e47-a873-c180309ca2bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b562684e-104e-4e47-a873-c180309ca2bd
Content-Type: application/json

--- request body ---
{"handle":"qa-b624dbeeef5c","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b562684e-104e-4e47-a873-c180309ca2bd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aeb09030-7e7b-4689-a80c-48c36bee633b"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_db01f7c0-8f4c-4f6a-96b8-546d259c2998
correlation: qa-272d4481-3d8e-43d4-902c-e828ae0195ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272d4481-3d8e-43d4-902c-e828ae0195ce
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-272d4481-3d8e-43d4-902c-e828ae0195ce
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_db01f7c0-8f4c-4f6a-96b8-546d259c2998","correlationId":"qa-272d4481-3d8e-43d4-902c-e828ae0195ce"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6441b9d1-61fd-4cc6-989d-9698205b0613

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6441b9d1-61fd-4cc6-989d-9698205b0613
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6441b9d1-61fd-4cc6-989d-9698205b0613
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
correlation: qa-b44e131f-e6dc-45aa-92e9-220430d58748

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b44e131f-e6dc-45aa-92e9-220430d58748
Content-Type: application/json

--- request body ---
{"handle":"qa-b624dbeeef5c","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b44e131f-e6dc-45aa-92e9-220430d58748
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b44e131f-e6dc-45aa-92e9-220430d58748"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-905b8946-8b17-49f4-8f39-91912b5129fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-905b8946-8b17-49f4-8f39-91912b5129fa
Content-Type: application/json

--- request body ---
{"handle":"qa-60d7f0a0722c","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-905b8946-8b17-49f4-8f39-91912b5129fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ba4792f-5f16-4b12-9dc4-0683f1e6f1b6"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4769746f-c2e2-4e7a-93f0-5971bf6a00ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4769746f-c2e2-4e7a-93f0-5971bf6a00ce
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4769746f-c2e2-4e7a-93f0-5971bf6a00ce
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
correlation: qa-a99604d4-032a-4158-9097-8566b44beb90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a99604d4-032a-4158-9097-8566b44beb90
Content-Type: application/json

--- request body ---
{"handle":"qa-60d7f0a0722c","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a99604d4-032a-4158-9097-8566b44beb90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a99604d4-032a-4158-9097-8566b44beb90"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-49496ae4-a796-41a3-b710-ff5005e13c8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49496ae4-a796-41a3-b710-ff5005e13c8e
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-49496ae4-a796-41a3-b710-ff5005e13c8e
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
correlation: qa-2f7addb0-aa47-4172-8a0d-c1044ee1ea0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f7addb0-aa47-4172-8a0d-c1044ee1ea0f
Content-Type: application/json

--- request body ---
{"handle":"qa-e93b166bfd39","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f7addb0-aa47-4172-8a0d-c1044ee1ea0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f7addb0-aa47-4172-8a0d-c1044ee1ea0f"}
```
