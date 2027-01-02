# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-dcfb03f8-e449-45a7-be3e-bc3af0276559` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-42534902-1fc0-4a0f-843a-181bb4045cb0` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-9944e98a-f2c6-4a4f-81e2-8462cd05e9b4` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-0dd82d3c-5adb-42ec-a04a-a300256459f9` |
| 5 | `GET /v1/conversations/{id}` | 503 | 33 | `qa-329e1a48-afad-40ba-bb34-d31e39075536` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-315554c7-6846-4676-8ed0-7cf7dc983d90` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-909c3771-ab17-4f93-b3b2-c0e3051bb3d5` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-87882860-4bad-456b-8147-de9322313b19` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-1d88ae35-cabe-4dbc-9d54-14ca93475ffb` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-29fff97e-d0dd-4d1c-8488-1964cfc6eac6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dcfb03f8-e449-45a7-be3e-bc3af0276559

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcfb03f8-e449-45a7-be3e-bc3af0276559
Content-Type: application/json

--- request body ---
{"handle":"qa-0fcc69f52eb2","displayName":"QA 0fcc69f52eb2","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcfb03f8-e449-45a7-be3e-bc3af0276559
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Location: /v1/accounts/qa-0fcc69f52eb2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8d579865-0453-4040-be4e-b87c198652f1","handle":"qa-0fcc69f52eb2","displayName":"QA 0fcc69f52eb2","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.217793125Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-42534902-1fc0-4a0f-843a-181bb4045cb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42534902-1fc0-4a0f-843a-181bb4045cb0
Content-Type: application/json

--- request body ---
{"handle":"qa-80ef2deec65e","displayName":"QA 80ef2deec65e","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-42534902-1fc0-4a0f-843a-181bb4045cb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Location: /v1/accounts/qa-80ef2deec65e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eea2b28c-a6cd-4bef-a12a-cb4f7f670a0a","handle":"qa-80ef2deec65e","displayName":"QA 80ef2deec65e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.247820225Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9944e98a-f2c6-4a4f-81e2-8462cd05e9b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9944e98a-f2c6-4a4f-81e2-8462cd05e9b4
Content-Type: application/json

--- request body ---
{"handle":"qa-0fcc69f52eb2","password":"****"}

--- response: 200 in 37 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9944e98a-f2c6-4a4f-81e2-8462cd05e9b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8d579865-0453-4040-be4e-b87c198652f1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0dd82d3c-5adb-42ec-a04a-a300256459f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dd82d3c-5adb-42ec-a04a-a300256459f9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-80ef2deec65e","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dd82d3c-5adb-42ec-a04a-a300256459f9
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
Location: /v1/conversations/cnv_3d6b5586-4641-469f-9faa-d5096632c105
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3d6b5586-4641-469f-9faa-d5096632c105","subject":"Error contract","status":"open","region":"eu","participants":["qa-0fcc69f52eb2","qa-80ef2deec65e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.319657766Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_3d6b5586-4641-469f-9faa-d5096632c105
correlation: qa-329e1a48-afad-40ba-bb34-d31e39075536

--- request headers ---
Accept: application/json
X-Fault-Key: c52ea22f-cda8-44da-aa63-46921aa56b3a
X-Fault: unavailable-once
X-Correlation-Id: qa-329e1a48-afad-40ba-bb34-d31e39075536
Content-Type: application/json

--- response: 503 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-329e1a48-afad-40ba-bb34-d31e39075536
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_3d6b5586-4641-469f-9faa-d5096632c105","correlationId":"qa-329e1a48-afad-40ba-bb34-d31e39075536"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-315554c7-6846-4676-8ed0-7cf7dc983d90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-315554c7-6846-4676-8ed0-7cf7dc983d90
Content-Type: application/json

--- request body ---
{"handle":"qa-80ef2deec65e","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-315554c7-6846-4676-8ed0-7cf7dc983d90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eea2b28c-a6cd-4bef-a12a-cb4f7f670a0a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-909c3771-ab17-4f93-b3b2-c0e3051bb3d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-909c3771-ab17-4f93-b3b2-c0e3051bb3d5
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-909c3771-ab17-4f93-b3b2-c0e3051bb3d5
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
correlation: qa-87882860-4bad-456b-8147-de9322313b19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87882860-4bad-456b-8147-de9322313b19
Content-Type: application/json

--- request body ---
{"handle":"qa-80ef2deec65e","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87882860-4bad-456b-8147-de9322313b19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87882860-4bad-456b-8147-de9322313b19"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1d88ae35-cabe-4dbc-9d54-14ca93475ffb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d88ae35-cabe-4dbc-9d54-14ca93475ffb
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1d88ae35-cabe-4dbc-9d54-14ca93475ffb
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
correlation: qa-29fff97e-d0dd-4d1c-8488-1964cfc6eac6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29fff97e-d0dd-4d1c-8488-1964cfc6eac6
Content-Type: application/json

--- request body ---
{"handle":"qa-0fcc69f52eb2","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29fff97e-d0dd-4d1c-8488-1964cfc6eac6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-29fff97e-d0dd-4d1c-8488-1964cfc6eac6"}
```
