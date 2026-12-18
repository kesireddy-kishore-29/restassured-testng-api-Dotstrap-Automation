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
| 1 | `POST /v1/accounts` | 201 | 436 | `qa-023ae34b-db18-4b4a-b63f-cc1d9894a0c1` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-7b6666db-195d-4c8d-8817-2624d1f54abb` |
| 3 | `POST /v1/accounts` | 201 | 27 | `qa-81d36509-217d-472c-8d4f-0a4c3ff365da` |
| 4 | `POST /v1/auth/token` | 200 | 36 | `qa-798a6e01-e697-4a0c-ba9e-2a3790c0056e` |
| 5 | `POST /v1/conversations` | 201 | 7 | `qa-04aa972c-9c59-4531-b2ee-9971a23b5167` |
| 6 | `POST /v1/auth/token` | 200 | 69 | `qa-31e0b312-1937-4088-bd46-b8e869c67bf7` |
| 7 | `GET /v1/conversations/{id}` | 403 | 9 | `qa-c0eb0dfb-5c02-401c-b89d-b9b0d8764857` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-ca28034e-d82e-4dbf-9de8-573ed845c0a9` |
| 9 | `POST /v1/auth/token` | 401 | 50 | `qa-8a611f8e-f0b7-4d1b-a8b1-b6379901ed10` |
| 10 | `POST /v1/auth/token` | 200 | 24 | `qa-4fcec59e-c1aa-438e-b94e-4fc7c2f7f859` |
| 11 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-8b63e449-8765-4f8c-bc7d-5c7124034809` |
| 12 | `POST /v1/auth/token` | 401 | 22 | `qa-ce1075a7-f2ff-4e74-9f4b-db38066cd607` |
| 13 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-00cf4fc6-9592-4e6d-9ff6-9ec3f7200ae6` |
| 14 | `POST /v1/auth/token` | 401 | 13 | `qa-d18a5191-ea51-49c1-b21c-a0fc36c5b58c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-023ae34b-db18-4b4a-b63f-cc1d9894a0c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-023ae34b-db18-4b4a-b63f-cc1d9894a0c1
Content-Type: application/json

--- request body ---
{"handle":"qa-d2cc1f1b95ac","displayName":"QA d2cc1f1b95ac","password":"****","region":"eu"}

--- response: 201 in 436 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-023ae34b-db18-4b4a-b63f-cc1d9894a0c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-d2cc1f1b95ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a25c28a-6665-4922-8697-c87fd1541ffd","handle":"qa-d2cc1f1b95ac","displayName":"QA d2cc1f1b95ac","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.003982481Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7b6666db-195d-4c8d-8817-2624d1f54abb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b6666db-195d-4c8d-8817-2624d1f54abb
Content-Type: application/json

--- request body ---
{"handle":"qa-9801e23ad821","displayName":"QA 9801e23ad821","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b6666db-195d-4c8d-8817-2624d1f54abb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-9801e23ad821
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b445eaa6-c6be-400d-bc6f-8f13fa27b4ab","handle":"qa-9801e23ad821","displayName":"QA 9801e23ad821","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.421092122Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-81d36509-217d-472c-8d4f-0a4c3ff365da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81d36509-217d-472c-8d4f-0a4c3ff365da
Content-Type: application/json

--- request body ---
{"handle":"qa-6ea487e2768e","displayName":"QA 6ea487e2768e","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-81d36509-217d-472c-8d4f-0a4c3ff365da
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
Location: /v1/accounts/qa-6ea487e2768e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e67dc40e-2b93-4e99-ad07-56a58710cb54","handle":"qa-6ea487e2768e","displayName":"QA 6ea487e2768e","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.480613539Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-798a6e01-e697-4a0c-ba9e-2a3790c0056e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-798a6e01-e697-4a0c-ba9e-2a3790c0056e
Content-Type: application/json

--- request body ---
{"handle":"qa-d2cc1f1b95ac","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-798a6e01-e697-4a0c-ba9e-2a3790c0056e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a25c28a-6665-4922-8697-c87fd1541ffd"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-04aa972c-9c59-4531-b2ee-9971a23b5167

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04aa972c-9c59-4531-b2ee-9971a23b5167
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9801e23ad821","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-04aa972c-9c59-4531-b2ee-9971a23b5167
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
Location: /v1/conversations/cnv_40dfd5c5-e9bb-43ad-a10c-602416d36b89
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_40dfd5c5-e9bb-43ad-a10c-602416d36b89","subject":"Error contract","status":"open","region":"eu","participants":["qa-d2cc1f1b95ac","qa-9801e23ad821"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.573981618Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-31e0b312-1937-4088-bd46-b8e869c67bf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31e0b312-1937-4088-bd46-b8e869c67bf7
Content-Type: application/json

--- request body ---
{"handle":"qa-6ea487e2768e","password":"****"}

--- response: 200 in 69 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-31e0b312-1937-4088-bd46-b8e869c67bf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e67dc40e-2b93-4e99-ad07-56a58710cb54"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_40dfd5c5-e9bb-43ad-a10c-602416d36b89
correlation: qa-c0eb0dfb-5c02-401c-b89d-b9b0d8764857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0eb0dfb-5c02-401c-b89d-b9b0d8764857
Content-Type: application/json

--- response: 403 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0eb0dfb-5c02-401c-b89d-b9b0d8764857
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_40dfd5c5-e9bb-43ad-a10c-602416d36b89","correlationId":"qa-c0eb0dfb-5c02-401c-b89d-b9b0d8764857"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca28034e-d82e-4dbf-9de8-573ed845c0a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca28034e-d82e-4dbf-9de8-573ed845c0a9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca28034e-d82e-4dbf-9de8-573ed845c0a9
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
correlation: qa-8a611f8e-f0b7-4d1b-a8b1-b6379901ed10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a611f8e-f0b7-4d1b-a8b1-b6379901ed10
Content-Type: application/json

--- request body ---
{"handle":"qa-6ea487e2768e","password":"****"}

--- response: 401 in 50 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a611f8e-f0b7-4d1b-a8b1-b6379901ed10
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a611f8e-f0b7-4d1b-a8b1-b6379901ed10"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-4fcec59e-c1aa-438e-b94e-4fc7c2f7f859

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fcec59e-c1aa-438e-b94e-4fc7c2f7f859
Content-Type: application/json

--- request body ---
{"handle":"qa-9801e23ad821","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fcec59e-c1aa-438e-b94e-4fc7c2f7f859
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b445eaa6-c6be-400d-bc6f-8f13fa27b4ab"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b63e449-8765-4f8c-bc7d-5c7124034809

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b63e449-8765-4f8c-bc7d-5c7124034809
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b63e449-8765-4f8c-bc7d-5c7124034809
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
correlation: qa-ce1075a7-f2ff-4e74-9f4b-db38066cd607

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce1075a7-f2ff-4e74-9f4b-db38066cd607
Content-Type: application/json

--- request body ---
{"handle":"qa-9801e23ad821","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce1075a7-f2ff-4e74-9f4b-db38066cd607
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce1075a7-f2ff-4e74-9f4b-db38066cd607"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00cf4fc6-9592-4e6d-9ff6-9ec3f7200ae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00cf4fc6-9592-4e6d-9ff6-9ec3f7200ae6
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00cf4fc6-9592-4e6d-9ff6-9ec3f7200ae6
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
correlation: qa-d18a5191-ea51-49c1-b21c-a0fc36c5b58c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d18a5191-ea51-49c1-b21c-a0fc36c5b58c
Content-Type: application/json

--- request body ---
{"handle":"qa-d2cc1f1b95ac","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d18a5191-ea51-49c1-b21c-a0fc36c5b58c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d18a5191-ea51-49c1-b21c-a0fc36c5b58c"}
```
