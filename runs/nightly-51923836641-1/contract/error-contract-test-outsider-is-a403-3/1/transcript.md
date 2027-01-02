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
| 1 | `POST /v1/accounts` | 201 | 512 | `qa-b5b29188-02a3-4ac5-85df-24ec8acfdf5c` |
| 2 | `POST /v1/accounts` | 201 | 69 | `qa-b5f56dc7-77c7-4672-be6a-6ba129208d8f` |
| 3 | `POST /v1/accounts` | 201 | 38 | `qa-c6e5f881-64c4-49cc-81f9-a726f6c0135e` |
| 4 | `POST /v1/auth/token` | 200 | 38 | `qa-dbd673ac-45fe-4a38-bfd5-35772192d168` |
| 5 | `POST /v1/conversations` | 201 | 71 | `qa-e8741823-0c19-47b3-bed6-80c47f2535e3` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-99ec94b0-87b1-4a08-8231-b23b87035c71` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 14 | `qa-6680b793-dc21-42d5-95e2-cea579e5b6d4` |
| 8 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-f3a22a3e-c944-422c-876c-c270f3216c76` |
| 9 | `POST /v1/auth/token` | 401 | 22 | `qa-dc4e45ff-3b7e-40f4-86ec-fc609d45ce74` |
| 10 | `POST /v1/auth/token` | 200 | 23 | `qa-246261b5-3672-4df2-b1a4-758f2d395cc2` |
| 11 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-08381453-b5c8-4475-8121-963a6e1744e6` |
| 12 | `POST /v1/auth/token` | 401 | 15 | `qa-3ff5148d-0599-4b90-b8d6-662791f4ef9f` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-6a1fb32b-4f63-4c15-b8f8-569702402d88` |
| 14 | `POST /v1/auth/token` | 401 | 32 | `qa-e65f05f0-272f-46a1-a86e-b9d84ba8cca6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5b29188-02a3-4ac5-85df-24ec8acfdf5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5b29188-02a3-4ac5-85df-24ec8acfdf5c
Content-Type: application/json

--- request body ---
{"handle":"qa-de4175018124","displayName":"QA de4175018124","password":"****","region":"eu"}

--- response: 201 in 512 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5b29188-02a3-4ac5-85df-24ec8acfdf5c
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
Location: /v1/accounts/qa-de4175018124
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2511aa46-a7e7-4672-ac2b-b70e5a808be1","handle":"qa-de4175018124","displayName":"QA de4175018124","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.708855566Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b5f56dc7-77c7-4672-be6a-6ba129208d8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5f56dc7-77c7-4672-be6a-6ba129208d8f
Content-Type: application/json

--- request body ---
{"handle":"qa-94abf5a52357","displayName":"QA 94abf5a52357","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5f56dc7-77c7-4672-be6a-6ba129208d8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-94abf5a52357
X-Served-Region: eu
Content-Length: 181

{"id":"acc_002114aa-76bf-4601-9135-9e79da306115","handle":"qa-94abf5a52357","displayName":"QA 94abf5a52357","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.205211779Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c6e5f881-64c4-49cc-81f9-a726f6c0135e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6e5f881-64c4-49cc-81f9-a726f6c0135e
Content-Type: application/json

--- request body ---
{"handle":"qa-e96283298e86","displayName":"QA e96283298e86","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6e5f881-64c4-49cc-81f9-a726f6c0135e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-e96283298e86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6a767c1-59e7-43b8-ae9e-747ba172f76a","handle":"qa-e96283298e86","displayName":"QA e96283298e86","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.291264462Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-dbd673ac-45fe-4a38-bfd5-35772192d168

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbd673ac-45fe-4a38-bfd5-35772192d168
Content-Type: application/json

--- request body ---
{"handle":"qa-de4175018124","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbd673ac-45fe-4a38-bfd5-35772192d168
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2511aa46-a7e7-4672-ac2b-b70e5a808be1"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e8741823-0c19-47b3-bed6-80c47f2535e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8741823-0c19-47b3-bed6-80c47f2535e3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-94abf5a52357","subject":"Error contract","message":"Hi"}

--- response: 201 in 71 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8741823-0c19-47b3-bed6-80c47f2535e3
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
Location: /v1/conversations/cnv_4d34df2e-3962-4a10-aec6-de80591b7411
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4d34df2e-3962-4a10-aec6-de80591b7411","subject":"Error contract","status":"open","region":"eu","participants":["qa-de4175018124","qa-94abf5a52357"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.472616289Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-99ec94b0-87b1-4a08-8231-b23b87035c71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99ec94b0-87b1-4a08-8231-b23b87035c71
Content-Type: application/json

--- request body ---
{"handle":"qa-e96283298e86","password":"****"}

--- response: 200 in 48 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-99ec94b0-87b1-4a08-8231-b23b87035c71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6a767c1-59e7-43b8-ae9e-747ba172f76a"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_4d34df2e-3962-4a10-aec6-de80591b7411/read
correlation: qa-6680b793-dc21-42d5-95e2-cea579e5b6d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6680b793-dc21-42d5-95e2-cea579e5b6d4
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6680b793-dc21-42d5-95e2-cea579e5b6d4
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4d34df2e-3962-4a10-aec6-de80591b7411/read","correlationId":"qa-6680b793-dc21-42d5-95e2-cea579e5b6d4"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3a22a3e-c944-422c-876c-c270f3216c76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3a22a3e-c944-422c-876c-c270f3216c76
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3a22a3e-c944-422c-876c-c270f3216c76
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
correlation: qa-dc4e45ff-3b7e-40f4-86ec-fc609d45ce74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc4e45ff-3b7e-40f4-86ec-fc609d45ce74
Content-Type: application/json

--- request body ---
{"handle":"qa-e96283298e86","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc4e45ff-3b7e-40f4-86ec-fc609d45ce74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc4e45ff-3b7e-40f4-86ec-fc609d45ce74"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-246261b5-3672-4df2-b1a4-758f2d395cc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-246261b5-3672-4df2-b1a4-758f2d395cc2
Content-Type: application/json

--- request body ---
{"handle":"qa-94abf5a52357","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-246261b5-3672-4df2-b1a4-758f2d395cc2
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_002114aa-76bf-4601-9135-9e79da306115"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-08381453-b5c8-4475-8121-963a6e1744e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08381453-b5c8-4475-8121-963a6e1744e6
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-08381453-b5c8-4475-8121-963a6e1744e6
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
correlation: qa-3ff5148d-0599-4b90-b8d6-662791f4ef9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ff5148d-0599-4b90-b8d6-662791f4ef9f
Content-Type: application/json

--- request body ---
{"handle":"qa-94abf5a52357","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ff5148d-0599-4b90-b8d6-662791f4ef9f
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ff5148d-0599-4b90-b8d6-662791f4ef9f"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a1fb32b-4f63-4c15-b8f8-569702402d88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a1fb32b-4f63-4c15-b8f8-569702402d88
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a1fb32b-4f63-4c15-b8f8-569702402d88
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
correlation: qa-e65f05f0-272f-46a1-a86e-b9d84ba8cca6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e65f05f0-272f-46a1-a86e-b9d84ba8cca6
Content-Type: application/json

--- request body ---
{"handle":"qa-de4175018124","password":"****"}

--- response: 401 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e65f05f0-272f-46a1-a86e-b9d84ba8cca6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e65f05f0-272f-46a1-a86e-b9d84ba8cca6"}
```
