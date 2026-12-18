# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-63ee6d63-aba7-4f5b-979d-7179e71309c4` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-33bf618d-b259-41ad-be74-f75f1d8ffc87` |
| 3 | `POST /v1/auth/token` | 200 | 77 | `qa-e043acd5-599c-4e5f-a4d3-c39a815977ac` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-e7051bf0-db59-49bb-91eb-b0add471ebde` |
| 5 | `DELETE /v1/accounts/me` | 503 | 26 | `qa-7394ec53-972a-47d9-af24-7d8d1fa6902d` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-6b06a46a-df8f-44c8-b216-572a57bca3a1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-ab17557f-1c6a-4aca-8267-9b6344c922f3` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-28934d79-b70d-4dd0-8412-481ebc079c74` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-dd902ffa-e188-4065-85fa-322ac3b199f4` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-3b9edc80-6655-40e8-b0ed-dd379c26c826` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63ee6d63-aba7-4f5b-979d-7179e71309c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63ee6d63-aba7-4f5b-979d-7179e71309c4
Content-Type: application/json

--- request body ---
{"handle":"qa-7dfc1941cf58","displayName":"QA 7dfc1941cf58","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-63ee6d63-aba7-4f5b-979d-7179e71309c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Location: /v1/accounts/qa-7dfc1941cf58
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ac2f6ba-d58f-411e-a3be-a7e24b0574e3","handle":"qa-7dfc1941cf58","displayName":"QA 7dfc1941cf58","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.370626445Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-33bf618d-b259-41ad-be74-f75f1d8ffc87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33bf618d-b259-41ad-be74-f75f1d8ffc87
Content-Type: application/json

--- request body ---
{"handle":"qa-752c4a09fd0b","displayName":"QA 752c4a09fd0b","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-33bf618d-b259-41ad-be74-f75f1d8ffc87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Location: /v1/accounts/qa-752c4a09fd0b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d2ca068-0173-42fc-ac84-6c38fc8c875e","handle":"qa-752c4a09fd0b","displayName":"QA 752c4a09fd0b","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.452925857Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e043acd5-599c-4e5f-a4d3-c39a815977ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e043acd5-599c-4e5f-a4d3-c39a815977ac
Content-Type: application/json

--- request body ---
{"handle":"qa-7dfc1941cf58","password":"****"}

--- response: 200 in 77 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e043acd5-599c-4e5f-a4d3-c39a815977ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ac2f6ba-d58f-411e-a3be-a7e24b0574e3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e7051bf0-db59-49bb-91eb-b0add471ebde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7051bf0-db59-49bb-91eb-b0add471ebde
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-752c4a09fd0b","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7051bf0-db59-49bb-91eb-b0add471ebde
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
Location: /v1/conversations/cnv_f685acec-bd89-4f89-9a29-33f1e7d230e4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f685acec-bd89-4f89-9a29-33f1e7d230e4","subject":"Error contract","status":"open","region":"eu","participants":["qa-7dfc1941cf58","qa-752c4a09fd0b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.572098447Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7394ec53-972a-47d9-af24-7d8d1fa6902d

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 9c972617-0357-4dc7-b159-8d64dd813e61
X-Correlation-Id: qa-7394ec53-972a-47d9-af24-7d8d1fa6902d
Content-Type: application/json

--- response: 503 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7394ec53-972a-47d9-af24-7d8d1fa6902d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-7394ec53-972a-47d9-af24-7d8d1fa6902d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6b06a46a-df8f-44c8-b216-572a57bca3a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b06a46a-df8f-44c8-b216-572a57bca3a1
Content-Type: application/json

--- request body ---
{"handle":"qa-752c4a09fd0b","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b06a46a-df8f-44c8-b216-572a57bca3a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d2ca068-0173-42fc-ac84-6c38fc8c875e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ab17557f-1c6a-4aca-8267-9b6344c922f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab17557f-1c6a-4aca-8267-9b6344c922f3
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ab17557f-1c6a-4aca-8267-9b6344c922f3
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
correlation: qa-28934d79-b70d-4dd0-8412-481ebc079c74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28934d79-b70d-4dd0-8412-481ebc079c74
Content-Type: application/json

--- request body ---
{"handle":"qa-752c4a09fd0b","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28934d79-b70d-4dd0-8412-481ebc079c74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28934d79-b70d-4dd0-8412-481ebc079c74"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd902ffa-e188-4065-85fa-322ac3b199f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd902ffa-e188-4065-85fa-322ac3b199f4
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dd902ffa-e188-4065-85fa-322ac3b199f4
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
correlation: qa-3b9edc80-6655-40e8-b0ed-dd379c26c826

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b9edc80-6655-40e8-b0ed-dd379c26c826
Content-Type: application/json

--- request body ---
{"handle":"qa-7dfc1941cf58","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b9edc80-6655-40e8-b0ed-dd379c26c826
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b9edc80-6655-40e8-b0ed-dd379c26c826"}
```
