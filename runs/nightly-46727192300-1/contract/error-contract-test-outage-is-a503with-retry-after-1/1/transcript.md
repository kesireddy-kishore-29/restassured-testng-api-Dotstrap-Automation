# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-1516254f-6c41-40d7-ac31-1550d6686fe2` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-7dc4f316-a029-4280-9c36-ea02b9ffe068` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-981eb471-d38a-4412-bdb6-b3139e26374c` |
| 4 | `POST /v1/conversations` | 201 | 47 | `qa-c1b41951-6939-4798-a714-4c76ea2d6269` |
| 5 | `POST /v1/accounts` | 503 | 22 | `qa-1ba1c5d5-2971-41bc-bf21-bf42a436ce8c` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-08a314ee-c4e8-4ffa-a5e5-0b3221f6213a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-b2f8aaea-3bb6-4a25-b143-ade7e29af53c` |
| 8 | `POST /v1/auth/token` | 401 | 39 | `qa-2397dbda-09b5-40c0-92a9-3ed57ad3b4d9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-9c4be00e-b8fc-4585-a027-7f92b6ca751d` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-623702ca-7778-4f60-a98b-b2b320270aae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1516254f-6c41-40d7-ac31-1550d6686fe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1516254f-6c41-40d7-ac31-1550d6686fe2
Content-Type: application/json

--- request body ---
{"handle":"qa-94a9730f2767","displayName":"QA 94a9730f2767","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-1516254f-6c41-40d7-ac31-1550d6686fe2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-94a9730f2767
X-Served-Region: eu
Content-Length: 181

{"id":"acc_27457452-260f-4610-8057-a4a5ae3b0fe1","handle":"qa-94a9730f2767","displayName":"QA 94a9730f2767","region":"eu","role":"user","createdAt":"2026-12-01T19:31:39.980152596Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7dc4f316-a029-4280-9c36-ea02b9ffe068

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dc4f316-a029-4280-9c36-ea02b9ffe068
Content-Type: application/json

--- request body ---
{"handle":"qa-037fbdb176a3","displayName":"QA 037fbdb176a3","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dc4f316-a029-4280-9c36-ea02b9ffe068
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Location: /v1/accounts/qa-037fbdb176a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c7a30da7-50c9-40c0-833b-6f0de848e4f0","handle":"qa-037fbdb176a3","displayName":"QA 037fbdb176a3","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.034854713Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-981eb471-d38a-4412-bdb6-b3139e26374c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-981eb471-d38a-4412-bdb6-b3139e26374c
Content-Type: application/json

--- request body ---
{"handle":"qa-94a9730f2767","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-981eb471-d38a-4412-bdb6-b3139e26374c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27457452-260f-4610-8057-a4a5ae3b0fe1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c1b41951-6939-4798-a714-4c76ea2d6269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1b41951-6939-4798-a714-4c76ea2d6269
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-037fbdb176a3","subject":"Error contract","message":"Hi"}

--- response: 201 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1b41951-6939-4798-a714-4c76ea2d6269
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
Location: /v1/conversations/cnv_d6953d94-84be-4d75-9482-48a9bbee5aea
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d6953d94-84be-4d75-9482-48a9bbee5aea","subject":"Error contract","status":"open","region":"eu","participants":["qa-94a9730f2767","qa-037fbdb176a3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.193458606Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-1ba1c5d5-2971-41bc-bf21-bf42a436ce8c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ffc67db3-c87a-4621-a153-177ccdde0bb5
X-Correlation-Id: qa-1ba1c5d5-2971-41bc-bf21-bf42a436ce8c
Content-Type: application/json

--- request body ---
{"handle":"qa-22b73edc72e3","displayName":"QA 22b73edc72e3","password":"****","region":"eu"}

--- response: 503 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ba1c5d5-2971-41bc-bf21-bf42a436ce8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-1ba1c5d5-2971-41bc-bf21-bf42a436ce8c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-08a314ee-c4e8-4ffa-a5e5-0b3221f6213a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08a314ee-c4e8-4ffa-a5e5-0b3221f6213a
Content-Type: application/json

--- request body ---
{"handle":"qa-037fbdb176a3","password":"****"}

--- response: 200 in 63 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-08a314ee-c4e8-4ffa-a5e5-0b3221f6213a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c7a30da7-50c9-40c0-833b-6f0de848e4f0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b2f8aaea-3bb6-4a25-b143-ade7e29af53c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2f8aaea-3bb6-4a25-b143-ade7e29af53c
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b2f8aaea-3bb6-4a25-b143-ade7e29af53c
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
correlation: qa-2397dbda-09b5-40c0-92a9-3ed57ad3b4d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2397dbda-09b5-40c0-92a9-3ed57ad3b4d9
Content-Type: application/json

--- request body ---
{"handle":"qa-037fbdb176a3","password":"****"}

--- response: 401 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2397dbda-09b5-40c0-92a9-3ed57ad3b4d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2397dbda-09b5-40c0-92a9-3ed57ad3b4d9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9c4be00e-b8fc-4585-a027-7f92b6ca751d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c4be00e-b8fc-4585-a027-7f92b6ca751d
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9c4be00e-b8fc-4585-a027-7f92b6ca751d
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-623702ca-7778-4f60-a98b-b2b320270aae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-623702ca-7778-4f60-a98b-b2b320270aae
Content-Type: application/json

--- request body ---
{"handle":"qa-94a9730f2767","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-623702ca-7778-4f60-a98b-b2b320270aae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-623702ca-7778-4f60-a98b-b2b320270aae"}
```
