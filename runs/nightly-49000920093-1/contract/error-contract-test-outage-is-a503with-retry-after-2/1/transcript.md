# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-ab594541-64b3-416c-a0fe-8abe20574f17` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-75f4b64e-fc81-4332-840c-ea1e1d301fe9` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-5713fb7e-fcb6-4aa2-8b0c-78af7b74c7bd` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-a3c3b311-3151-40ee-9d45-069aba663e39` |
| 5 | `GET /v1/accounts/me` | 503 | 26 | `qa-c9e5e62b-8b51-44ad-95bd-3f464e76c81a` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-4c5efa88-7260-438f-839a-13c34e604095` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-1759c29e-088e-46b4-8021-2ff09477be0b` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-bf93a86b-3e69-46c8-9dde-224a1d489e60` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-28d1a8bc-6321-4ab3-bcea-a73619c6e739` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-fe8b4b6e-0841-4b09-81d6-cf4852527ecb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ab594541-64b3-416c-a0fe-8abe20574f17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab594541-64b3-416c-a0fe-8abe20574f17
Content-Type: application/json

--- request body ---
{"handle":"qa-e4b803e3d29a","displayName":"QA e4b803e3d29a","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab594541-64b3-416c-a0fe-8abe20574f17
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
Location: /v1/accounts/qa-e4b803e3d29a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b84a498e-8e84-48c4-8d53-eb420df7b450","handle":"qa-e4b803e3d29a","displayName":"QA e4b803e3d29a","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.608569624Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-75f4b64e-fc81-4332-840c-ea1e1d301fe9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75f4b64e-fc81-4332-840c-ea1e1d301fe9
Content-Type: application/json

--- request body ---
{"handle":"qa-b4ec95229bbe","displayName":"QA b4ec95229bbe","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-75f4b64e-fc81-4332-840c-ea1e1d301fe9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Location: /v1/accounts/qa-b4ec95229bbe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_97db19c1-679b-4d6a-aec9-a58ad1011c67","handle":"qa-b4ec95229bbe","displayName":"QA b4ec95229bbe","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.660602625Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5713fb7e-fcb6-4aa2-8b0c-78af7b74c7bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5713fb7e-fcb6-4aa2-8b0c-78af7b74c7bd
Content-Type: application/json

--- request body ---
{"handle":"qa-e4b803e3d29a","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-5713fb7e-fcb6-4aa2-8b0c-78af7b74c7bd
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b84a498e-8e84-48c4-8d53-eb420df7b450"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a3c3b311-3151-40ee-9d45-069aba663e39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3c3b311-3151-40ee-9d45-069aba663e39
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b4ec95229bbe","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3c3b311-3151-40ee-9d45-069aba663e39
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
Location: /v1/conversations/cnv_8c73b6b1-3cc1-4ff9-8537-61b85f82971b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8c73b6b1-3cc1-4ff9-8537-61b85f82971b","subject":"Error contract","status":"open","region":"eu","participants":["qa-e4b803e3d29a","qa-b4ec95229bbe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.760933312Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9e5e62b-8b51-44ad-95bd-3f464e76c81a

--- request headers ---
Accept: application/json
X-Fault-Key: ac55fae4-6760-4c17-8a27-04b9f9ed2152
X-Fault: unavailable-once
X-Correlation-Id: qa-c9e5e62b-8b51-44ad-95bd-3f464e76c81a
Content-Type: application/json

--- response: 503 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9e5e62b-8b51-44ad-95bd-3f464e76c81a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-c9e5e62b-8b51-44ad-95bd-3f464e76c81a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4c5efa88-7260-438f-839a-13c34e604095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c5efa88-7260-438f-839a-13c34e604095
Content-Type: application/json

--- request body ---
{"handle":"qa-b4ec95229bbe","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c5efa88-7260-438f-839a-13c34e604095
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97db19c1-679b-4d6a-aec9-a58ad1011c67"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1759c29e-088e-46b4-8021-2ff09477be0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1759c29e-088e-46b4-8021-2ff09477be0b
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1759c29e-088e-46b4-8021-2ff09477be0b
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
correlation: qa-bf93a86b-3e69-46c8-9dde-224a1d489e60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf93a86b-3e69-46c8-9dde-224a1d489e60
Content-Type: application/json

--- request body ---
{"handle":"qa-b4ec95229bbe","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf93a86b-3e69-46c8-9dde-224a1d489e60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bf93a86b-3e69-46c8-9dde-224a1d489e60"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28d1a8bc-6321-4ab3-bcea-a73619c6e739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28d1a8bc-6321-4ab3-bcea-a73619c6e739
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28d1a8bc-6321-4ab3-bcea-a73619c6e739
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fe8b4b6e-0841-4b09-81d6-cf4852527ecb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe8b4b6e-0841-4b09-81d6-cf4852527ecb
Content-Type: application/json

--- request body ---
{"handle":"qa-e4b803e3d29a","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe8b4b6e-0841-4b09-81d6-cf4852527ecb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe8b4b6e-0841-4b09-81d6-cf4852527ecb"}
```
