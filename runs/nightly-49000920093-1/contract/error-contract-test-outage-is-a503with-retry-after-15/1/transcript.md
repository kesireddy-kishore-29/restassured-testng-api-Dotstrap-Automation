# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-1bb1705c-6ebf-41ee-9aac-2f4a9c399da8` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-40c10b81-712d-4857-ac41-d3657370ccbf` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-ffd29a60-1e9a-46bb-bbea-cb2434ddcaaa` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-26eba854-7966-4b69-8269-38e957f18ebe` |
| 5 | `POST /v1/credits/purchases` | 503 | 9 | `qa-b09cbc1e-6c68-4945-871b-0d12736ce738` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-06605e3c-35f5-4fc9-9607-1d1392a9dfe7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-4b987e9d-6333-43ed-831b-e858b0c5579e` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-39b47314-ec38-4231-9188-05db5021601e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-9ec98955-5387-40d9-a19d-14c239a28b91` |
| 10 | `POST /v1/auth/token` | 401 | 32 | `qa-5c471e3c-79f4-44ba-bea2-0e098f62ec4f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1bb1705c-6ebf-41ee-9aac-2f4a9c399da8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bb1705c-6ebf-41ee-9aac-2f4a9c399da8
Content-Type: application/json

--- request body ---
{"handle":"qa-6b23bd04b406","displayName":"QA 6b23bd04b406","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bb1705c-6ebf-41ee-9aac-2f4a9c399da8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Location: /v1/accounts/qa-6b23bd04b406
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fba9818e-fbf1-42eb-b626-0a71cc028d1d","handle":"qa-6b23bd04b406","displayName":"QA 6b23bd04b406","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.858675965Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-40c10b81-712d-4857-ac41-d3657370ccbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40c10b81-712d-4857-ac41-d3657370ccbf
Content-Type: application/json

--- request body ---
{"handle":"qa-d8edda24d8e1","displayName":"QA d8edda24d8e1","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-40c10b81-712d-4857-ac41-d3657370ccbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Location: /v1/accounts/qa-d8edda24d8e1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f83faad7-7c9c-4cca-ab73-029d5a747049","handle":"qa-d8edda24d8e1","displayName":"QA d8edda24d8e1","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.893477147Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ffd29a60-1e9a-46bb-bbea-cb2434ddcaaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffd29a60-1e9a-46bb-bbea-cb2434ddcaaa
Content-Type: application/json

--- request body ---
{"handle":"qa-6b23bd04b406","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffd29a60-1e9a-46bb-bbea-cb2434ddcaaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fba9818e-fbf1-42eb-b626-0a71cc028d1d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-26eba854-7966-4b69-8269-38e957f18ebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26eba854-7966-4b69-8269-38e957f18ebe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d8edda24d8e1","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-26eba854-7966-4b69-8269-38e957f18ebe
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
Location: /v1/conversations/cnv_b5feebea-a033-4a01-ab97-67448b039def
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b5feebea-a033-4a01-ab97-67448b039def","subject":"Error contract","status":"open","region":"eu","participants":["qa-6b23bd04b406","qa-d8edda24d8e1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.939608114Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b09cbc1e-6c68-4945-871b-0d12736ce738

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: de1930e4-780b-4b37-9beb-d159c6823338
Idempotency-Key: qa-a3feb2175490434ba1513f10837732bf
X-Correlation-Id: qa-b09cbc1e-6c68-4945-871b-0d12736ce738
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b09cbc1e-6c68-4945-871b-0d12736ce738
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-b09cbc1e-6c68-4945-871b-0d12736ce738"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-06605e3c-35f5-4fc9-9607-1d1392a9dfe7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06605e3c-35f5-4fc9-9607-1d1392a9dfe7
Content-Type: application/json

--- request body ---
{"handle":"qa-d8edda24d8e1","password":"****"}

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-06605e3c-35f5-4fc9-9607-1d1392a9dfe7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f83faad7-7c9c-4cca-ab73-029d5a747049"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b987e9d-6333-43ed-831b-e858b0c5579e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b987e9d-6333-43ed-831b-e858b0c5579e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b987e9d-6333-43ed-831b-e858b0c5579e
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
correlation: qa-39b47314-ec38-4231-9188-05db5021601e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39b47314-ec38-4231-9188-05db5021601e
Content-Type: application/json

--- request body ---
{"handle":"qa-d8edda24d8e1","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39b47314-ec38-4231-9188-05db5021601e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-39b47314-ec38-4231-9188-05db5021601e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ec98955-5387-40d9-a19d-14c239a28b91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ec98955-5387-40d9-a19d-14c239a28b91
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ec98955-5387-40d9-a19d-14c239a28b91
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
correlation: qa-5c471e3c-79f4-44ba-bea2-0e098f62ec4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c471e3c-79f4-44ba-bea2-0e098f62ec4f
Content-Type: application/json

--- request body ---
{"handle":"qa-6b23bd04b406","password":"****"}

--- response: 401 in 32 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c471e3c-79f4-44ba-bea2-0e098f62ec4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5c471e3c-79f4-44ba-bea2-0e098f62ec4f"}
```
