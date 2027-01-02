# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-a07888e3-03d8-4332-9d3c-bd4cedcafff3` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-347d4c48-c75a-40b4-9b3c-d2fe45cc61d6` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-42f79a32-3099-470c-ad0b-1e293bdf66a9` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-230af0c0-98d6-4f08-8a64-552bfd693924` |
| 5 | `POST /v1/accounts` | 503 | 14 | `qa-564110ba-8406-496d-9f4e-98fdc39aeba8` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-a2d4def9-63dd-4481-9101-a224e21b5dfc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-537cf14a-ff28-4012-ab1b-4596970fc768` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-8577af55-b7bc-4e33-9233-fd1ed6f64e34` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3d4b38e7-d52e-4b88-8729-2554bb53b3f6` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-38d3d3f1-0ada-4581-9aaa-d8cdd36433d0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a07888e3-03d8-4332-9d3c-bd4cedcafff3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a07888e3-03d8-4332-9d3c-bd4cedcafff3
Content-Type: application/json

--- request body ---
{"handle":"qa-610d6699d3a5","displayName":"QA 610d6699d3a5","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a07888e3-03d8-4332-9d3c-bd4cedcafff3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-610d6699d3a5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e9293fac-2b75-4f4d-921d-dafa22629a52","handle":"qa-610d6699d3a5","displayName":"QA 610d6699d3a5","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.352377927Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-347d4c48-c75a-40b4-9b3c-d2fe45cc61d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-347d4c48-c75a-40b4-9b3c-d2fe45cc61d6
Content-Type: application/json

--- request body ---
{"handle":"qa-ee14e55dcad8","displayName":"QA ee14e55dcad8","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-347d4c48-c75a-40b4-9b3c-d2fe45cc61d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Location: /v1/accounts/qa-ee14e55dcad8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c36b8a8-3f6e-4532-a19a-5f9bf82d9c23","handle":"qa-ee14e55dcad8","displayName":"QA ee14e55dcad8","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.400342965Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-42f79a32-3099-470c-ad0b-1e293bdf66a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42f79a32-3099-470c-ad0b-1e293bdf66a9
Content-Type: application/json

--- request body ---
{"handle":"qa-610d6699d3a5","password":"****"}

--- response: 200 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-42f79a32-3099-470c-ad0b-1e293bdf66a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e9293fac-2b75-4f4d-921d-dafa22629a52"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-230af0c0-98d6-4f08-8a64-552bfd693924

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-230af0c0-98d6-4f08-8a64-552bfd693924
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ee14e55dcad8","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-230af0c0-98d6-4f08-8a64-552bfd693924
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
Location: /v1/conversations/cnv_5fd93060-3098-47b1-aca1-95048f96e11f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5fd93060-3098-47b1-aca1-95048f96e11f","subject":"Error contract","status":"open","region":"eu","participants":["qa-610d6699d3a5","qa-ee14e55dcad8"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.518185736Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-564110ba-8406-496d-9f4e-98fdc39aeba8

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ae230b90-7dae-4322-8dd0-78d067a9e1ac
X-Correlation-Id: qa-564110ba-8406-496d-9f4e-98fdc39aeba8
Content-Type: application/json

--- request body ---
{"handle":"qa-c74cca9d0d4d","displayName":"QA c74cca9d0d4d","password":"****","region":"eu"}

--- response: 503 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-564110ba-8406-496d-9f4e-98fdc39aeba8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-564110ba-8406-496d-9f4e-98fdc39aeba8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a2d4def9-63dd-4481-9101-a224e21b5dfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2d4def9-63dd-4481-9101-a224e21b5dfc
Content-Type: application/json

--- request body ---
{"handle":"qa-ee14e55dcad8","password":"****"}

--- response: 200 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2d4def9-63dd-4481-9101-a224e21b5dfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c36b8a8-3f6e-4532-a19a-5f9bf82d9c23"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-537cf14a-ff28-4012-ab1b-4596970fc768

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-537cf14a-ff28-4012-ab1b-4596970fc768
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-537cf14a-ff28-4012-ab1b-4596970fc768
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
correlation: qa-8577af55-b7bc-4e33-9233-fd1ed6f64e34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8577af55-b7bc-4e33-9233-fd1ed6f64e34
Content-Type: application/json

--- request body ---
{"handle":"qa-ee14e55dcad8","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8577af55-b7bc-4e33-9233-fd1ed6f64e34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8577af55-b7bc-4e33-9233-fd1ed6f64e34"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d4b38e7-d52e-4b88-8729-2554bb53b3f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d4b38e7-d52e-4b88-8729-2554bb53b3f6
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d4b38e7-d52e-4b88-8729-2554bb53b3f6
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
correlation: qa-38d3d3f1-0ada-4581-9aaa-d8cdd36433d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38d3d3f1-0ada-4581-9aaa-d8cdd36433d0
Content-Type: application/json

--- request body ---
{"handle":"qa-610d6699d3a5","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38d3d3f1-0ada-4581-9aaa-d8cdd36433d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-38d3d3f1-0ada-4581-9aaa-d8cdd36433d0"}
```
