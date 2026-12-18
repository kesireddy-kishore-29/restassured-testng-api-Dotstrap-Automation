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
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-a0f64386-3e37-4c07-b2a3-389d4a4ec96d` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-77d54d27-d1de-427f-a571-34ce35ef4174` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-69767483-f067-4ffc-9408-c08680ba8b46` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-795f7573-d20b-437a-9722-7ebc6ba0808c` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 15 | `qa-db7032f5-d291-4ca4-abb2-6a495127a48c` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-ba5a2e1a-68a7-462e-b1ea-2668626890ca` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-5549f978-7f7a-4506-9204-74c482d23fc0` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-7643c74c-9781-4c2a-946e-9dcff7a3e52d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-0d293c84-d6b7-4284-8861-5ef520983178` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-198cf3e6-c06c-46ef-9963-11f91c954586` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a0f64386-3e37-4c07-b2a3-389d4a4ec96d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0f64386-3e37-4c07-b2a3-389d4a4ec96d
Content-Type: application/json

--- request body ---
{"handle":"qa-17e1123af17a","displayName":"QA 17e1123af17a","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0f64386-3e37-4c07-b2a3-389d4a4ec96d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 6
Location: /v1/accounts/qa-17e1123af17a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_554dec80-1ad5-4260-9bcf-fd7e7de22378","handle":"qa-17e1123af17a","displayName":"QA 17e1123af17a","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.368575005Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-77d54d27-d1de-427f-a571-34ce35ef4174

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77d54d27-d1de-427f-a571-34ce35ef4174
Content-Type: application/json

--- request body ---
{"handle":"qa-9047cde25c38","displayName":"QA 9047cde25c38","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-77d54d27-d1de-427f-a571-34ce35ef4174
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 6
Location: /v1/accounts/qa-9047cde25c38
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d151cff1-3b83-4721-ab95-15c826f71968","handle":"qa-9047cde25c38","displayName":"QA 9047cde25c38","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.450885390Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-69767483-f067-4ffc-9408-c08680ba8b46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69767483-f067-4ffc-9408-c08680ba8b46
Content-Type: application/json

--- request body ---
{"handle":"qa-17e1123af17a","password":"****"}

--- response: 200 in 41 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-69767483-f067-4ffc-9408-c08680ba8b46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_554dec80-1ad5-4260-9bcf-fd7e7de22378"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-795f7573-d20b-437a-9722-7ebc6ba0808c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-795f7573-d20b-437a-9722-7ebc6ba0808c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9047cde25c38","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-795f7573-d20b-437a-9722-7ebc6ba0808c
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
Location: /v1/conversations/cnv_c2c70d47-9701-4960-8eae-dfcd4afecaa4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c2c70d47-9701-4960-8eae-dfcd4afecaa4","subject":"Error contract","status":"open","region":"eu","participants":["qa-17e1123af17a","qa-9047cde25c38"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.554271936Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c2c70d47-9701-4960-8eae-dfcd4afecaa4/close
correlation: qa-db7032f5-d291-4ca4-abb2-6a495127a48c

--- request headers ---
Accept: application/json
X-Fault-Key: aca327bc-a478-48a8-938a-57caf25334a3
X-Fault: unavailable-once
X-Correlation-Id: qa-db7032f5-d291-4ca4-abb2-6a495127a48c
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db7032f5-d291-4ca4-abb2-6a495127a48c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_c2c70d47-9701-4960-8eae-dfcd4afecaa4/close","correlationId":"qa-db7032f5-d291-4ca4-abb2-6a495127a48c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ba5a2e1a-68a7-462e-b1ea-2668626890ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba5a2e1a-68a7-462e-b1ea-2668626890ca
Content-Type: application/json

--- request body ---
{"handle":"qa-9047cde25c38","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba5a2e1a-68a7-462e-b1ea-2668626890ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d151cff1-3b83-4721-ab95-15c826f71968"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5549f978-7f7a-4506-9204-74c482d23fc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5549f978-7f7a-4506-9204-74c482d23fc0
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5549f978-7f7a-4506-9204-74c482d23fc0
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
correlation: qa-7643c74c-9781-4c2a-946e-9dcff7a3e52d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7643c74c-9781-4c2a-946e-9dcff7a3e52d
Content-Type: application/json

--- request body ---
{"handle":"qa-9047cde25c38","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7643c74c-9781-4c2a-946e-9dcff7a3e52d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7643c74c-9781-4c2a-946e-9dcff7a3e52d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d293c84-d6b7-4284-8861-5ef520983178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d293c84-d6b7-4284-8861-5ef520983178
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d293c84-d6b7-4284-8861-5ef520983178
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
correlation: qa-198cf3e6-c06c-46ef-9963-11f91c954586

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-198cf3e6-c06c-46ef-9963-11f91c954586
Content-Type: application/json

--- request body ---
{"handle":"qa-17e1123af17a","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-198cf3e6-c06c-46ef-9963-11f91c954586
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-198cf3e6-c06c-46ef-9963-11f91c954586"}
```
