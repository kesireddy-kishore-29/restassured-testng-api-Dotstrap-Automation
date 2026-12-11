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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-f34ade36-7bcd-4c70-8bc5-3b2e817de6e6` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-8612ae30-0382-4148-83ac-02b8bac402af` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-f1fcf487-194e-4bc4-bf80-30871ce3c1e7` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-da457ea1-5f0b-42a9-95c4-49e8efe685e6` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 18 | `qa-86367ad0-d9e9-4951-bd91-4eeb22801276` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-b85ff31e-ea4b-4027-af9a-4da3bdeea96e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-aa6f8206-438d-4738-9f80-c3babc54d025` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-d7527c23-5d35-4963-9467-181646786372` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-92eaae29-435a-4ee1-a280-9b66aeeee9e0` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-87a969c1-04de-4b96-a040-0ee57479b83b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f34ade36-7bcd-4c70-8bc5-3b2e817de6e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f34ade36-7bcd-4c70-8bc5-3b2e817de6e6
Content-Type: application/json

--- request body ---
{"handle":"qa-864c2fdfd3c5","displayName":"QA 864c2fdfd3c5","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f34ade36-7bcd-4c70-8bc5-3b2e817de6e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Location: /v1/accounts/qa-864c2fdfd3c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b9734a20-f4ec-4dd1-942d-6718e92507d7","handle":"qa-864c2fdfd3c5","displayName":"QA 864c2fdfd3c5","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.981123114Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8612ae30-0382-4148-83ac-02b8bac402af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8612ae30-0382-4148-83ac-02b8bac402af
Content-Type: application/json

--- request body ---
{"handle":"qa-de07a248d14d","displayName":"QA de07a248d14d","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8612ae30-0382-4148-83ac-02b8bac402af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Location: /v1/accounts/qa-de07a248d14d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_388f9e22-a8e2-40a5-98bb-602e4f0a564a","handle":"qa-de07a248d14d","displayName":"QA de07a248d14d","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.023915768Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f1fcf487-194e-4bc4-bf80-30871ce3c1e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1fcf487-194e-4bc4-bf80-30871ce3c1e7
Content-Type: application/json

--- request body ---
{"handle":"qa-864c2fdfd3c5","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1fcf487-194e-4bc4-bf80-30871ce3c1e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b9734a20-f4ec-4dd1-942d-6718e92507d7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-da457ea1-5f0b-42a9-95c4-49e8efe685e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da457ea1-5f0b-42a9-95c4-49e8efe685e6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-de07a248d14d","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-da457ea1-5f0b-42a9-95c4-49e8efe685e6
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
Location: /v1/conversations/cnv_e802f52b-faff-4c0a-ac26-f0f0a7161d30
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e802f52b-faff-4c0a-ac26-f0f0a7161d30","subject":"Error contract","status":"open","region":"eu","participants":["qa-864c2fdfd3c5","qa-de07a248d14d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.100353084Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_e802f52b-faff-4c0a-ac26-f0f0a7161d30/messages
correlation: qa-86367ad0-d9e9-4951-bd91-4eeb22801276

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e5bc6427-83c4-41d3-87d0-0f5bfb490c0e
X-Correlation-Id: qa-86367ad0-d9e9-4951-bd91-4eeb22801276
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86367ad0-d9e9-4951-bd91-4eeb22801276
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_e802f52b-faff-4c0a-ac26-f0f0a7161d30/messages","correlationId":"qa-86367ad0-d9e9-4951-bd91-4eeb22801276"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b85ff31e-ea4b-4027-af9a-4da3bdeea96e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b85ff31e-ea4b-4027-af9a-4da3bdeea96e
Content-Type: application/json

--- request body ---
{"handle":"qa-de07a248d14d","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b85ff31e-ea4b-4027-af9a-4da3bdeea96e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_388f9e22-a8e2-40a5-98bb-602e4f0a564a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa6f8206-438d-4738-9f80-c3babc54d025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa6f8206-438d-4738-9f80-c3babc54d025
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa6f8206-438d-4738-9f80-c3babc54d025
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
correlation: qa-d7527c23-5d35-4963-9467-181646786372

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7527c23-5d35-4963-9467-181646786372
Content-Type: application/json

--- request body ---
{"handle":"qa-de07a248d14d","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7527c23-5d35-4963-9467-181646786372
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7527c23-5d35-4963-9467-181646786372"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-92eaae29-435a-4ee1-a280-9b66aeeee9e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92eaae29-435a-4ee1-a280-9b66aeeee9e0
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-92eaae29-435a-4ee1-a280-9b66aeeee9e0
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
correlation: qa-87a969c1-04de-4b96-a040-0ee57479b83b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87a969c1-04de-4b96-a040-0ee57479b83b
Content-Type: application/json

--- request body ---
{"handle":"qa-864c2fdfd3c5","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87a969c1-04de-4b96-a040-0ee57479b83b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87a969c1-04de-4b96-a040-0ee57479b83b"}
```
