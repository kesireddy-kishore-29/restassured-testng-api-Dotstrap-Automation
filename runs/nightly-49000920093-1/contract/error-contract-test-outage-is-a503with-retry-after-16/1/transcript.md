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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-ccb3e383-24cc-4ac8-ae7a-1de7347ed28e` |
| 2 | `POST /v1/accounts` | 201 | 7 | `qa-c9c2555a-0729-4c03-870c-fadc33aaf854` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-46db9100-c370-438a-a242-3ae090961cc8` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-24571c16-0f0e-4db4-aa6a-43ba6b903229` |
| 5 | `GET /v1/admin/stats` | 503 | 11 | `qa-7f475706-a53e-4346-afaf-fbe2d93d6d02` |
| 6 | `POST /v1/auth/token` | 200 | 9 | `qa-119b4fb9-13dc-40d7-ac5c-66dd5e254571` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-9e0c0573-94d9-4c4d-a3b1-77289f143ce7` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-bd708e50-2877-45cf-a13c-6175f9a3694d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-95237363-9852-4143-9d27-1ad266ac5b73` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-049a8993-b6fa-4b93-ac69-6e16463d6f42` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ccb3e383-24cc-4ac8-ae7a-1de7347ed28e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccb3e383-24cc-4ac8-ae7a-1de7347ed28e
Content-Type: application/json

--- request body ---
{"handle":"qa-cc61ff9f60dc","displayName":"QA cc61ff9f60dc","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccb3e383-24cc-4ac8-ae7a-1de7347ed28e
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
Location: /v1/accounts/qa-cc61ff9f60dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40269bca-2757-4bb3-abec-7f6297c8d6ac","handle":"qa-cc61ff9f60dc","displayName":"QA cc61ff9f60dc","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.149819387Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c9c2555a-0729-4c03-870c-fadc33aaf854

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9c2555a-0729-4c03-870c-fadc33aaf854
Content-Type: application/json

--- request body ---
{"handle":"qa-844672308bad","displayName":"QA 844672308bad","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9c2555a-0729-4c03-870c-fadc33aaf854
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Location: /v1/accounts/qa-844672308bad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c84ecdf6-8e24-4541-bb57-f06fa76751bc","handle":"qa-844672308bad","displayName":"QA 844672308bad","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.159570408Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-46db9100-c370-438a-a242-3ae090961cc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46db9100-c370-438a-a242-3ae090961cc8
Content-Type: application/json

--- request body ---
{"handle":"qa-cc61ff9f60dc","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-46db9100-c370-438a-a242-3ae090961cc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40269bca-2757-4bb3-abec-7f6297c8d6ac"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-24571c16-0f0e-4db4-aa6a-43ba6b903229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24571c16-0f0e-4db4-aa6a-43ba6b903229
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-844672308bad","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-24571c16-0f0e-4db4-aa6a-43ba6b903229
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
Location: /v1/conversations/cnv_e9d2b020-1276-4b0f-8cc5-4ead95c58f5f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e9d2b020-1276-4b0f-8cc5-4ead95c58f5f","subject":"Error contract","status":"open","region":"eu","participants":["qa-cc61ff9f60dc","qa-844672308bad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:11.198647258Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-7f475706-a53e-4346-afaf-fbe2d93d6d02

--- request headers ---
Accept: application/json
X-Fault-Key: 49dd971c-2fa1-44d7-b086-142089cc6992
X-Fault: unavailable-once
X-Correlation-Id: qa-7f475706-a53e-4346-afaf-fbe2d93d6d02
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f475706-a53e-4346-afaf-fbe2d93d6d02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-7f475706-a53e-4346-afaf-fbe2d93d6d02"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-119b4fb9-13dc-40d7-ac5c-66dd5e254571

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-119b4fb9-13dc-40d7-ac5c-66dd5e254571
Content-Type: application/json

--- request body ---
{"handle":"qa-844672308bad","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-119b4fb9-13dc-40d7-ac5c-66dd5e254571
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c84ecdf6-8e24-4541-bb57-f06fa76751bc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e0c0573-94d9-4c4d-a3b1-77289f143ce7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e0c0573-94d9-4c4d-a3b1-77289f143ce7
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e0c0573-94d9-4c4d-a3b1-77289f143ce7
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
correlation: qa-bd708e50-2877-45cf-a13c-6175f9a3694d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd708e50-2877-45cf-a13c-6175f9a3694d
Content-Type: application/json

--- request body ---
{"handle":"qa-844672308bad","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd708e50-2877-45cf-a13c-6175f9a3694d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bd708e50-2877-45cf-a13c-6175f9a3694d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95237363-9852-4143-9d27-1ad266ac5b73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95237363-9852-4143-9d27-1ad266ac5b73
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95237363-9852-4143-9d27-1ad266ac5b73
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
correlation: qa-049a8993-b6fa-4b93-ac69-6e16463d6f42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-049a8993-b6fa-4b93-ac69-6e16463d6f42
Content-Type: application/json

--- request body ---
{"handle":"qa-cc61ff9f60dc","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-049a8993-b6fa-4b93-ac69-6e16463d6f42
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-049a8993-b6fa-4b93-ac69-6e16463d6f42"}
```
