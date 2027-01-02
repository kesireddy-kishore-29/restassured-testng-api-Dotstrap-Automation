# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-dc3f0788-ff8c-4a55-b37d-da7b4be74153` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-d5645a01-f712-4cb3-b3f2-077c99b4ed2d` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-f07aac93-b393-4a0c-9fef-1b53987dd28c` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-902aff9f-af44-4239-8139-bc6baea50c34` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 35 | `qa-c1f52f4b-6163-47fc-a721-9fb663e45c45` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-c9a60fc8-bd86-4674-8846-59d2c3bfd221` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e84ba88a-8591-4c2e-9aa4-900cc2c17ad8` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-6927f2ae-da57-4339-a08f-ec0f5774a2a3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-5b9ebceb-8c30-46d8-b55d-81181e247d48` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-fe8a905c-3a7e-428a-aa07-d4a1efeaaf97` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc3f0788-ff8c-4a55-b37d-da7b4be74153

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc3f0788-ff8c-4a55-b37d-da7b4be74153
Content-Type: application/json

--- request body ---
{"handle":"qa-95513e040f54","displayName":"QA 95513e040f54","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc3f0788-ff8c-4a55-b37d-da7b4be74153
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Location: /v1/accounts/qa-95513e040f54
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cdd94b30-cf99-4b30-8ed1-f4b2edabc683","handle":"qa-95513e040f54","displayName":"QA 95513e040f54","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.723699179Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d5645a01-f712-4cb3-b3f2-077c99b4ed2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5645a01-f712-4cb3-b3f2-077c99b4ed2d
Content-Type: application/json

--- request body ---
{"handle":"qa-5d37d89007d6","displayName":"QA 5d37d89007d6","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5645a01-f712-4cb3-b3f2-077c99b4ed2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Location: /v1/accounts/qa-5d37d89007d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e4e678a-63a5-4b59-8583-8b9ed21c5333","handle":"qa-5d37d89007d6","displayName":"QA 5d37d89007d6","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.760904026Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f07aac93-b393-4a0c-9fef-1b53987dd28c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f07aac93-b393-4a0c-9fef-1b53987dd28c
Content-Type: application/json

--- request body ---
{"handle":"qa-95513e040f54","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f07aac93-b393-4a0c-9fef-1b53987dd28c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cdd94b30-cf99-4b30-8ed1-f4b2edabc683"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-902aff9f-af44-4239-8139-bc6baea50c34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-902aff9f-af44-4239-8139-bc6baea50c34
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5d37d89007d6","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-902aff9f-af44-4239-8139-bc6baea50c34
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
Location: /v1/conversations/cnv_f0aef6c3-88db-46d1-bbfe-858f8dd99e3b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f0aef6c3-88db-46d1-bbfe-858f8dd99e3b","subject":"Error contract","status":"open","region":"eu","participants":["qa-95513e040f54","qa-5d37d89007d6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.831979274Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f0aef6c3-88db-46d1-bbfe-858f8dd99e3b/read
correlation: qa-c1f52f4b-6163-47fc-a721-9fb663e45c45

--- request headers ---
Accept: application/json
X-Fault-Key: e9a85901-2cc3-4d7e-869c-d2a1a42dbe1a
X-Fault: unavailable-once
X-Correlation-Id: qa-c1f52f4b-6163-47fc-a721-9fb663e45c45
Content-Type: application/json

--- response: 503 in 35 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1f52f4b-6163-47fc-a721-9fb663e45c45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_f0aef6c3-88db-46d1-bbfe-858f8dd99e3b/read","correlationId":"qa-c1f52f4b-6163-47fc-a721-9fb663e45c45"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c9a60fc8-bd86-4674-8846-59d2c3bfd221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9a60fc8-bd86-4674-8846-59d2c3bfd221
Content-Type: application/json

--- request body ---
{"handle":"qa-5d37d89007d6","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9a60fc8-bd86-4674-8846-59d2c3bfd221
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e4e678a-63a5-4b59-8583-8b9ed21c5333"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e84ba88a-8591-4c2e-9aa4-900cc2c17ad8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e84ba88a-8591-4c2e-9aa4-900cc2c17ad8
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e84ba88a-8591-4c2e-9aa4-900cc2c17ad8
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
correlation: qa-6927f2ae-da57-4339-a08f-ec0f5774a2a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6927f2ae-da57-4339-a08f-ec0f5774a2a3
Content-Type: application/json

--- request body ---
{"handle":"qa-5d37d89007d6","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6927f2ae-da57-4339-a08f-ec0f5774a2a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6927f2ae-da57-4339-a08f-ec0f5774a2a3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b9ebceb-8c30-46d8-b55d-81181e247d48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b9ebceb-8c30-46d8-b55d-81181e247d48
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b9ebceb-8c30-46d8-b55d-81181e247d48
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
correlation: qa-fe8a905c-3a7e-428a-aa07-d4a1efeaaf97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe8a905c-3a7e-428a-aa07-d4a1efeaaf97
Content-Type: application/json

--- request body ---
{"handle":"qa-95513e040f54","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe8a905c-3a7e-428a-aa07-d4a1efeaaf97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe8a905c-3a7e-428a-aa07-d4a1efeaaf97"}
```
