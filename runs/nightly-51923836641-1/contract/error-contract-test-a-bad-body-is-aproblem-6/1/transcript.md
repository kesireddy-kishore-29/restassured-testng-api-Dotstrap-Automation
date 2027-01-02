# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 67 | `qa-0668df7e-800b-4183-885e-7b4e693ac8f9` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-03758ed6-0970-4ed2-8c18-c6704226761c` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-03cb38b4-476d-46b5-b42d-21d7eb217de9` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-77d9edd4-4068-43c0-a422-63f5d43f0b8c` |
| 5 | `PATCH /v1/accounts/me` | 400 | 37 | `qa-76f3ba72-5ec5-4a20-b53e-138f91097a2d` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-e6d01d0f-5603-4ce2-bdae-258f16b2acc6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-bdf3b53b-d43a-46f2-8685-3eef8f9186a9` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-894b7abc-1696-44ad-9202-33c40af86895` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-3d6c0db3-1d24-410c-9979-a884911734cd` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-fad6f6b4-f70d-4b24-8890-49437c183e02` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0668df7e-800b-4183-885e-7b4e693ac8f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0668df7e-800b-4183-885e-7b4e693ac8f9
Content-Type: application/json

--- request body ---
{"handle":"qa-9cb333a9694a","displayName":"QA 9cb333a9694a","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-0668df7e-800b-4183-885e-7b4e693ac8f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Location: /v1/accounts/qa-9cb333a9694a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1dddf2f7-0187-4640-b503-85c5db9777b4","handle":"qa-9cb333a9694a","displayName":"QA 9cb333a9694a","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.851854400Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-03758ed6-0970-4ed2-8c18-c6704226761c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03758ed6-0970-4ed2-8c18-c6704226761c
Content-Type: application/json

--- request body ---
{"handle":"qa-e7563326667a","displayName":"QA e7563326667a","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-03758ed6-0970-4ed2-8c18-c6704226761c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Location: /v1/accounts/qa-e7563326667a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_50af2ffa-b81f-4d33-9e18-b3c14af9cc95","handle":"qa-e7563326667a","displayName":"QA e7563326667a","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.925548275Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-03cb38b4-476d-46b5-b42d-21d7eb217de9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03cb38b4-476d-46b5-b42d-21d7eb217de9
Content-Type: application/json

--- request body ---
{"handle":"qa-9cb333a9694a","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-03cb38b4-476d-46b5-b42d-21d7eb217de9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1dddf2f7-0187-4640-b503-85c5db9777b4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-77d9edd4-4068-43c0-a422-63f5d43f0b8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77d9edd4-4068-43c0-a422-63f5d43f0b8c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e7563326667a","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-77d9edd4-4068-43c0-a422-63f5d43f0b8c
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
Location: /v1/conversations/cnv_d1bfd085-954e-47d8-8f3e-38c4b9ec9b5d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d1bfd085-954e-47d8-8f3e-38c4b9ec9b5d","subject":"Error contract","status":"open","region":"eu","participants":["qa-9cb333a9694a","qa-e7563326667a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.057917921Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-76f3ba72-5ec5-4a20-b53e-138f91097a2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76f3ba72-5ec5-4a20-b53e-138f91097a2d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 37 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76f3ba72-5ec5-4a20-b53e-138f91097a2d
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-76f3ba72-5ec5-4a20-b53e-138f91097a2d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e6d01d0f-5603-4ce2-bdae-258f16b2acc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6d01d0f-5603-4ce2-bdae-258f16b2acc6
Content-Type: application/json

--- request body ---
{"handle":"qa-e7563326667a","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6d01d0f-5603-4ce2-bdae-258f16b2acc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_50af2ffa-b81f-4d33-9e18-b3c14af9cc95"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bdf3b53b-d43a-46f2-8685-3eef8f9186a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdf3b53b-d43a-46f2-8685-3eef8f9186a9
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bdf3b53b-d43a-46f2-8685-3eef8f9186a9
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
correlation: qa-894b7abc-1696-44ad-9202-33c40af86895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-894b7abc-1696-44ad-9202-33c40af86895
Content-Type: application/json

--- request body ---
{"handle":"qa-e7563326667a","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-894b7abc-1696-44ad-9202-33c40af86895
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-894b7abc-1696-44ad-9202-33c40af86895"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d6c0db3-1d24-410c-9979-a884911734cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d6c0db3-1d24-410c-9979-a884911734cd
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d6c0db3-1d24-410c-9979-a884911734cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fad6f6b4-f70d-4b24-8890-49437c183e02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fad6f6b4-f70d-4b24-8890-49437c183e02
Content-Type: application/json

--- request body ---
{"handle":"qa-9cb333a9694a","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fad6f6b4-f70d-4b24-8890-49437c183e02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fad6f6b4-f70d-4b24-8890-49437c183e02"}
```
