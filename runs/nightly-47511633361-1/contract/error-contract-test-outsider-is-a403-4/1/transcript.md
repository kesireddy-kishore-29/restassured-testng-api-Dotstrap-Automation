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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-ac3bdb23-f6d8-4db1-b36e-c9fc96c4fa83` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-055901a9-b3ba-45f9-82c1-376b0a940020` |
| 3 | `POST /v1/accounts` | 201 | 30 | `qa-afd582c4-a73e-4760-bb6e-20c664c81453` |
| 4 | `POST /v1/auth/token` | 200 | 15 | `qa-7b9b0923-33d7-40af-a1fb-1cfe152702e6` |
| 5 | `POST /v1/conversations` | 201 | 28 | `qa-3bb1780f-e0b2-4dc6-8688-f5b5c056e43e` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-de04b3fd-2f82-469c-9aea-79010e52c19e` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 35 | `qa-f285b99c-0025-4e19-93d8-d0ae13e9cd18` |
| 8 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-5b6e2303-7104-4e3f-ad9a-e067a2917f26` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-d0398920-5c12-4540-b134-8c2fc85e37b0` |
| 10 | `POST /v1/auth/token` | 200 | 19 | `qa-584ef9c2-c841-491b-a06c-e952485c1266` |
| 11 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-b6e9a141-b647-4466-99c8-7d8dbb23f3ce` |
| 12 | `POST /v1/auth/token` | 401 | 24 | `qa-67ff99fc-e408-42fa-b3a5-4624ad0b6b07` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-982b8743-bf2b-43ef-a9fd-fb611b50efd6` |
| 14 | `POST /v1/auth/token` | 401 | 16 | `qa-f1bcc80a-e56b-4fb7-b692-ebd82c445a29` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ac3bdb23-f6d8-4db1-b36e-c9fc96c4fa83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac3bdb23-f6d8-4db1-b36e-c9fc96c4fa83
Content-Type: application/json

--- request body ---
{"handle":"qa-4d9debfe91b4","displayName":"QA 4d9debfe91b4","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac3bdb23-f6d8-4db1-b36e-c9fc96c4fa83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Location: /v1/accounts/qa-4d9debfe91b4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_253e2e68-169b-4212-9b98-4e7a53323be2","handle":"qa-4d9debfe91b4","displayName":"QA 4d9debfe91b4","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.494730241Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-055901a9-b3ba-45f9-82c1-376b0a940020

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-055901a9-b3ba-45f9-82c1-376b0a940020
Content-Type: application/json

--- request body ---
{"handle":"qa-fda3f5fc4373","displayName":"QA fda3f5fc4373","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-055901a9-b3ba-45f9-82c1-376b0a940020
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Location: /v1/accounts/qa-fda3f5fc4373
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b69499e-24bb-4ca7-9651-81355e6b4839","handle":"qa-fda3f5fc4373","displayName":"QA fda3f5fc4373","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.531615371Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-afd582c4-a73e-4760-bb6e-20c664c81453

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afd582c4-a73e-4760-bb6e-20c664c81453
Content-Type: application/json

--- request body ---
{"handle":"qa-9e6c374de255","displayName":"QA 9e6c374de255","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-afd582c4-a73e-4760-bb6e-20c664c81453
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Location: /v1/accounts/qa-9e6c374de255
X-Served-Region: eu
Content-Length: 181

{"id":"acc_863e597f-b49f-4c95-afe4-831024ce220d","handle":"qa-9e6c374de255","displayName":"QA 9e6c374de255","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.583155801Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-7b9b0923-33d7-40af-a1fb-1cfe152702e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b9b0923-33d7-40af-a1fb-1cfe152702e6
Content-Type: application/json

--- request body ---
{"handle":"qa-4d9debfe91b4","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b9b0923-33d7-40af-a1fb-1cfe152702e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_253e2e68-169b-4212-9b98-4e7a53323be2"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3bb1780f-e0b2-4dc6-8688-f5b5c056e43e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bb1780f-e0b2-4dc6-8688-f5b5c056e43e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fda3f5fc4373","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bb1780f-e0b2-4dc6-8688-f5b5c056e43e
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
Location: /v1/conversations/cnv_ebf4bc2d-6bd6-4d2a-83ae-aadefd566ba3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ebf4bc2d-6bd6-4d2a-83ae-aadefd566ba3","subject":"Error contract","status":"open","region":"eu","participants":["qa-4d9debfe91b4","qa-fda3f5fc4373"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.642139374Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-de04b3fd-2f82-469c-9aea-79010e52c19e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de04b3fd-2f82-469c-9aea-79010e52c19e
Content-Type: application/json

--- request body ---
{"handle":"qa-9e6c374de255","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-de04b3fd-2f82-469c-9aea-79010e52c19e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_863e597f-b49f-4c95-afe4-831024ce220d"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ebf4bc2d-6bd6-4d2a-83ae-aadefd566ba3/close
correlation: qa-f285b99c-0025-4e19-93d8-d0ae13e9cd18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f285b99c-0025-4e19-93d8-d0ae13e9cd18
Content-Type: application/json

--- response: 403 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f285b99c-0025-4e19-93d8-d0ae13e9cd18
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ebf4bc2d-6bd6-4d2a-83ae-aadefd566ba3/close","correlationId":"qa-f285b99c-0025-4e19-93d8-d0ae13e9cd18"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b6e2303-7104-4e3f-ad9a-e067a2917f26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b6e2303-7104-4e3f-ad9a-e067a2917f26
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b6e2303-7104-4e3f-ad9a-e067a2917f26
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
correlation: qa-d0398920-5c12-4540-b134-8c2fc85e37b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0398920-5c12-4540-b134-8c2fc85e37b0
Content-Type: application/json

--- request body ---
{"handle":"qa-9e6c374de255","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0398920-5c12-4540-b134-8c2fc85e37b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0398920-5c12-4540-b134-8c2fc85e37b0"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-584ef9c2-c841-491b-a06c-e952485c1266

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584ef9c2-c841-491b-a06c-e952485c1266
Content-Type: application/json

--- request body ---
{"handle":"qa-fda3f5fc4373","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-584ef9c2-c841-491b-a06c-e952485c1266
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b69499e-24bb-4ca7-9651-81355e6b4839"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b6e9a141-b647-4466-99c8-7d8dbb23f3ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6e9a141-b647-4466-99c8-7d8dbb23f3ce
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b6e9a141-b647-4466-99c8-7d8dbb23f3ce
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
correlation: qa-67ff99fc-e408-42fa-b3a5-4624ad0b6b07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67ff99fc-e408-42fa-b3a5-4624ad0b6b07
Content-Type: application/json

--- request body ---
{"handle":"qa-fda3f5fc4373","password":"****"}

--- response: 401 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67ff99fc-e408-42fa-b3a5-4624ad0b6b07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-67ff99fc-e408-42fa-b3a5-4624ad0b6b07"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-982b8743-bf2b-43ef-a9fd-fb611b50efd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-982b8743-bf2b-43ef-a9fd-fb611b50efd6
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-982b8743-bf2b-43ef-a9fd-fb611b50efd6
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
correlation: qa-f1bcc80a-e56b-4fb7-b692-ebd82c445a29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1bcc80a-e56b-4fb7-b692-ebd82c445a29
Content-Type: application/json

--- request body ---
{"handle":"qa-4d9debfe91b4","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1bcc80a-e56b-4fb7-b692-ebd82c445a29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1bcc80a-e56b-4fb7-b692-ebd82c445a29"}
```
