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
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-09ad72fb-6861-47ab-962b-b15fedf5ccb0` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-4308b420-16a1-4a6b-973e-772e788c94e4` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-e3608729-e3ae-490d-9a68-944131614865` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-cfb674ca-84a0-4dfe-b5f8-3cfc0fb656c0` |
| 5 | `PATCH /v1/accounts/me` | 503 | 27 | `qa-3a111667-3260-4424-a555-2dcff39ac83f` |
| 6 | `POST /v1/auth/token` | 200 | 62 | `qa-ccb1a5bc-8743-4385-a9eb-4ce095178df6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-4cd841e9-0bca-40de-972f-650b52302008` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-940447bc-e3b3-4e14-86e4-da0faf7e029f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-566a4df4-64d7-4c19-9117-9b828e4b73b7` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-6df68e67-0090-4b27-a75e-c579adb952bb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-09ad72fb-6861-47ab-962b-b15fedf5ccb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09ad72fb-6861-47ab-962b-b15fedf5ccb0
Content-Type: application/json

--- request body ---
{"handle":"qa-aaf343d21b74","displayName":"QA aaf343d21b74","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-09ad72fb-6861-47ab-962b-b15fedf5ccb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-aaf343d21b74
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1788ebae-6d0f-40c7-823e-7e3189ced402","handle":"qa-aaf343d21b74","displayName":"QA aaf343d21b74","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.311628916Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4308b420-16a1-4a6b-973e-772e788c94e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4308b420-16a1-4a6b-973e-772e788c94e4
Content-Type: application/json

--- request body ---
{"handle":"qa-9f82071f55fc","displayName":"QA 9f82071f55fc","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-4308b420-16a1-4a6b-973e-772e788c94e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Location: /v1/accounts/qa-9f82071f55fc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4f8acd0d-c6f0-45be-a7d2-ea19c4976abb","handle":"qa-9f82071f55fc","displayName":"QA 9f82071f55fc","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.372976878Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e3608729-e3ae-490d-9a68-944131614865

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3608729-e3ae-490d-9a68-944131614865
Content-Type: application/json

--- request body ---
{"handle":"qa-aaf343d21b74","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3608729-e3ae-490d-9a68-944131614865
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1788ebae-6d0f-40c7-823e-7e3189ced402"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cfb674ca-84a0-4dfe-b5f8-3cfc0fb656c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb674ca-84a0-4dfe-b5f8-3cfc0fb656c0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9f82071f55fc","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfb674ca-84a0-4dfe-b5f8-3cfc0fb656c0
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
Location: /v1/conversations/cnv_44d4bccd-13dd-44db-806d-30acd6b11e82
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_44d4bccd-13dd-44db-806d-30acd6b11e82","subject":"Error contract","status":"open","region":"eu","participants":["qa-aaf343d21b74","qa-9f82071f55fc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.496408986Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3a111667-3260-4424-a555-2dcff39ac83f

--- request headers ---
Accept: application/json
X-Fault-Key: e25264e2-a0bb-4777-80bb-a52cd5798e66
X-Fault: unavailable-once
X-Correlation-Id: qa-3a111667-3260-4424-a555-2dcff39ac83f
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a111667-3260-4424-a555-2dcff39ac83f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-3a111667-3260-4424-a555-2dcff39ac83f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ccb1a5bc-8743-4385-a9eb-4ce095178df6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccb1a5bc-8743-4385-a9eb-4ce095178df6
Content-Type: application/json

--- request body ---
{"handle":"qa-9f82071f55fc","password":"****"}

--- response: 200 in 62 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccb1a5bc-8743-4385-a9eb-4ce095178df6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4f8acd0d-c6f0-45be-a7d2-ea19c4976abb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4cd841e9-0bca-40de-972f-650b52302008

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cd841e9-0bca-40de-972f-650b52302008
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4cd841e9-0bca-40de-972f-650b52302008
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
correlation: qa-940447bc-e3b3-4e14-86e4-da0faf7e029f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-940447bc-e3b3-4e14-86e4-da0faf7e029f
Content-Type: application/json

--- request body ---
{"handle":"qa-9f82071f55fc","password":"****"}

--- response: 401 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-940447bc-e3b3-4e14-86e4-da0faf7e029f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-940447bc-e3b3-4e14-86e4-da0faf7e029f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-566a4df4-64d7-4c19-9117-9b828e4b73b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-566a4df4-64d7-4c19-9117-9b828e4b73b7
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-566a4df4-64d7-4c19-9117-9b828e4b73b7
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
correlation: qa-6df68e67-0090-4b27-a75e-c579adb952bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6df68e67-0090-4b27-a75e-c579adb952bb
Content-Type: application/json

--- request body ---
{"handle":"qa-aaf343d21b74","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6df68e67-0090-4b27-a75e-c579adb952bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6df68e67-0090-4b27-a75e-c579adb952bb"}
```
