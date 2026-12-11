# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 60 | `qa-73354bb7-8e5d-4302-8cc3-1d980195cfcd` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-c4ce78c5-d10b-4512-a050-4cf058e53b29` |
| 3 | `POST /v1/accounts` | 201 | 43 | `qa-04dc29a3-c1a0-4660-90f6-2bb64279abff` |
| 4 | `POST /v1/auth/token` | 200 | 26 | `qa-70109362-7a15-47e8-969b-caecc8d9efc5` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-abb81a9d-06b4-4d2f-9641-71e147a534f4` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-330b8f3f-127e-4167-8767-b34a9f6e1482` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 15 | `qa-4e41396c-6bdf-4a11-bbf3-bc265fb16a7e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-c7b43fa4-930d-491b-b77c-02a72b9aa95d` |
| 9 | `POST /v1/auth/token` | 401 | 24 | `qa-aa82e595-9f02-4a4d-b57f-b7474e216e44` |
| 10 | `POST /v1/auth/token` | 200 | 47 | `qa-fc56b443-bc1a-4fd5-8dc0-87c412415638` |
| 11 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-bc669cf6-7ed0-4a14-af9e-eef44b0ec25d` |
| 12 | `POST /v1/auth/token` | 401 | 44 | `qa-0d1dd745-e7f6-4d10-90f3-c1f348fd6890` |
| 13 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-fe3710b5-3d06-4a42-a947-f7c7bc872178` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-5e09d12c-007f-47a7-a6c7-1d198208a66f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-73354bb7-8e5d-4302-8cc3-1d980195cfcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73354bb7-8e5d-4302-8cc3-1d980195cfcd
Content-Type: application/json

--- request body ---
{"handle":"qa-e1797854c9a3","displayName":"QA e1797854c9a3","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-73354bb7-8e5d-4302-8cc3-1d980195cfcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Location: /v1/accounts/qa-e1797854c9a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ab9980b-ddf6-438e-b506-815528361b76","handle":"qa-e1797854c9a3","displayName":"QA e1797854c9a3","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.795472834Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c4ce78c5-d10b-4512-a050-4cf058e53b29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4ce78c5-d10b-4512-a050-4cf058e53b29
Content-Type: application/json

--- request body ---
{"handle":"qa-837d03815050","displayName":"QA 837d03815050","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4ce78c5-d10b-4512-a050-4cf058e53b29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Location: /v1/accounts/qa-837d03815050
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce8c1bf4-36f1-4aba-a626-de8a18cbeb77","handle":"qa-837d03815050","displayName":"QA 837d03815050","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.840737736Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-04dc29a3-c1a0-4660-90f6-2bb64279abff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04dc29a3-c1a0-4660-90f6-2bb64279abff
Content-Type: application/json

--- request body ---
{"handle":"qa-efecab154e28","displayName":"QA efecab154e28","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-04dc29a3-c1a0-4660-90f6-2bb64279abff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Location: /v1/accounts/qa-efecab154e28
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3646b471-d9eb-4813-ad69-e3373d8c4723","handle":"qa-efecab154e28","displayName":"QA efecab154e28","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.930620387Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-70109362-7a15-47e8-969b-caecc8d9efc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70109362-7a15-47e8-969b-caecc8d9efc5
Content-Type: application/json

--- request body ---
{"handle":"qa-e1797854c9a3","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-70109362-7a15-47e8-969b-caecc8d9efc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ab9980b-ddf6-438e-b506-815528361b76"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-abb81a9d-06b4-4d2f-9641-71e147a534f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abb81a9d-06b4-4d2f-9641-71e147a534f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-837d03815050","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-abb81a9d-06b4-4d2f-9641-71e147a534f4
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
Location: /v1/conversations/cnv_31253bf8-728d-4e8e-96ee-11df04f79333
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_31253bf8-728d-4e8e-96ee-11df04f79333","subject":"Error contract","status":"open","region":"eu","participants":["qa-e1797854c9a3","qa-837d03815050"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:18.010399099Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-330b8f3f-127e-4167-8767-b34a9f6e1482

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-330b8f3f-127e-4167-8767-b34a9f6e1482
Content-Type: application/json

--- request body ---
{"handle":"qa-efecab154e28","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-330b8f3f-127e-4167-8767-b34a9f6e1482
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3646b471-d9eb-4813-ad69-e3373d8c4723"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_31253bf8-728d-4e8e-96ee-11df04f79333/messages
correlation: qa-4e41396c-6bdf-4a11-bbf3-bc265fb16a7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e41396c-6bdf-4a11-bbf3-bc265fb16a7e
Content-Type: application/json

--- response: 403 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e41396c-6bdf-4a11-bbf3-bc265fb16a7e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_31253bf8-728d-4e8e-96ee-11df04f79333/messages","correlationId":"qa-4e41396c-6bdf-4a11-bbf3-bc265fb16a7e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7b43fa4-930d-491b-b77c-02a72b9aa95d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7b43fa4-930d-491b-b77c-02a72b9aa95d
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7b43fa4-930d-491b-b77c-02a72b9aa95d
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
correlation: qa-aa82e595-9f02-4a4d-b57f-b7474e216e44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa82e595-9f02-4a4d-b57f-b7474e216e44
Content-Type: application/json

--- request body ---
{"handle":"qa-efecab154e28","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa82e595-9f02-4a4d-b57f-b7474e216e44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aa82e595-9f02-4a4d-b57f-b7474e216e44"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fc56b443-bc1a-4fd5-8dc0-87c412415638

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc56b443-bc1a-4fd5-8dc0-87c412415638
Content-Type: application/json

--- request body ---
{"handle":"qa-837d03815050","password":"****"}

--- response: 200 in 47 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc56b443-bc1a-4fd5-8dc0-87c412415638
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce8c1bf4-36f1-4aba-a626-de8a18cbeb77"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc669cf6-7ed0-4a14-af9e-eef44b0ec25d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc669cf6-7ed0-4a14-af9e-eef44b0ec25d
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc669cf6-7ed0-4a14-af9e-eef44b0ec25d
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
correlation: qa-0d1dd745-e7f6-4d10-90f3-c1f348fd6890

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d1dd745-e7f6-4d10-90f3-c1f348fd6890
Content-Type: application/json

--- request body ---
{"handle":"qa-837d03815050","password":"****"}

--- response: 401 in 44 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d1dd745-e7f6-4d10-90f3-c1f348fd6890
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0d1dd745-e7f6-4d10-90f3-c1f348fd6890"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fe3710b5-3d06-4a42-a947-f7c7bc872178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe3710b5-3d06-4a42-a947-f7c7bc872178
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fe3710b5-3d06-4a42-a947-f7c7bc872178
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
correlation: qa-5e09d12c-007f-47a7-a6c7-1d198208a66f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e09d12c-007f-47a7-a6c7-1d198208a66f
Content-Type: application/json

--- request body ---
{"handle":"qa-e1797854c9a3","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e09d12c-007f-47a7-a6c7-1d198208a66f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e09d12c-007f-47a7-a6c7-1d198208a66f"}
```
