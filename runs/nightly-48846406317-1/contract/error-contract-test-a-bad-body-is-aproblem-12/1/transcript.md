# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-66fde031-5f68-483a-a291-67279b29bfee` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-9655ac1a-012d-445c-8249-ae818dbd6c96` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-3d6d4729-aa14-4153-8a15-282155a8b0b9` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-497e025e-4d3c-4226-954f-9806b23134ec` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 40 | `qa-8a142616-6b39-40fb-b397-0b36b8231ee7` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-a7df4dfd-6c5a-49f7-b79a-939661df624f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-233dbbb2-aa1f-4cf2-9e68-1a72fb5a39e9` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-a3e46f64-e5e4-45aa-a67a-6220a06c04ca` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-b2663750-a936-43d7-9932-92bb85de54f5` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-8a7a5ea7-01a6-4170-97ba-ee15be3ffce9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-66fde031-5f68-483a-a291-67279b29bfee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66fde031-5f68-483a-a291-67279b29bfee
Content-Type: application/json

--- request body ---
{"handle":"qa-7d94a5e088ba","displayName":"QA 7d94a5e088ba","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-66fde031-5f68-483a-a291-67279b29bfee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 6
Location: /v1/accounts/qa-7d94a5e088ba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c7110a0a-4f86-404a-b9dd-f44dd7d6bd35","handle":"qa-7d94a5e088ba","displayName":"QA 7d94a5e088ba","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.577606985Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9655ac1a-012d-445c-8249-ae818dbd6c96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9655ac1a-012d-445c-8249-ae818dbd6c96
Content-Type: application/json

--- request body ---
{"handle":"qa-afc60741f869","displayName":"QA afc60741f869","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9655ac1a-012d-445c-8249-ae818dbd6c96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Location: /v1/accounts/qa-afc60741f869
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48f0a135-466f-4db4-aa00-e9dbffe9a4f5","handle":"qa-afc60741f869","displayName":"QA afc60741f869","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.626491383Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3d6d4729-aa14-4153-8a15-282155a8b0b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d6d4729-aa14-4153-8a15-282155a8b0b9
Content-Type: application/json

--- request body ---
{"handle":"qa-7d94a5e088ba","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d6d4729-aa14-4153-8a15-282155a8b0b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c7110a0a-4f86-404a-b9dd-f44dd7d6bd35"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-497e025e-4d3c-4226-954f-9806b23134ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-497e025e-4d3c-4226-954f-9806b23134ec
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-afc60741f869","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-497e025e-4d3c-4226-954f-9806b23134ec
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
Location: /v1/conversations/cnv_30ded61a-123f-4b3d-a708-97bb4fe33d51
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_30ded61a-123f-4b3d-a708-97bb4fe33d51","subject":"Error contract","status":"open","region":"eu","participants":["qa-7d94a5e088ba","qa-afc60741f869"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.714006343Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_30ded61a-123f-4b3d-a708-97bb4fe33d51/messages
correlation: qa-8a142616-6b39-40fb-b397-0b36b8231ee7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a142616-6b39-40fb-b397-0b36b8231ee7
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 40 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a142616-6b39-40fb-b397-0b36b8231ee7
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_30ded61a-123f-4b3d-a708-97bb4fe33d51/messages","correlationId":"qa-8a142616-6b39-40fb-b397-0b36b8231ee7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a7df4dfd-6c5a-49f7-b79a-939661df624f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7df4dfd-6c5a-49f7-b79a-939661df624f
Content-Type: application/json

--- request body ---
{"handle":"qa-afc60741f869","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7df4dfd-6c5a-49f7-b79a-939661df624f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48f0a135-466f-4db4-aa00-e9dbffe9a4f5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-233dbbb2-aa1f-4cf2-9e68-1a72fb5a39e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-233dbbb2-aa1f-4cf2-9e68-1a72fb5a39e9
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-233dbbb2-aa1f-4cf2-9e68-1a72fb5a39e9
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-a3e46f64-e5e4-45aa-a67a-6220a06c04ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3e46f64-e5e4-45aa-a67a-6220a06c04ca
Content-Type: application/json

--- request body ---
{"handle":"qa-afc60741f869","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3e46f64-e5e4-45aa-a67a-6220a06c04ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a3e46f64-e5e4-45aa-a67a-6220a06c04ca"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b2663750-a936-43d7-9932-92bb85de54f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2663750-a936-43d7-9932-92bb85de54f5
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b2663750-a936-43d7-9932-92bb85de54f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8a7a5ea7-01a6-4170-97ba-ee15be3ffce9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a7a5ea7-01a6-4170-97ba-ee15be3ffce9
Content-Type: application/json

--- request body ---
{"handle":"qa-7d94a5e088ba","password":"****"}

--- response: 401 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a7a5ea7-01a6-4170-97ba-ee15be3ffce9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a7a5ea7-01a6-4170-97ba-ee15be3ffce9"}
```
