# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 514 | `qa-5bd84a20-6245-4a88-8e7b-4ef527736a21` |
| 2 | `POST /v1/accounts` | 201 | 73 | `qa-4eae5866-fcbc-44b0-a122-076327a7dc9e` |
| 3 | `POST /v1/auth/token` | 200 | 78 | `qa-b5eed4da-47b0-468b-a7ac-5afc56701cc7` |
| 4 | `POST /v1/conversations` | 201 | 77 | `qa-85112804-9867-4759-bf7a-6615cca6ae5c` |
| 5 | `PATCH /v1/accounts/me` | 503 | 31 | `qa-4b835255-7b98-4558-9a17-6b45467c9b59` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-0cad605c-f1a4-43ae-970c-4b4dcfedfd25` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-3fbcdf1d-1706-4841-b6ff-d9b3ca49158e` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-89656f73-2182-488f-b2ac-9e1415e4974a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-573aa227-344e-4615-9083-228ccfa988a4` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-ee3bfceb-9aca-4974-a18d-0c4c61c4341a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bd84a20-6245-4a88-8e7b-4ef527736a21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bd84a20-6245-4a88-8e7b-4ef527736a21
Content-Type: application/json

--- request body ---
{"handle":"qa-7f36df418934","displayName":"QA 7f36df418934","password":"****","region":"eu"}

--- response: 201 in 514 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bd84a20-6245-4a88-8e7b-4ef527736a21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-7f36df418934
X-Served-Region: eu
Content-Length: 181

{"id":"acc_69793520-f2c5-4b38-8a81-879f2dfd4965","handle":"qa-7f36df418934","displayName":"QA 7f36df418934","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.726855153Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4eae5866-fcbc-44b0-a122-076327a7dc9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eae5866-fcbc-44b0-a122-076327a7dc9e
Content-Type: application/json

--- request body ---
{"handle":"qa-544f5c0fbd0d","displayName":"QA 544f5c0fbd0d","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4eae5866-fcbc-44b0-a122-076327a7dc9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-544f5c0fbd0d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af5a49bf-bb69-42cd-8f51-e6742f2f0b09","handle":"qa-544f5c0fbd0d","displayName":"QA 544f5c0fbd0d","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.192166402Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b5eed4da-47b0-468b-a7ac-5afc56701cc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5eed4da-47b0-468b-a7ac-5afc56701cc7
Content-Type: application/json

--- request body ---
{"handle":"qa-7f36df418934","password":"****"}

--- response: 200 in 78 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5eed4da-47b0-468b-a7ac-5afc56701cc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_69793520-f2c5-4b38-8a81-879f2dfd4965"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-85112804-9867-4759-bf7a-6615cca6ae5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85112804-9867-4759-bf7a-6615cca6ae5c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-544f5c0fbd0d","subject":"Error contract","message":"Hi"}

--- response: 201 in 77 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-85112804-9867-4759-bf7a-6615cca6ae5c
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
Location: /v1/conversations/cnv_dbe3eb1a-b258-42ef-a100-0e25da5fc695
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dbe3eb1a-b258-42ef-a100-0e25da5fc695","subject":"Error contract","status":"open","region":"eu","participants":["qa-7f36df418934","qa-544f5c0fbd0d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.472028788Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-4b835255-7b98-4558-9a17-6b45467c9b59

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 336dc710-43e3-484d-8cf6-f33b81b2b53a
X-Correlation-Id: qa-4b835255-7b98-4558-9a17-6b45467c9b59
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 31 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b835255-7b98-4558-9a17-6b45467c9b59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-4b835255-7b98-4558-9a17-6b45467c9b59"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0cad605c-f1a4-43ae-970c-4b4dcfedfd25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cad605c-f1a4-43ae-970c-4b4dcfedfd25
Content-Type: application/json

--- request body ---
{"handle":"qa-544f5c0fbd0d","password":"****"}

--- response: 200 in 48 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cad605c-f1a4-43ae-970c-4b4dcfedfd25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af5a49bf-bb69-42cd-8f51-e6742f2f0b09"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3fbcdf1d-1706-4841-b6ff-d9b3ca49158e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fbcdf1d-1706-4841-b6ff-d9b3ca49158e
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3fbcdf1d-1706-4841-b6ff-d9b3ca49158e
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
correlation: qa-89656f73-2182-488f-b2ac-9e1415e4974a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89656f73-2182-488f-b2ac-9e1415e4974a
Content-Type: application/json

--- request body ---
{"handle":"qa-544f5c0fbd0d","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89656f73-2182-488f-b2ac-9e1415e4974a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89656f73-2182-488f-b2ac-9e1415e4974a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-573aa227-344e-4615-9083-228ccfa988a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-573aa227-344e-4615-9083-228ccfa988a4
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-573aa227-344e-4615-9083-228ccfa988a4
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
correlation: qa-ee3bfceb-9aca-4974-a18d-0c4c61c4341a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee3bfceb-9aca-4974-a18d-0c4c61c4341a
Content-Type: application/json

--- request body ---
{"handle":"qa-7f36df418934","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ee3bfceb-9aca-4974-a18d-0c4c61c4341a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ee3bfceb-9aca-4974-a18d-0c4c61c4341a"}
```
