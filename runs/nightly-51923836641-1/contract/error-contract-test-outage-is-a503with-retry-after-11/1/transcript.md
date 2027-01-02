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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-12919c6e-5c41-43cb-b943-c9c58d127bb1` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-167e1c91-697f-4482-88a5-e39104faca1a` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-35f4c785-068f-45d0-9e08-03839bed6e05` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-bff45961-b933-46e2-973f-56a7d29540bf` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 15 | `qa-9644107f-6297-4a91-afac-2823646d7917` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-9262eb4e-bd35-4b7a-b210-73a5401dda6f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-b526a53d-a4eb-4e99-83be-bc82af2ca680` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-ce17ad4e-e859-423c-ae14-d6c73a7ecafd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-d4035bf7-0bdf-4509-a8fe-f40547f33234` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-25915c9e-da86-4a5c-ac12-134a327cb37f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-12919c6e-5c41-43cb-b943-c9c58d127bb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12919c6e-5c41-43cb-b943-c9c58d127bb1
Content-Type: application/json

--- request body ---
{"handle":"qa-42632b7f41df","displayName":"QA 42632b7f41df","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-12919c6e-5c41-43cb-b943-c9c58d127bb1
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
Location: /v1/accounts/qa-42632b7f41df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d857056d-1f22-4748-b090-3c400efdb60b","handle":"qa-42632b7f41df","displayName":"QA 42632b7f41df","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.572233573Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-167e1c91-697f-4482-88a5-e39104faca1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-167e1c91-697f-4482-88a5-e39104faca1a
Content-Type: application/json

--- request body ---
{"handle":"qa-222704135c18","displayName":"QA 222704135c18","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-167e1c91-697f-4482-88a5-e39104faca1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-222704135c18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_97e6bb46-4d97-4510-9c3b-384f8ca807b0","handle":"qa-222704135c18","displayName":"QA 222704135c18","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.618799345Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-35f4c785-068f-45d0-9e08-03839bed6e05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35f4c785-068f-45d0-9e08-03839bed6e05
Content-Type: application/json

--- request body ---
{"handle":"qa-42632b7f41df","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-35f4c785-068f-45d0-9e08-03839bed6e05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d857056d-1f22-4748-b090-3c400efdb60b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bff45961-b933-46e2-973f-56a7d29540bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bff45961-b933-46e2-973f-56a7d29540bf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-222704135c18","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-bff45961-b933-46e2-973f-56a7d29540bf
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
Location: /v1/conversations/cnv_6d2850af-1dc7-4268-8e99-2c7796882f10
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6d2850af-1dc7-4268-8e99-2c7796882f10","subject":"Error contract","status":"open","region":"eu","participants":["qa-42632b7f41df","qa-222704135c18"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.701040607Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_6d2850af-1dc7-4268-8e99-2c7796882f10/read
correlation: qa-9644107f-6297-4a91-afac-2823646d7917

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 01718c1d-77fa-40c6-bf78-666847bbcd2c
X-Correlation-Id: qa-9644107f-6297-4a91-afac-2823646d7917
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9644107f-6297-4a91-afac-2823646d7917
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_6d2850af-1dc7-4268-8e99-2c7796882f10/read","correlationId":"qa-9644107f-6297-4a91-afac-2823646d7917"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9262eb4e-bd35-4b7a-b210-73a5401dda6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9262eb4e-bd35-4b7a-b210-73a5401dda6f
Content-Type: application/json

--- request body ---
{"handle":"qa-222704135c18","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9262eb4e-bd35-4b7a-b210-73a5401dda6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97e6bb46-4d97-4510-9c3b-384f8ca807b0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b526a53d-a4eb-4e99-83be-bc82af2ca680

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b526a53d-a4eb-4e99-83be-bc82af2ca680
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b526a53d-a4eb-4e99-83be-bc82af2ca680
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
correlation: qa-ce17ad4e-e859-423c-ae14-d6c73a7ecafd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce17ad4e-e859-423c-ae14-d6c73a7ecafd
Content-Type: application/json

--- request body ---
{"handle":"qa-222704135c18","password":"****"}

--- response: 401 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce17ad4e-e859-423c-ae14-d6c73a7ecafd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce17ad4e-e859-423c-ae14-d6c73a7ecafd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d4035bf7-0bdf-4509-a8fe-f40547f33234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4035bf7-0bdf-4509-a8fe-f40547f33234
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d4035bf7-0bdf-4509-a8fe-f40547f33234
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
correlation: qa-25915c9e-da86-4a5c-ac12-134a327cb37f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25915c9e-da86-4a5c-ac12-134a327cb37f
Content-Type: application/json

--- request body ---
{"handle":"qa-42632b7f41df","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25915c9e-da86-4a5c-ac12-134a327cb37f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25915c9e-da86-4a5c-ac12-134a327cb37f"}
```
