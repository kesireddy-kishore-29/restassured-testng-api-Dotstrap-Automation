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
| 1 | `POST /v1/accounts` | 201 | 343 | `qa-1c355453-2e87-4341-a5d2-986c1d2e97a2` |
| 2 | `POST /v1/accounts` | 201 | 69 | `qa-bce25edb-afde-4959-aba1-9a15a8636816` |
| 3 | `POST /v1/accounts` | 201 | 17 | `qa-b9de7318-780c-420f-b073-7d5922abc763` |
| 4 | `POST /v1/auth/token` | 200 | 12 | `qa-e58a2a95-3274-44d4-89d0-33a398db2d27` |
| 5 | `POST /v1/conversations` | 201 | 41 | `qa-c2b45953-1c3e-40ec-a795-16a5d5dde43f` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-a15af2e7-1b10-4ea5-8c31-51d50c4b5303` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 23 | `qa-af3ff04c-cb23-4427-9335-dba24bea39ef` |
| 8 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-57498309-a713-4907-a405-0af57e05261c` |
| 9 | `POST /v1/auth/token` | 401 | 23 | `qa-24a68b1e-94b1-462b-aa6e-b0ced3f7d22b` |
| 10 | `POST /v1/auth/token` | 200 | 19 | `qa-8034c9a7-ef08-4640-a35e-7a0cdf0538d0` |
| 11 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-2185e1e0-722d-4a88-a81d-57eff84dffe3` |
| 12 | `POST /v1/auth/token` | 401 | 38 | `qa-d4019d30-0492-40d3-8270-79d3bb5979d4` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-13ac3426-5ec3-4756-a483-9d64f40e41c9` |
| 14 | `POST /v1/auth/token` | 401 | 20 | `qa-8641e52d-c6d8-45dd-8236-5c0b8c4966b6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1c355453-2e87-4341-a5d2-986c1d2e97a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c355453-2e87-4341-a5d2-986c1d2e97a2
Content-Type: application/json

--- request body ---
{"handle":"qa-60dfb77261dd","displayName":"QA 60dfb77261dd","password":"****","region":"eu"}

--- response: 201 in 343 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c355453-2e87-4341-a5d2-986c1d2e97a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-60dfb77261dd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6a3afa5-5dac-4ac8-aeef-953a4779cd51","handle":"qa-60dfb77261dd","displayName":"QA 60dfb77261dd","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.000096359Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bce25edb-afde-4959-aba1-9a15a8636816

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bce25edb-afde-4959-aba1-9a15a8636816
Content-Type: application/json

--- request body ---
{"handle":"qa-998b585623f8","displayName":"QA 998b585623f8","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-bce25edb-afde-4959-aba1-9a15a8636816
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-998b585623f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_066ce953-8671-40c9-95e4-62b72f2a8878","handle":"qa-998b585623f8","displayName":"QA 998b585623f8","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.375552593Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-b9de7318-780c-420f-b073-7d5922abc763

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9de7318-780c-420f-b073-7d5922abc763
Content-Type: application/json

--- request body ---
{"handle":"qa-6d1ef5d3abb8","displayName":"QA 6d1ef5d3abb8","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9de7318-780c-420f-b073-7d5922abc763
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-6d1ef5d3abb8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_72ffd83a-3ff1-4e97-820d-d201005e874a","handle":"qa-6d1ef5d3abb8","displayName":"QA 6d1ef5d3abb8","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.434882677Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e58a2a95-3274-44d4-89d0-33a398db2d27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e58a2a95-3274-44d4-89d0-33a398db2d27
Content-Type: application/json

--- request body ---
{"handle":"qa-60dfb77261dd","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-e58a2a95-3274-44d4-89d0-33a398db2d27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6a3afa5-5dac-4ac8-aeef-953a4779cd51"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c2b45953-1c3e-40ec-a795-16a5d5dde43f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2b45953-1c3e-40ec-a795-16a5d5dde43f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-998b585623f8","subject":"Error contract","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2b45953-1c3e-40ec-a795-16a5d5dde43f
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
Location: /v1/conversations/cnv_0d34a56d-aa77-490f-9814-2c0e9e283866
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0d34a56d-aa77-490f-9814-2c0e9e283866","subject":"Error contract","status":"open","region":"eu","participants":["qa-60dfb77261dd","qa-998b585623f8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.534640475Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a15af2e7-1b10-4ea5-8c31-51d50c4b5303

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a15af2e7-1b10-4ea5-8c31-51d50c4b5303
Content-Type: application/json

--- request body ---
{"handle":"qa-6d1ef5d3abb8","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-a15af2e7-1b10-4ea5-8c31-51d50c4b5303
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_72ffd83a-3ff1-4e97-820d-d201005e874a"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_0d34a56d-aa77-490f-9814-2c0e9e283866/read
correlation: qa-af3ff04c-cb23-4427-9335-dba24bea39ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af3ff04c-cb23-4427-9335-dba24bea39ef
Content-Type: application/json

--- response: 403 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af3ff04c-cb23-4427-9335-dba24bea39ef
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_0d34a56d-aa77-490f-9814-2c0e9e283866/read","correlationId":"qa-af3ff04c-cb23-4427-9335-dba24bea39ef"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-57498309-a713-4907-a405-0af57e05261c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57498309-a713-4907-a405-0af57e05261c
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-57498309-a713-4907-a405-0af57e05261c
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
correlation: qa-24a68b1e-94b1-462b-aa6e-b0ced3f7d22b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24a68b1e-94b1-462b-aa6e-b0ced3f7d22b
Content-Type: application/json

--- request body ---
{"handle":"qa-6d1ef5d3abb8","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24a68b1e-94b1-462b-aa6e-b0ced3f7d22b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-24a68b1e-94b1-462b-aa6e-b0ced3f7d22b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8034c9a7-ef08-4640-a35e-7a0cdf0538d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8034c9a7-ef08-4640-a35e-7a0cdf0538d0
Content-Type: application/json

--- request body ---
{"handle":"qa-998b585623f8","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-8034c9a7-ef08-4640-a35e-7a0cdf0538d0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_066ce953-8671-40c9-95e4-62b72f2a8878"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2185e1e0-722d-4a88-a81d-57eff84dffe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2185e1e0-722d-4a88-a81d-57eff84dffe3
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2185e1e0-722d-4a88-a81d-57eff84dffe3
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
correlation: qa-d4019d30-0492-40d3-8270-79d3bb5979d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4019d30-0492-40d3-8270-79d3bb5979d4
Content-Type: application/json

--- request body ---
{"handle":"qa-998b585623f8","password":"****"}

--- response: 401 in 38 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4019d30-0492-40d3-8270-79d3bb5979d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4019d30-0492-40d3-8270-79d3bb5979d4"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-13ac3426-5ec3-4756-a483-9d64f40e41c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13ac3426-5ec3-4756-a483-9d64f40e41c9
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-13ac3426-5ec3-4756-a483-9d64f40e41c9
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
correlation: qa-8641e52d-c6d8-45dd-8236-5c0b8c4966b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8641e52d-c6d8-45dd-8236-5c0b8c4966b6
Content-Type: application/json

--- request body ---
{"handle":"qa-60dfb77261dd","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8641e52d-c6d8-45dd-8236-5c0b8c4966b6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8641e52d-c6d8-45dd-8236-5c0b8c4966b6"}
```
