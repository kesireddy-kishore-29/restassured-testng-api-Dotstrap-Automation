# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-78a11b8b-8f8d-4b97-87f1-cbd7e2a59d77` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-3c47d35d-2216-47cb-b41f-f4d9c584fd5f` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-7b1e12d7-eb83-4e3c-87fc-7cb2c96ff2a7` |
| 4 | `POST /v1/auth/token` | 200 | 37 | `qa-95c007b0-a690-4e8c-8ea8-16f60c32dc57` |
| 5 | `POST /v1/conversations` | 201 | 20 | `qa-d8711b31-1653-471f-bb69-b5b02defb99d` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-12f59344-7053-4e96-ac48-e90d8acd6283` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 14 | `qa-c860ab72-bcd9-448f-9cf6-5cb1dfbe2d21` |
| 8 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-8414b621-0ae6-4402-943f-968cf0997fca` |
| 9 | `POST /v1/auth/token` | 401 | 19 | `qa-20023723-89b1-46f7-b80b-9a13732f0f67` |
| 10 | `POST /v1/auth/token` | 200 | 43 | `qa-1c74c7f9-aa32-41a2-90e6-1033aaaa0e13` |
| 11 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-949c5de7-003a-4178-9f09-6673e2d66a12` |
| 12 | `POST /v1/auth/token` | 401 | 48 | `qa-d7a403d9-a695-4520-ba17-65b386afa993` |
| 13 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-0c7f9c25-5358-470a-b4c6-ac849c6ab98c` |
| 14 | `POST /v1/auth/token` | 401 | 25 | `qa-e61f3fbf-d144-41bf-b536-83c5cfe949a7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-78a11b8b-8f8d-4b97-87f1-cbd7e2a59d77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78a11b8b-8f8d-4b97-87f1-cbd7e2a59d77
Content-Type: application/json

--- request body ---
{"handle":"qa-d36fe11d2ff6","displayName":"QA d36fe11d2ff6","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-78a11b8b-8f8d-4b97-87f1-cbd7e2a59d77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Location: /v1/accounts/qa-d36fe11d2ff6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fa2d38ea-1399-4111-af74-d99e0faf29b9","handle":"qa-d36fe11d2ff6","displayName":"QA d36fe11d2ff6","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.100603967Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c47d35d-2216-47cb-b41f-f4d9c584fd5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c47d35d-2216-47cb-b41f-f4d9c584fd5f
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2e69264e0c","displayName":"QA cd2e69264e0c","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c47d35d-2216-47cb-b41f-f4d9c584fd5f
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
Location: /v1/accounts/qa-cd2e69264e0c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d5c5b8e8-ff56-42e9-b1dd-d949e3bcb707","handle":"qa-cd2e69264e0c","displayName":"QA cd2e69264e0c","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.151607739Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-7b1e12d7-eb83-4e3c-87fc-7cb2c96ff2a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b1e12d7-eb83-4e3c-87fc-7cb2c96ff2a7
Content-Type: application/json

--- request body ---
{"handle":"qa-16b52c77be8b","displayName":"QA 16b52c77be8b","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b1e12d7-eb83-4e3c-87fc-7cb2c96ff2a7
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
Location: /v1/accounts/qa-16b52c77be8b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_152dd26a-e1bd-4031-a103-0f8f860098b5","handle":"qa-16b52c77be8b","displayName":"QA 16b52c77be8b","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.202456562Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-95c007b0-a690-4e8c-8ea8-16f60c32dc57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95c007b0-a690-4e8c-8ea8-16f60c32dc57
Content-Type: application/json

--- request body ---
{"handle":"qa-d36fe11d2ff6","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-95c007b0-a690-4e8c-8ea8-16f60c32dc57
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa2d38ea-1399-4111-af74-d99e0faf29b9"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d8711b31-1653-471f-bb69-b5b02defb99d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8711b31-1653-471f-bb69-b5b02defb99d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd2e69264e0c","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8711b31-1653-471f-bb69-b5b02defb99d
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
Location: /v1/conversations/cnv_25236bb3-ff54-458c-a9a8-5f5ddc7e3ff3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_25236bb3-ff54-458c-a9a8-5f5ddc7e3ff3","subject":"Error contract","status":"open","region":"eu","participants":["qa-d36fe11d2ff6","qa-cd2e69264e0c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.301576371Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-12f59344-7053-4e96-ac48-e90d8acd6283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12f59344-7053-4e96-ac48-e90d8acd6283
Content-Type: application/json

--- request body ---
{"handle":"qa-16b52c77be8b","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-12f59344-7053-4e96-ac48-e90d8acd6283
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_152dd26a-e1bd-4031-a103-0f8f860098b5"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_25236bb3-ff54-458c-a9a8-5f5ddc7e3ff3/read
correlation: qa-c860ab72-bcd9-448f-9cf6-5cb1dfbe2d21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c860ab72-bcd9-448f-9cf6-5cb1dfbe2d21
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c860ab72-bcd9-448f-9cf6-5cb1dfbe2d21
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_25236bb3-ff54-458c-a9a8-5f5ddc7e3ff3/read","correlationId":"qa-c860ab72-bcd9-448f-9cf6-5cb1dfbe2d21"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8414b621-0ae6-4402-943f-968cf0997fca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8414b621-0ae6-4402-943f-968cf0997fca
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8414b621-0ae6-4402-943f-968cf0997fca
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
correlation: qa-20023723-89b1-46f7-b80b-9a13732f0f67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20023723-89b1-46f7-b80b-9a13732f0f67
Content-Type: application/json

--- request body ---
{"handle":"qa-16b52c77be8b","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20023723-89b1-46f7-b80b-9a13732f0f67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20023723-89b1-46f7-b80b-9a13732f0f67"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1c74c7f9-aa32-41a2-90e6-1033aaaa0e13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c74c7f9-aa32-41a2-90e6-1033aaaa0e13
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2e69264e0c","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c74c7f9-aa32-41a2-90e6-1033aaaa0e13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d5c5b8e8-ff56-42e9-b1dd-d949e3bcb707"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-949c5de7-003a-4178-9f09-6673e2d66a12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-949c5de7-003a-4178-9f09-6673e2d66a12
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-949c5de7-003a-4178-9f09-6673e2d66a12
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
correlation: qa-d7a403d9-a695-4520-ba17-65b386afa993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7a403d9-a695-4520-ba17-65b386afa993
Content-Type: application/json

--- request body ---
{"handle":"qa-cd2e69264e0c","password":"****"}

--- response: 401 in 48 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7a403d9-a695-4520-ba17-65b386afa993
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7a403d9-a695-4520-ba17-65b386afa993"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c7f9c25-5358-470a-b4c6-ac849c6ab98c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c7f9c25-5358-470a-b4c6-ac849c6ab98c
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c7f9c25-5358-470a-b4c6-ac849c6ab98c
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
correlation: qa-e61f3fbf-d144-41bf-b536-83c5cfe949a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e61f3fbf-d144-41bf-b536-83c5cfe949a7
Content-Type: application/json

--- request body ---
{"handle":"qa-d36fe11d2ff6","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e61f3fbf-d144-41bf-b536-83c5cfe949a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e61f3fbf-d144-41bf-b536-83c5cfe949a7"}
```
