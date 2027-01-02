# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-8b036b66-b0a1-46ed-aa6d-fcb01af835f6` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-b735a54d-d1b3-4044-983b-b277304ba910` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-36b11b9a-ebf8-4209-8eca-45c05aba0b66` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-dd3fce4f-516d-440c-bc23-c6aa1641bbd1` |
| 5 | `GET /v1/admin/stats` | 503 | 8 | `qa-2375e5aa-6ea7-4143-9501-9637ebc14d40` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-0eb1ea74-ed9e-4914-982f-3abf6b97a2e1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-0f70498a-473d-4d57-b2ac-9736d23d56a2` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-15294f7f-9562-4ac2-b11c-de23a17c39d4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-cfbdae8b-5b89-4020-b088-7d803dffe1c2` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-f7f9845f-39b3-4f89-bf92-5dfe8bc870e5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b036b66-b0a1-46ed-aa6d-fcb01af835f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b036b66-b0a1-46ed-aa6d-fcb01af835f6
Content-Type: application/json

--- request body ---
{"handle":"qa-94c142b9bf4f","displayName":"QA 94c142b9bf4f","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b036b66-b0a1-46ed-aa6d-fcb01af835f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 8
Location: /v1/accounts/qa-94c142b9bf4f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8f71e2a-a4c1-4f11-91e3-e59f71b23a4e","handle":"qa-94c142b9bf4f","displayName":"QA 94c142b9bf4f","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.633779684Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b735a54d-d1b3-4044-983b-b277304ba910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b735a54d-d1b3-4044-983b-b277304ba910
Content-Type: application/json

--- request body ---
{"handle":"qa-3cafa0db3094","displayName":"QA 3cafa0db3094","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b735a54d-d1b3-4044-983b-b277304ba910
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 8
Location: /v1/accounts/qa-3cafa0db3094
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5954d94d-e54e-49ec-a00b-c8427cfc493a","handle":"qa-3cafa0db3094","displayName":"QA 3cafa0db3094","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.652356388Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-36b11b9a-ebf8-4209-8eca-45c05aba0b66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36b11b9a-ebf8-4209-8eca-45c05aba0b66
Content-Type: application/json

--- request body ---
{"handle":"qa-94c142b9bf4f","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-36b11b9a-ebf8-4209-8eca-45c05aba0b66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8f71e2a-a4c1-4f11-91e3-e59f71b23a4e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dd3fce4f-516d-440c-bc23-c6aa1641bbd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd3fce4f-516d-440c-bc23-c6aa1641bbd1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3cafa0db3094","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd3fce4f-516d-440c-bc23-c6aa1641bbd1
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
Location: /v1/conversations/cnv_34102169-69d0-47b7-9959-9668303f97a9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_34102169-69d0-47b7-9959-9668303f97a9","subject":"Error contract","status":"open","region":"eu","participants":["qa-94c142b9bf4f","qa-3cafa0db3094"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.740502085Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-2375e5aa-6ea7-4143-9501-9637ebc14d40

--- request headers ---
Accept: application/json
X-Fault-Key: 87349c7d-13ba-4b10-b266-1aac7ed221c6
X-Fault: unavailable-once
X-Correlation-Id: qa-2375e5aa-6ea7-4143-9501-9637ebc14d40
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2375e5aa-6ea7-4143-9501-9637ebc14d40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-2375e5aa-6ea7-4143-9501-9637ebc14d40"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0eb1ea74-ed9e-4914-982f-3abf6b97a2e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eb1ea74-ed9e-4914-982f-3abf6b97a2e1
Content-Type: application/json

--- request body ---
{"handle":"qa-3cafa0db3094","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0eb1ea74-ed9e-4914-982f-3abf6b97a2e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5954d94d-e54e-49ec-a00b-c8427cfc493a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0f70498a-473d-4d57-b2ac-9736d23d56a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f70498a-473d-4d57-b2ac-9736d23d56a2
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0f70498a-473d-4d57-b2ac-9736d23d56a2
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
correlation: qa-15294f7f-9562-4ac2-b11c-de23a17c39d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15294f7f-9562-4ac2-b11c-de23a17c39d4
Content-Type: application/json

--- request body ---
{"handle":"qa-3cafa0db3094","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15294f7f-9562-4ac2-b11c-de23a17c39d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15294f7f-9562-4ac2-b11c-de23a17c39d4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cfbdae8b-5b89-4020-b088-7d803dffe1c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfbdae8b-5b89-4020-b088-7d803dffe1c2
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cfbdae8b-5b89-4020-b088-7d803dffe1c2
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
correlation: qa-f7f9845f-39b3-4f89-bf92-5dfe8bc870e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7f9845f-39b3-4f89-bf92-5dfe8bc870e5
Content-Type: application/json

--- request body ---
{"handle":"qa-94c142b9bf4f","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f7f9845f-39b3-4f89-bf92-5dfe8bc870e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f7f9845f-39b3-4f89-bf92-5dfe8bc870e5"}
```
