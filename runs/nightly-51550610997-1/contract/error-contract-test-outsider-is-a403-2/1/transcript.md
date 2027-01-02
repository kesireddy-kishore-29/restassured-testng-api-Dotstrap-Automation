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
| 1 | `POST /v1/accounts` | 201 | 490 | `qa-9223b296-5541-427b-aeba-a8446a53c0e5` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-b911a84a-a62d-4ece-81b1-600fda5b95ce` |
| 3 | `POST /v1/accounts` | 201 | 44 | `qa-7c6a1e57-b9fa-493d-8762-5d34d2d166fb` |
| 4 | `POST /v1/auth/token` | 200 | 52 | `qa-4eeff03c-557c-4dcf-bb36-ea539804207e` |
| 5 | `POST /v1/conversations` | 201 | 82 | `qa-e94d456f-15c3-4e4c-9dc5-c0fa2f53b604` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-087e5d1b-e927-414c-99f7-ea40e817d13c` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 20 | `qa-f1675a39-041d-4c13-869b-79e9d2797ab3` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-cfb2a725-59c9-40ba-9d57-e156a0c58192` |
| 9 | `POST /v1/auth/token` | 401 | 31 | `qa-2cd6a7be-be6e-4b17-bf54-ac29d384c2a9` |
| 10 | `POST /v1/auth/token` | 200 | 56 | `qa-ab46fb8c-3afc-49bf-9dec-a9e6c9d00a31` |
| 11 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-7dc13e70-fdaa-44b4-8a8a-3b5a06fa4a38` |
| 12 | `POST /v1/auth/token` | 401 | 42 | `qa-a6830caa-37c9-4c86-a752-673397f388b1` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-e5e3c18c-b6e4-416b-88ff-951615013862` |
| 14 | `POST /v1/auth/token` | 401 | 29 | `qa-fa485a0f-8f81-41ad-a1c0-3c298685a841` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9223b296-5541-427b-aeba-a8446a53c0e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9223b296-5541-427b-aeba-a8446a53c0e5
Content-Type: application/json

--- request body ---
{"handle":"qa-628da4a97233","displayName":"QA 628da4a97233","password":"****","region":"eu"}

--- response: 201 in 490 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9223b296-5541-427b-aeba-a8446a53c0e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-628da4a97233
X-Served-Region: eu
Content-Length: 181

{"id":"acc_748cc56e-32d0-4395-8154-0deb7bd7243f","handle":"qa-628da4a97233","displayName":"QA 628da4a97233","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.396286561Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b911a84a-a62d-4ece-81b1-600fda5b95ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b911a84a-a62d-4ece-81b1-600fda5b95ce
Content-Type: application/json

--- request body ---
{"handle":"qa-7d9390d2b83d","displayName":"QA 7d9390d2b83d","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-b911a84a-a62d-4ece-81b1-600fda5b95ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-7d9390d2b83d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2cbdf027-d650-4581-a9db-367837cf47f8","handle":"qa-7d9390d2b83d","displayName":"QA 7d9390d2b83d","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.811613723Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-7c6a1e57-b9fa-493d-8762-5d34d2d166fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c6a1e57-b9fa-493d-8762-5d34d2d166fb
Content-Type: application/json

--- request body ---
{"handle":"qa-981a1e2f4d27","displayName":"QA 981a1e2f4d27","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c6a1e57-b9fa-493d-8762-5d34d2d166fb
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
Location: /v1/accounts/qa-981a1e2f4d27
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f95476bb-a99a-410d-899d-cc90fc64a2ff","handle":"qa-981a1e2f4d27","displayName":"QA 981a1e2f4d27","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.890475265Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4eeff03c-557c-4dcf-bb36-ea539804207e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eeff03c-557c-4dcf-bb36-ea539804207e
Content-Type: application/json

--- request body ---
{"handle":"qa-628da4a97233","password":"****"}

--- response: 200 in 52 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4eeff03c-557c-4dcf-bb36-ea539804207e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_748cc56e-32d0-4395-8154-0deb7bd7243f"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e94d456f-15c3-4e4c-9dc5-c0fa2f53b604

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e94d456f-15c3-4e4c-9dc5-c0fa2f53b604
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7d9390d2b83d","subject":"Error contract","message":"Hi"}

--- response: 201 in 82 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e94d456f-15c3-4e4c-9dc5-c0fa2f53b604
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
Location: /v1/conversations/cnv_2d570506-f6a7-43bf-a26e-765badffe77a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2d570506-f6a7-43bf-a26e-765badffe77a","subject":"Error contract","status":"open","region":"eu","participants":["qa-628da4a97233","qa-7d9390d2b83d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.094344513Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-087e5d1b-e927-414c-99f7-ea40e817d13c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-087e5d1b-e927-414c-99f7-ea40e817d13c
Content-Type: application/json

--- request body ---
{"handle":"qa-981a1e2f4d27","password":"****"}

--- response: 200 in 50 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-087e5d1b-e927-414c-99f7-ea40e817d13c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f95476bb-a99a-410d-899d-cc90fc64a2ff"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_2d570506-f6a7-43bf-a26e-765badffe77a/messages
correlation: qa-f1675a39-041d-4c13-869b-79e9d2797ab3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1675a39-041d-4c13-869b-79e9d2797ab3
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1675a39-041d-4c13-869b-79e9d2797ab3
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_2d570506-f6a7-43bf-a26e-765badffe77a/messages","correlationId":"qa-f1675a39-041d-4c13-869b-79e9d2797ab3"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cfb2a725-59c9-40ba-9d57-e156a0c58192

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb2a725-59c9-40ba-9d57-e156a0c58192
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cfb2a725-59c9-40ba-9d57-e156a0c58192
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
correlation: qa-2cd6a7be-be6e-4b17-bf54-ac29d384c2a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cd6a7be-be6e-4b17-bf54-ac29d384c2a9
Content-Type: application/json

--- request body ---
{"handle":"qa-981a1e2f4d27","password":"****"}

--- response: 401 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cd6a7be-be6e-4b17-bf54-ac29d384c2a9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2cd6a7be-be6e-4b17-bf54-ac29d384c2a9"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ab46fb8c-3afc-49bf-9dec-a9e6c9d00a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab46fb8c-3afc-49bf-9dec-a9e6c9d00a31
Content-Type: application/json

--- request body ---
{"handle":"qa-7d9390d2b83d","password":"****"}

--- response: 200 in 56 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab46fb8c-3afc-49bf-9dec-a9e6c9d00a31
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2cbdf027-d650-4581-a9db-367837cf47f8"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7dc13e70-fdaa-44b4-8a8a-3b5a06fa4a38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dc13e70-fdaa-44b4-8a8a-3b5a06fa4a38
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7dc13e70-fdaa-44b4-8a8a-3b5a06fa4a38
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
correlation: qa-a6830caa-37c9-4c86-a752-673397f388b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6830caa-37c9-4c86-a752-673397f388b1
Content-Type: application/json

--- request body ---
{"handle":"qa-7d9390d2b83d","password":"****"}

--- response: 401 in 42 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6830caa-37c9-4c86-a752-673397f388b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a6830caa-37c9-4c86-a752-673397f388b1"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e5e3c18c-b6e4-416b-88ff-951615013862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5e3c18c-b6e4-416b-88ff-951615013862
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e5e3c18c-b6e4-416b-88ff-951615013862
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
correlation: qa-fa485a0f-8f81-41ad-a1c0-3c298685a841

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa485a0f-8f81-41ad-a1c0-3c298685a841
Content-Type: application/json

--- request body ---
{"handle":"qa-628da4a97233","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa485a0f-8f81-41ad-a1c0-3c298685a841
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa485a0f-8f81-41ad-a1c0-3c298685a841"}
```
