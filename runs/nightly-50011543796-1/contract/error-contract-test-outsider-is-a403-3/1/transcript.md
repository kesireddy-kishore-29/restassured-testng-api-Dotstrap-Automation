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
| 1 | `POST /v1/accounts` | 201 | 540 | `qa-c4ebe19d-c67d-4ca6-bdbb-e74e0b62ab92` |
| 2 | `POST /v1/accounts` | 201 | 94 | `qa-d542064b-50f6-4c49-9149-7bddefaf5bec` |
| 3 | `POST /v1/accounts` | 201 | 58 | `qa-18893cd2-00b2-4607-805d-682c4bb1e16f` |
| 4 | `POST /v1/auth/token` | 200 | 47 | `qa-4b403e1d-5c95-4453-88fc-f496ffe7429b` |
| 5 | `POST /v1/conversations` | 201 | 21 | `qa-000e2d9c-c55f-444f-85f7-180af721cb4b` |
| 6 | `POST /v1/auth/token` | 200 | 91 | `qa-31fe2206-ad38-4178-bed4-38cf7b8fba72` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 54 | `qa-246bfea7-39af-40dd-961e-3994749c57d9` |
| 8 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-ad2092c7-eaf5-4acb-bdb5-a1a671513db9` |
| 9 | `POST /v1/auth/token` | 401 | 28 | `qa-2144e053-1631-4131-a340-484bf8e01d51` |
| 10 | `POST /v1/auth/token` | 200 | 40 | `qa-a166dcb5-8506-4b5a-b10c-8edc661203cb` |
| 11 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-09b45a92-98c7-478d-89a6-58c7c8fa7f7a` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-77203779-3bdd-40db-8028-ba3c9ed8c0df` |
| 13 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-9cff7dd1-04d1-4835-8159-59ca663c88ec` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-afe0a968-d7e0-4866-ab5d-2df053034bbf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c4ebe19d-c67d-4ca6-bdbb-e74e0b62ab92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4ebe19d-c67d-4ca6-bdbb-e74e0b62ab92
Content-Type: application/json

--- request body ---
{"handle":"qa-ee2472ef8651","displayName":"QA ee2472ef8651","password":"****","region":"eu"}

--- response: 201 in 540 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4ebe19d-c67d-4ca6-bdbb-e74e0b62ab92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-ee2472ef8651
X-Served-Region: eu
Content-Length: 181

{"id":"acc_431d8fa4-1545-4f62-8590-8159257ceede","handle":"qa-ee2472ef8651","displayName":"QA ee2472ef8651","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.098430174Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d542064b-50f6-4c49-9149-7bddefaf5bec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d542064b-50f6-4c49-9149-7bddefaf5bec
Content-Type: application/json

--- request body ---
{"handle":"qa-39c274834e7a","displayName":"QA 39c274834e7a","password":"****","region":"eu"}

--- response: 201 in 94 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d542064b-50f6-4c49-9149-7bddefaf5bec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-39c274834e7a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6446064d-5732-4930-9e3b-e6ae634fc189","handle":"qa-39c274834e7a","displayName":"QA 39c274834e7a","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.826490297Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-18893cd2-00b2-4607-805d-682c4bb1e16f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18893cd2-00b2-4607-805d-682c4bb1e16f
Content-Type: application/json

--- request body ---
{"handle":"qa-5f55ebbc03b9","displayName":"QA 5f55ebbc03b9","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-18893cd2-00b2-4607-805d-682c4bb1e16f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Location: /v1/accounts/qa-5f55ebbc03b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bfa893a6-bd62-4b5b-a353-b46e484e36b8","handle":"qa-5f55ebbc03b9","displayName":"QA 5f55ebbc03b9","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.922135310Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4b403e1d-5c95-4453-88fc-f496ffe7429b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b403e1d-5c95-4453-88fc-f496ffe7429b
Content-Type: application/json

--- request body ---
{"handle":"qa-ee2472ef8651","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b403e1d-5c95-4453-88fc-f496ffe7429b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_431d8fa4-1545-4f62-8590-8159257ceede"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-000e2d9c-c55f-444f-85f7-180af721cb4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-000e2d9c-c55f-444f-85f7-180af721cb4b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-39c274834e7a","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-000e2d9c-c55f-444f-85f7-180af721cb4b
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
Location: /v1/conversations/cnv_1a4060ee-21b4-486c-b9ef-4a88a19795c4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1a4060ee-21b4-486c-b9ef-4a88a19795c4","subject":"Error contract","status":"open","region":"eu","participants":["qa-ee2472ef8651","qa-39c274834e7a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.046771172Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-31fe2206-ad38-4178-bed4-38cf7b8fba72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31fe2206-ad38-4178-bed4-38cf7b8fba72
Content-Type: application/json

--- request body ---
{"handle":"qa-5f55ebbc03b9","password":"****"}

--- response: 200 in 91 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-31fe2206-ad38-4178-bed4-38cf7b8fba72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfa893a6-bd62-4b5b-a353-b46e484e36b8"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_1a4060ee-21b4-486c-b9ef-4a88a19795c4/read
correlation: qa-246bfea7-39af-40dd-961e-3994749c57d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-246bfea7-39af-40dd-961e-3994749c57d9
Content-Type: application/json

--- response: 403 in 54 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-246bfea7-39af-40dd-961e-3994749c57d9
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_1a4060ee-21b4-486c-b9ef-4a88a19795c4/read","correlationId":"qa-246bfea7-39af-40dd-961e-3994749c57d9"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad2092c7-eaf5-4acb-bdb5-a1a671513db9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad2092c7-eaf5-4acb-bdb5-a1a671513db9
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad2092c7-eaf5-4acb-bdb5-a1a671513db9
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
correlation: qa-2144e053-1631-4131-a340-484bf8e01d51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2144e053-1631-4131-a340-484bf8e01d51
Content-Type: application/json

--- request body ---
{"handle":"qa-5f55ebbc03b9","password":"****"}

--- response: 401 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2144e053-1631-4131-a340-484bf8e01d51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2144e053-1631-4131-a340-484bf8e01d51"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a166dcb5-8506-4b5a-b10c-8edc661203cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a166dcb5-8506-4b5a-b10c-8edc661203cb
Content-Type: application/json

--- request body ---
{"handle":"qa-39c274834e7a","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-a166dcb5-8506-4b5a-b10c-8edc661203cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6446064d-5732-4930-9e3b-e6ae634fc189"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09b45a92-98c7-478d-89a6-58c7c8fa7f7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09b45a92-98c7-478d-89a6-58c7c8fa7f7a
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09b45a92-98c7-478d-89a6-58c7c8fa7f7a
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
correlation: qa-77203779-3bdd-40db-8028-ba3c9ed8c0df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77203779-3bdd-40db-8028-ba3c9ed8c0df
Content-Type: application/json

--- request body ---
{"handle":"qa-39c274834e7a","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77203779-3bdd-40db-8028-ba3c9ed8c0df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77203779-3bdd-40db-8028-ba3c9ed8c0df"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9cff7dd1-04d1-4835-8159-59ca663c88ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cff7dd1-04d1-4835-8159-59ca663c88ec
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9cff7dd1-04d1-4835-8159-59ca663c88ec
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
correlation: qa-afe0a968-d7e0-4866-ab5d-2df053034bbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afe0a968-d7e0-4866-ab5d-2df053034bbf
Content-Type: application/json

--- request body ---
{"handle":"qa-ee2472ef8651","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afe0a968-d7e0-4866-ab5d-2df053034bbf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afe0a968-d7e0-4866-ab5d-2df053034bbf"}
```
