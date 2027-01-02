# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-444ac13a-51cf-4bbc-a150-6d739cd11769` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-f1ce2ead-5eea-49e5-babe-01c3dfe19ab1` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-0da79cef-9829-45c5-8d83-8612740f5a8c` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-06227ad8-1ca9-47a9-8900-2314643c3056` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 26 | `qa-97ec2374-faa2-4674-a4b0-11f33be41f51` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-037e957a-7f14-479f-9b15-454dd637fafe` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-83d397ee-d07b-49e5-bf46-0e9e8f6e80ab` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-1b513f45-d76f-43e0-b58d-21bd97bb5f2e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-39d2e29d-fa9e-4507-8b38-a9436765ea6b` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-090b59b6-1453-4491-b632-55f820b3fc39` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-444ac13a-51cf-4bbc-a150-6d739cd11769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-444ac13a-51cf-4bbc-a150-6d739cd11769
Content-Type: application/json

--- request body ---
{"handle":"qa-41ab8becab0c","displayName":"QA 41ab8becab0c","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-444ac13a-51cf-4bbc-a150-6d739cd11769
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
Location: /v1/accounts/qa-41ab8becab0c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7910ce50-811c-41c7-a59a-71ded5141dba","handle":"qa-41ab8becab0c","displayName":"QA 41ab8becab0c","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.088937649Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f1ce2ead-5eea-49e5-babe-01c3dfe19ab1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1ce2ead-5eea-49e5-babe-01c3dfe19ab1
Content-Type: application/json

--- request body ---
{"handle":"qa-0c44e282dcea","displayName":"QA 0c44e282dcea","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1ce2ead-5eea-49e5-babe-01c3dfe19ab1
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
Location: /v1/accounts/qa-0c44e282dcea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc27cfae-6cda-4263-8826-556356f156a2","handle":"qa-0c44e282dcea","displayName":"QA 0c44e282dcea","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.129550091Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0da79cef-9829-45c5-8d83-8612740f5a8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0da79cef-9829-45c5-8d83-8612740f5a8c
Content-Type: application/json

--- request body ---
{"handle":"qa-41ab8becab0c","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0da79cef-9829-45c5-8d83-8612740f5a8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7910ce50-811c-41c7-a59a-71ded5141dba"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-06227ad8-1ca9-47a9-8900-2314643c3056

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06227ad8-1ca9-47a9-8900-2314643c3056
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0c44e282dcea","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-06227ad8-1ca9-47a9-8900-2314643c3056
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
Location: /v1/conversations/cnv_55e41de6-2a67-4c34-9458-bb29ccf7ece2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_55e41de6-2a67-4c34-9458-bb29ccf7ece2","subject":"Error contract","status":"open","region":"eu","participants":["qa-41ab8becab0c","qa-0c44e282dcea"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.216785652Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_55e41de6-2a67-4c34-9458-bb29ccf7ece2/close
correlation: qa-97ec2374-faa2-4674-a4b0-11f33be41f51

--- request headers ---
Accept: application/json
X-Fault-Key: e558daee-a761-42a6-bafb-474738501065
X-Fault: unavailable-once
X-Correlation-Id: qa-97ec2374-faa2-4674-a4b0-11f33be41f51
Content-Type: application/json

--- response: 503 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97ec2374-faa2-4674-a4b0-11f33be41f51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_55e41de6-2a67-4c34-9458-bb29ccf7ece2/close","correlationId":"qa-97ec2374-faa2-4674-a4b0-11f33be41f51"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-037e957a-7f14-479f-9b15-454dd637fafe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-037e957a-7f14-479f-9b15-454dd637fafe
Content-Type: application/json

--- request body ---
{"handle":"qa-0c44e282dcea","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-037e957a-7f14-479f-9b15-454dd637fafe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dc27cfae-6cda-4263-8826-556356f156a2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83d397ee-d07b-49e5-bf46-0e9e8f6e80ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83d397ee-d07b-49e5-bf46-0e9e8f6e80ab
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83d397ee-d07b-49e5-bf46-0e9e8f6e80ab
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
correlation: qa-1b513f45-d76f-43e0-b58d-21bd97bb5f2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b513f45-d76f-43e0-b58d-21bd97bb5f2e
Content-Type: application/json

--- request body ---
{"handle":"qa-0c44e282dcea","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b513f45-d76f-43e0-b58d-21bd97bb5f2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1b513f45-d76f-43e0-b58d-21bd97bb5f2e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-39d2e29d-fa9e-4507-8b38-a9436765ea6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39d2e29d-fa9e-4507-8b38-a9436765ea6b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-39d2e29d-fa9e-4507-8b38-a9436765ea6b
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
correlation: qa-090b59b6-1453-4491-b632-55f820b3fc39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-090b59b6-1453-4491-b632-55f820b3fc39
Content-Type: application/json

--- request body ---
{"handle":"qa-41ab8becab0c","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-090b59b6-1453-4491-b632-55f820b3fc39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-090b59b6-1453-4491-b632-55f820b3fc39"}
```
