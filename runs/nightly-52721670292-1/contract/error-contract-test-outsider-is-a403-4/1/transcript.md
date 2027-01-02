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
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-78ae9e02-4642-49f1-88e8-b2b7ecca6899` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-c3df7947-5ba7-4770-89af-8d73d93c9906` |
| 3 | `POST /v1/accounts` | 201 | 28 | `qa-e0af045c-da67-47f5-ac5d-11fcbc0552a5` |
| 4 | `POST /v1/auth/token` | 200 | 35 | `qa-432a7349-33fa-45fb-b253-17a39ee5dac2` |
| 5 | `POST /v1/conversations` | 201 | 37 | `qa-c2111f35-50a0-4aae-a472-2819708fbabc` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-24eeebe2-464d-4b5c-b0c5-891a7b80b61b` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 26 | `qa-bf3334ae-390e-402a-a69c-f7f65ef4ff49` |
| 8 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-8d9241a4-fbf3-403b-ae6b-8b62f54a149c` |
| 9 | `POST /v1/auth/token` | 401 | 21 | `qa-8ab37f72-69c1-420d-b65a-e6e415328734` |
| 10 | `POST /v1/auth/token` | 200 | 30 | `qa-51dae25a-a2c2-435a-b31a-c8f9d1166602` |
| 11 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-5fdb0dc1-4700-4221-872a-82996804471b` |
| 12 | `POST /v1/auth/token` | 401 | 31 | `qa-dcecfea7-dd85-4b72-8de0-42f4a1c52980` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-0fc550a7-aa6d-4d8d-ae16-8ef5bea68031` |
| 14 | `POST /v1/auth/token` | 401 | 16 | `qa-a2040712-5cd4-4cb8-986d-069ba227e378` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-78ae9e02-4642-49f1-88e8-b2b7ecca6899

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78ae9e02-4642-49f1-88e8-b2b7ecca6899
Content-Type: application/json

--- request body ---
{"handle":"qa-fa8e03dacea5","displayName":"QA fa8e03dacea5","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-78ae9e02-4642-49f1-88e8-b2b7ecca6899
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 9
Location: /v1/accounts/qa-fa8e03dacea5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_403578c8-a83e-4f2b-9fbf-12969de4a427","handle":"qa-fa8e03dacea5","displayName":"QA fa8e03dacea5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.070636908Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c3df7947-5ba7-4770-89af-8d73d93c9906

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3df7947-5ba7-4770-89af-8d73d93c9906
Content-Type: application/json

--- request body ---
{"handle":"qa-dc1d4fa043c7","displayName":"QA dc1d4fa043c7","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3df7947-5ba7-4770-89af-8d73d93c9906
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 9
Location: /v1/accounts/qa-dc1d4fa043c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04b22ca3-a99a-4cda-8826-2d4b2fbb7b65","handle":"qa-dc1d4fa043c7","displayName":"QA dc1d4fa043c7","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.140812260Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-e0af045c-da67-47f5-ac5d-11fcbc0552a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0af045c-da67-47f5-ac5d-11fcbc0552a5
Content-Type: application/json

--- request body ---
{"handle":"qa-9645f39b3010","displayName":"QA 9645f39b3010","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0af045c-da67-47f5-ac5d-11fcbc0552a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 9
Location: /v1/accounts/qa-9645f39b3010
X-Served-Region: eu
Content-Length: 181

{"id":"acc_08319458-ac84-4dcc-afdc-6be54bd2b364","handle":"qa-9645f39b3010","displayName":"QA 9645f39b3010","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.201380341Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-432a7349-33fa-45fb-b253-17a39ee5dac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-432a7349-33fa-45fb-b253-17a39ee5dac2
Content-Type: application/json

--- request body ---
{"handle":"qa-fa8e03dacea5","password":"****"}

--- response: 200 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-432a7349-33fa-45fb-b253-17a39ee5dac2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_403578c8-a83e-4f2b-9fbf-12969de4a427"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c2111f35-50a0-4aae-a472-2819708fbabc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2111f35-50a0-4aae-a472-2819708fbabc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-dc1d4fa043c7","subject":"Error contract","message":"Hi"}

--- response: 201 in 37 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2111f35-50a0-4aae-a472-2819708fbabc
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
Location: /v1/conversations/cnv_7682568b-5410-4393-be28-2713543121e7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7682568b-5410-4393-be28-2713543121e7","subject":"Error contract","status":"open","region":"eu","participants":["qa-fa8e03dacea5","qa-dc1d4fa043c7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.268248871Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-24eeebe2-464d-4b5c-b0c5-891a7b80b61b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24eeebe2-464d-4b5c-b0c5-891a7b80b61b
Content-Type: application/json

--- request body ---
{"handle":"qa-9645f39b3010","password":"****"}

--- response: 200 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-24eeebe2-464d-4b5c-b0c5-891a7b80b61b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_08319458-ac84-4dcc-afdc-6be54bd2b364"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_7682568b-5410-4393-be28-2713543121e7/close
correlation: qa-bf3334ae-390e-402a-a69c-f7f65ef4ff49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf3334ae-390e-402a-a69c-f7f65ef4ff49
Content-Type: application/json

--- response: 403 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf3334ae-390e-402a-a69c-f7f65ef4ff49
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_7682568b-5410-4393-be28-2713543121e7/close","correlationId":"qa-bf3334ae-390e-402a-a69c-f7f65ef4ff49"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d9241a4-fbf3-403b-ae6b-8b62f54a149c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d9241a4-fbf3-403b-ae6b-8b62f54a149c
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d9241a4-fbf3-403b-ae6b-8b62f54a149c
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
correlation: qa-8ab37f72-69c1-420d-b65a-e6e415328734

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ab37f72-69c1-420d-b65a-e6e415328734
Content-Type: application/json

--- request body ---
{"handle":"qa-9645f39b3010","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ab37f72-69c1-420d-b65a-e6e415328734
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ab37f72-69c1-420d-b65a-e6e415328734"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-51dae25a-a2c2-435a-b31a-c8f9d1166602

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51dae25a-a2c2-435a-b31a-c8f9d1166602
Content-Type: application/json

--- request body ---
{"handle":"qa-dc1d4fa043c7","password":"****"}

--- response: 200 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-51dae25a-a2c2-435a-b31a-c8f9d1166602
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04b22ca3-a99a-4cda-8826-2d4b2fbb7b65"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5fdb0dc1-4700-4221-872a-82996804471b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fdb0dc1-4700-4221-872a-82996804471b
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5fdb0dc1-4700-4221-872a-82996804471b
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
correlation: qa-dcecfea7-dd85-4b72-8de0-42f4a1c52980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcecfea7-dd85-4b72-8de0-42f4a1c52980
Content-Type: application/json

--- request body ---
{"handle":"qa-dc1d4fa043c7","password":"****"}

--- response: 401 in 31 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dcecfea7-dd85-4b72-8de0-42f4a1c52980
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dcecfea7-dd85-4b72-8de0-42f4a1c52980"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0fc550a7-aa6d-4d8d-ae16-8ef5bea68031

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fc550a7-aa6d-4d8d-ae16-8ef5bea68031
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0fc550a7-aa6d-4d8d-ae16-8ef5bea68031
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
correlation: qa-a2040712-5cd4-4cb8-986d-069ba227e378

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2040712-5cd4-4cb8-986d-069ba227e378
Content-Type: application/json

--- request body ---
{"handle":"qa-fa8e03dacea5","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2040712-5cd4-4cb8-986d-069ba227e378
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2040712-5cd4-4cb8-986d-069ba227e378"}
```
