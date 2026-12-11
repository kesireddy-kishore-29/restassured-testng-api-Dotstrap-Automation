# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-d0c320eb-e551-4d39-bce3-53c64a1caea5` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-4a1e3464-3282-4101-961e-b542efe0449c` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-187a2b54-1185-4a7c-95d9-679b4bf55732` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-60b6bc06-308e-4cca-8c7b-b83231d87ea4` |
| 5 | `GET /v1/accounts/me` | 503 | 21 | `qa-5bfd5dce-893c-4046-999c-91a0fd0d6ab3` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-8ea6c814-7a3d-4f5f-a78d-7c285938f780` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ad65cd7e-8c0d-4741-88eb-963dc6a478dd` |
| 8 | `POST /v1/auth/token` | 401 | 35 | `qa-e4c787e9-50c5-40a2-825e-599d70dc7c5e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-4ba7f0a0-45c0-49f0-bb20-b786e5967221` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-698690fe-5ed0-4fdc-a563-fd5c74101dc0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d0c320eb-e551-4d39-bce3-53c64a1caea5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0c320eb-e551-4d39-bce3-53c64a1caea5
Content-Type: application/json

--- request body ---
{"handle":"qa-5369d92cffd3","displayName":"QA 5369d92cffd3","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0c320eb-e551-4d39-bce3-53c64a1caea5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-5369d92cffd3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_078c3408-cca4-4ca8-9214-47445088e14b","handle":"qa-5369d92cffd3","displayName":"QA 5369d92cffd3","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.917834713Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4a1e3464-3282-4101-961e-b542efe0449c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a1e3464-3282-4101-961e-b542efe0449c
Content-Type: application/json

--- request body ---
{"handle":"qa-0fd3a844f1e7","displayName":"QA 0fd3a844f1e7","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a1e3464-3282-4101-961e-b542efe0449c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Location: /v1/accounts/qa-0fd3a844f1e7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a4827b4a-3279-42e7-944e-fb7694382174","handle":"qa-0fd3a844f1e7","displayName":"QA 0fd3a844f1e7","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.976282205Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-187a2b54-1185-4a7c-95d9-679b4bf55732

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-187a2b54-1185-4a7c-95d9-679b4bf55732
Content-Type: application/json

--- request body ---
{"handle":"qa-5369d92cffd3","password":"****"}

--- response: 200 in 51 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-187a2b54-1185-4a7c-95d9-679b4bf55732
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_078c3408-cca4-4ca8-9214-47445088e14b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-60b6bc06-308e-4cca-8c7b-b83231d87ea4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60b6bc06-308e-4cca-8c7b-b83231d87ea4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0fd3a844f1e7","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-60b6bc06-308e-4cca-8c7b-b83231d87ea4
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
Location: /v1/conversations/cnv_fae77d37-373c-41d8-af2e-0d4c33bcd0e1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fae77d37-373c-41d8-af2e-0d4c33bcd0e1","subject":"Error contract","status":"open","region":"eu","participants":["qa-5369d92cffd3","qa-0fd3a844f1e7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.067447820Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-5bfd5dce-893c-4046-999c-91a0fd0d6ab3

--- request headers ---
Accept: application/json
X-Fault-Key: e83cef23-becf-4fc3-8be9-8a1caa3dc7b2
X-Fault: unavailable-once
X-Correlation-Id: qa-5bfd5dce-893c-4046-999c-91a0fd0d6ab3
Content-Type: application/json

--- response: 503 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bfd5dce-893c-4046-999c-91a0fd0d6ab3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-5bfd5dce-893c-4046-999c-91a0fd0d6ab3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8ea6c814-7a3d-4f5f-a78d-7c285938f780

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ea6c814-7a3d-4f5f-a78d-7c285938f780
Content-Type: application/json

--- request body ---
{"handle":"qa-0fd3a844f1e7","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ea6c814-7a3d-4f5f-a78d-7c285938f780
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a4827b4a-3279-42e7-944e-fb7694382174"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad65cd7e-8c0d-4741-88eb-963dc6a478dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad65cd7e-8c0d-4741-88eb-963dc6a478dd
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad65cd7e-8c0d-4741-88eb-963dc6a478dd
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
correlation: qa-e4c787e9-50c5-40a2-825e-599d70dc7c5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4c787e9-50c5-40a2-825e-599d70dc7c5e
Content-Type: application/json

--- request body ---
{"handle":"qa-0fd3a844f1e7","password":"****"}

--- response: 401 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4c787e9-50c5-40a2-825e-599d70dc7c5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4c787e9-50c5-40a2-825e-599d70dc7c5e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4ba7f0a0-45c0-49f0-bb20-b786e5967221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ba7f0a0-45c0-49f0-bb20-b786e5967221
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4ba7f0a0-45c0-49f0-bb20-b786e5967221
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
correlation: qa-698690fe-5ed0-4fdc-a563-fd5c74101dc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-698690fe-5ed0-4fdc-a563-fd5c74101dc0
Content-Type: application/json

--- request body ---
{"handle":"qa-5369d92cffd3","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-698690fe-5ed0-4fdc-a563-fd5c74101dc0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-698690fe-5ed0-4fdc-a563-fd5c74101dc0"}
```
