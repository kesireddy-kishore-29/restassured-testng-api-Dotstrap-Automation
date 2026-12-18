# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-f5bc2e51-0875-41b8-8522-071cb631a499` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-17dfcbbf-00e3-45bf-bc91-5c33d5f9a524` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-2b26bbc3-92f8-4781-b220-da9b298d9b0e` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-351bddd7-9db1-435b-88f3-1abb070242ef` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 9 | `qa-1f70345c-d9ec-4d9a-8813-ca9be097c747` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-0d6e7358-a85d-4a9b-8817-9faacfa4e3bc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-96383761-abe9-4f8c-a64b-978cc384e4ce` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-69e41ccc-aa6b-44b5-a9f7-fdeac1a91c39` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-9155a92a-557d-48b1-bf9b-abc7dbd2f27a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-e0764ee4-8f37-433e-941e-42a716790a8f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f5bc2e51-0875-41b8-8522-071cb631a499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5bc2e51-0875-41b8-8522-071cb631a499
Content-Type: application/json

--- request body ---
{"handle":"qa-095e004982fb","displayName":"QA 095e004982fb","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5bc2e51-0875-41b8-8522-071cb631a499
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
Location: /v1/accounts/qa-095e004982fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b7dd30f4-d25f-4cf4-814f-17b93db81583","handle":"qa-095e004982fb","displayName":"QA 095e004982fb","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.100949187Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-17dfcbbf-00e3-45bf-bc91-5c33d5f9a524

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17dfcbbf-00e3-45bf-bc91-5c33d5f9a524
Content-Type: application/json

--- request body ---
{"handle":"qa-ad807ba25006","displayName":"QA ad807ba25006","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-17dfcbbf-00e3-45bf-bc91-5c33d5f9a524
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Location: /v1/accounts/qa-ad807ba25006
X-Served-Region: eu
Content-Length: 181

{"id":"acc_38dfbdb7-426c-4d5b-8822-55d3b1433f38","handle":"qa-ad807ba25006","displayName":"QA ad807ba25006","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.141477001Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2b26bbc3-92f8-4781-b220-da9b298d9b0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b26bbc3-92f8-4781-b220-da9b298d9b0e
Content-Type: application/json

--- request body ---
{"handle":"qa-095e004982fb","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b26bbc3-92f8-4781-b220-da9b298d9b0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b7dd30f4-d25f-4cf4-814f-17b93db81583"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-351bddd7-9db1-435b-88f3-1abb070242ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-351bddd7-9db1-435b-88f3-1abb070242ef
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ad807ba25006","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-351bddd7-9db1-435b-88f3-1abb070242ef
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
Location: /v1/conversations/cnv_ba9a6e10-6a6b-4f89-bd8c-173f3e5a8d2b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ba9a6e10-6a6b-4f89-bd8c-173f3e5a8d2b","subject":"Error contract","status":"open","region":"eu","participants":["qa-095e004982fb","qa-ad807ba25006"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.251002947Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ba9a6e10-6a6b-4f89-bd8c-173f3e5a8d2b/messages
correlation: qa-1f70345c-d9ec-4d9a-8813-ca9be097c747

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 30057087-6bfd-4a43-942f-e1df1920ffa2
X-Correlation-Id: qa-1f70345c-d9ec-4d9a-8813-ca9be097c747
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f70345c-d9ec-4d9a-8813-ca9be097c747
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_ba9a6e10-6a6b-4f89-bd8c-173f3e5a8d2b/messages","correlationId":"qa-1f70345c-d9ec-4d9a-8813-ca9be097c747"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0d6e7358-a85d-4a9b-8817-9faacfa4e3bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d6e7358-a85d-4a9b-8817-9faacfa4e3bc
Content-Type: application/json

--- request body ---
{"handle":"qa-ad807ba25006","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d6e7358-a85d-4a9b-8817-9faacfa4e3bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_38dfbdb7-426c-4d5b-8822-55d3b1433f38"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-96383761-abe9-4f8c-a64b-978cc384e4ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96383761-abe9-4f8c-a64b-978cc384e4ce
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-96383761-abe9-4f8c-a64b-978cc384e4ce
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
correlation: qa-69e41ccc-aa6b-44b5-a9f7-fdeac1a91c39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69e41ccc-aa6b-44b5-a9f7-fdeac1a91c39
Content-Type: application/json

--- request body ---
{"handle":"qa-ad807ba25006","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69e41ccc-aa6b-44b5-a9f7-fdeac1a91c39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69e41ccc-aa6b-44b5-a9f7-fdeac1a91c39"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9155a92a-557d-48b1-bf9b-abc7dbd2f27a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9155a92a-557d-48b1-bf9b-abc7dbd2f27a
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9155a92a-557d-48b1-bf9b-abc7dbd2f27a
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
correlation: qa-e0764ee4-8f37-433e-941e-42a716790a8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0764ee4-8f37-433e-941e-42a716790a8f
Content-Type: application/json

--- request body ---
{"handle":"qa-095e004982fb","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0764ee4-8f37-433e-941e-42a716790a8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0764ee4-8f37-433e-941e-42a716790a8f"}
```
