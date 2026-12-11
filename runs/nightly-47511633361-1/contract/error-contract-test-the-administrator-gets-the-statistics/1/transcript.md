# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-0bfda734-d413-4ecd-bde2-f33aafb14a7d` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-4c2b1403-b104-497b-8e41-238f95bf2687` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-0bbdac95-9681-4441-b505-2b8d49a53f97` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-87df3b41-84b6-4603-94c5-eeedb427204a` |
| 5 | `POST /v1/auth/token` | 200 | 23 | `qa-9eb0676c-78bd-4ac1-980d-b06d5d311c55` |
| 6 | `GET /v1/admin/stats` | 200 | 24 | `qa-e9de2f1f-003a-4861-a35f-02909ae1c434` |
| 7 | `POST /v1/auth/token` | 200 | 24 | `qa-64b68e0d-c54f-42e3-b751-fa7324f0c029` |
| 8 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-4739c0bc-e42b-4e68-9d35-38ed35ef3e07` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-39333479-00f3-40a3-aaf0-bf122a90decd` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-591224b5-a871-47f4-8650-103e8fd42eab` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-18894065-05f2-46ea-abad-f66758bfc3b2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0bfda734-d413-4ecd-bde2-f33aafb14a7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bfda734-d413-4ecd-bde2-f33aafb14a7d
Content-Type: application/json

--- request body ---
{"handle":"qa-bacafd4c25e5","displayName":"QA bacafd4c25e5","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bfda734-d413-4ecd-bde2-f33aafb14a7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 7
Location: /v1/accounts/qa-bacafd4c25e5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c23b3d04-e956-41db-8b29-a09ce604fb93","handle":"qa-bacafd4c25e5","displayName":"QA bacafd4c25e5","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.980831656Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4c2b1403-b104-497b-8e41-238f95bf2687

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c2b1403-b104-497b-8e41-238f95bf2687
Content-Type: application/json

--- request body ---
{"handle":"qa-64f3dbb9fb54","displayName":"QA 64f3dbb9fb54","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c2b1403-b104-497b-8e41-238f95bf2687
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Location: /v1/accounts/qa-64f3dbb9fb54
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c7e04a03-f19d-44f7-be65-2056a0cef842","handle":"qa-64f3dbb9fb54","displayName":"QA 64f3dbb9fb54","region":"eu","role":"user","createdAt":"2026-12-05T10:53:51.004007223Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0bbdac95-9681-4441-b505-2b8d49a53f97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bbdac95-9681-4441-b505-2b8d49a53f97
Content-Type: application/json

--- request body ---
{"handle":"qa-bacafd4c25e5","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bbdac95-9681-4441-b505-2b8d49a53f97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c23b3d04-e956-41db-8b29-a09ce604fb93"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-87df3b41-84b6-4603-94c5-eeedb427204a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87df3b41-84b6-4603-94c5-eeedb427204a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-64f3dbb9fb54","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-87df3b41-84b6-4603-94c5-eeedb427204a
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
Location: /v1/conversations/cnv_7cfe4649-58dd-4640-8bcf-adf0fc612b3d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7cfe4649-58dd-4640-8bcf-adf0fc612b3d","subject":"Error contract","status":"open","region":"eu","participants":["qa-bacafd4c25e5","qa-64f3dbb9fb54"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:51.077279819Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9eb0676c-78bd-4ac1-980d-b06d5d311c55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9eb0676c-78bd-4ac1-980d-b06d5d311c55
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9eb0676c-78bd-4ac1-980d-b06d5d311c55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1779d9d6-7c98-447c-acab-e91d35e878e7"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-e9de2f1f-003a-4861-a35f-02909ae1c434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9de2f1f-003a-4861-a35f-02909ae1c434
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9de2f1f-003a-4861-a35f-02909ae1c434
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
Content-Length: 46

{"accounts":5,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-64b68e0d-c54f-42e3-b751-fa7324f0c029

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64b68e0d-c54f-42e3-b751-fa7324f0c029
Content-Type: application/json

--- request body ---
{"handle":"qa-64f3dbb9fb54","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-64b68e0d-c54f-42e3-b751-fa7324f0c029
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c7e04a03-f19d-44f7-be65-2056a0cef842"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4739c0bc-e42b-4e68-9d35-38ed35ef3e07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4739c0bc-e42b-4e68-9d35-38ed35ef3e07
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4739c0bc-e42b-4e68-9d35-38ed35ef3e07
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-39333479-00f3-40a3-aaf0-bf122a90decd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39333479-00f3-40a3-aaf0-bf122a90decd
Content-Type: application/json

--- request body ---
{"handle":"qa-64f3dbb9fb54","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39333479-00f3-40a3-aaf0-bf122a90decd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-39333479-00f3-40a3-aaf0-bf122a90decd"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-591224b5-a871-47f4-8650-103e8fd42eab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-591224b5-a871-47f4-8650-103e8fd42eab
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-591224b5-a871-47f4-8650-103e8fd42eab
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-18894065-05f2-46ea-abad-f66758bfc3b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18894065-05f2-46ea-abad-f66758bfc3b2
Content-Type: application/json

--- request body ---
{"handle":"qa-bacafd4c25e5","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18894065-05f2-46ea-abad-f66758bfc3b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18894065-05f2-46ea-abad-f66758bfc3b2"}
```
