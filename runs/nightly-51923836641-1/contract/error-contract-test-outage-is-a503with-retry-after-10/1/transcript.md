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
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-739b9a43-a4d9-4a72-a4d9-6afceaf3128c` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-d928cdf5-1df6-44d9-87e7-19f27dd4da97` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-b018ac62-0ee3-4d11-ad26-ed78c0ecaa9b` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-280f51af-f05f-454b-9247-f8d75089c7da` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 22 | `qa-1a370af2-92ab-45e1-87cb-16f92c9e989e` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-137cf50f-4c03-405e-973e-ded3764b945b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-cfc1cccb-5d57-416e-96fb-b89fa710e605` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-40d37fce-3b96-4703-8b5f-b4436af21bb1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-65697913-bde9-42f7-a82d-3ef9adbf783e` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-a02a63fa-beee-4136-b669-eb5386444f1d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-739b9a43-a4d9-4a72-a4d9-6afceaf3128c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-739b9a43-a4d9-4a72-a4d9-6afceaf3128c
Content-Type: application/json

--- request body ---
{"handle":"qa-b978385e4381","displayName":"QA b978385e4381","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-739b9a43-a4d9-4a72-a4d9-6afceaf3128c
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
Location: /v1/accounts/qa-b978385e4381
X-Served-Region: eu
Content-Length: 181

{"id":"acc_686c0235-348c-4bc1-bd55-1a8db780672a","handle":"qa-b978385e4381","displayName":"QA b978385e4381","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.524433551Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d928cdf5-1df6-44d9-87e7-19f27dd4da97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d928cdf5-1df6-44d9-87e7-19f27dd4da97
Content-Type: application/json

--- request body ---
{"handle":"qa-d07c9da43c4c","displayName":"QA d07c9da43c4c","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d928cdf5-1df6-44d9-87e7-19f27dd4da97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Location: /v1/accounts/qa-d07c9da43c4c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f9ebdafd-2263-448d-be72-eff2ca33d618","handle":"qa-d07c9da43c4c","displayName":"QA d07c9da43c4c","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.586464022Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b018ac62-0ee3-4d11-ad26-ed78c0ecaa9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b018ac62-0ee3-4d11-ad26-ed78c0ecaa9b
Content-Type: application/json

--- request body ---
{"handle":"qa-b978385e4381","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-b018ac62-0ee3-4d11-ad26-ed78c0ecaa9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_686c0235-348c-4bc1-bd55-1a8db780672a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-280f51af-f05f-454b-9247-f8d75089c7da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-280f51af-f05f-454b-9247-f8d75089c7da
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d07c9da43c4c","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-280f51af-f05f-454b-9247-f8d75089c7da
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
Location: /v1/conversations/cnv_e4aca5c6-a922-4bbf-841f-d0f2a905b2bc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e4aca5c6-a922-4bbf-841f-d0f2a905b2bc","subject":"Error contract","status":"open","region":"eu","participants":["qa-b978385e4381","qa-d07c9da43c4c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.670247917Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_e4aca5c6-a922-4bbf-841f-d0f2a905b2bc/messages
correlation: qa-1a370af2-92ab-45e1-87cb-16f92c9e989e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 51617226-e033-4b59-9b59-55105b2e05c2
X-Correlation-Id: qa-1a370af2-92ab-45e1-87cb-16f92c9e989e
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a370af2-92ab-45e1-87cb-16f92c9e989e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_e4aca5c6-a922-4bbf-841f-d0f2a905b2bc/messages","correlationId":"qa-1a370af2-92ab-45e1-87cb-16f92c9e989e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-137cf50f-4c03-405e-973e-ded3764b945b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-137cf50f-4c03-405e-973e-ded3764b945b
Content-Type: application/json

--- request body ---
{"handle":"qa-d07c9da43c4c","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-137cf50f-4c03-405e-973e-ded3764b945b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f9ebdafd-2263-448d-be72-eff2ca33d618"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cfc1cccb-5d57-416e-96fb-b89fa710e605

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfc1cccb-5d57-416e-96fb-b89fa710e605
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cfc1cccb-5d57-416e-96fb-b89fa710e605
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
correlation: qa-40d37fce-3b96-4703-8b5f-b4436af21bb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40d37fce-3b96-4703-8b5f-b4436af21bb1
Content-Type: application/json

--- request body ---
{"handle":"qa-d07c9da43c4c","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40d37fce-3b96-4703-8b5f-b4436af21bb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40d37fce-3b96-4703-8b5f-b4436af21bb1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65697913-bde9-42f7-a82d-3ef9adbf783e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65697913-bde9-42f7-a82d-3ef9adbf783e
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65697913-bde9-42f7-a82d-3ef9adbf783e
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
correlation: qa-a02a63fa-beee-4136-b669-eb5386444f1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a02a63fa-beee-4136-b669-eb5386444f1d
Content-Type: application/json

--- request body ---
{"handle":"qa-b978385e4381","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a02a63fa-beee-4136-b669-eb5386444f1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a02a63fa-beee-4136-b669-eb5386444f1d"}
```
