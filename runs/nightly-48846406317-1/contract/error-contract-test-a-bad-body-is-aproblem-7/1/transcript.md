# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-5eae029d-dddd-4c2f-a084-e31d62d302ee` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-77ed0c0f-954b-409a-8335-0f8a89ef393c` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-98b240bb-ed94-4561-a019-fda959049b1e` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-cb0295e0-cadd-4ce6-8cac-e2f29f647246` |
| 5 | `PATCH /v1/accounts/me` | 415 | 14 | `qa-703ac3a0-6e8a-402c-a3c4-c04409e77efb` |
| 6 | `POST /v1/auth/token` | 200 | 71 | `qa-a27e65ce-f9a3-41e8-93d4-e9682d6edd70` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-6b1777f9-7a0c-40e0-9899-0d81bf617b61` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-2344c834-9a6e-4513-b0d6-36a34d72725e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-594b71b1-7ece-4e1b-a6b7-c29274cb676a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-a2b1b13c-f565-4194-ad7d-5ee3adc13ae6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5eae029d-dddd-4c2f-a084-e31d62d302ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eae029d-dddd-4c2f-a084-e31d62d302ee
Content-Type: application/json

--- request body ---
{"handle":"qa-0a57cad26443","displayName":"QA 0a57cad26443","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5eae029d-dddd-4c2f-a084-e31d62d302ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Location: /v1/accounts/qa-0a57cad26443
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eeba77cb-3ba6-404e-8f3a-407cef7ea667","handle":"qa-0a57cad26443","displayName":"QA 0a57cad26443","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.464410205Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-77ed0c0f-954b-409a-8335-0f8a89ef393c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77ed0c0f-954b-409a-8335-0f8a89ef393c
Content-Type: application/json

--- request body ---
{"handle":"qa-3d685dd02fa1","displayName":"QA 3d685dd02fa1","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-77ed0c0f-954b-409a-8335-0f8a89ef393c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 7
Location: /v1/accounts/qa-3d685dd02fa1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cc8ecb23-4007-46e3-861b-25f3826b7af1","handle":"qa-3d685dd02fa1","displayName":"QA 3d685dd02fa1","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.542867062Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-98b240bb-ed94-4561-a019-fda959049b1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98b240bb-ed94-4561-a019-fda959049b1e
Content-Type: application/json

--- request body ---
{"handle":"qa-0a57cad26443","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-98b240bb-ed94-4561-a019-fda959049b1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eeba77cb-3ba6-404e-8f3a-407cef7ea667"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cb0295e0-cadd-4ce6-8cac-e2f29f647246

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb0295e0-cadd-4ce6-8cac-e2f29f647246
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3d685dd02fa1","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb0295e0-cadd-4ce6-8cac-e2f29f647246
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
Location: /v1/conversations/cnv_18920eff-2f93-413f-8db0-4ab785445cc6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_18920eff-2f93-413f-8db0-4ab785445cc6","subject":"Error contract","status":"open","region":"eu","participants":["qa-0a57cad26443","qa-3d685dd02fa1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.613522686Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-703ac3a0-6e8a-402c-a3c4-c04409e77efb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-703ac3a0-6e8a-402c-a3c4-c04409e77efb
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-703ac3a0-6e8a-402c-a3c4-c04409e77efb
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-703ac3a0-6e8a-402c-a3c4-c04409e77efb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a27e65ce-f9a3-41e8-93d4-e9682d6edd70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a27e65ce-f9a3-41e8-93d4-e9682d6edd70
Content-Type: application/json

--- request body ---
{"handle":"qa-3d685dd02fa1","password":"****"}

--- response: 200 in 71 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a27e65ce-f9a3-41e8-93d4-e9682d6edd70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc8ecb23-4007-46e3-861b-25f3826b7af1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b1777f9-7a0c-40e0-9899-0d81bf617b61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b1777f9-7a0c-40e0-9899-0d81bf617b61
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b1777f9-7a0c-40e0-9899-0d81bf617b61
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
correlation: qa-2344c834-9a6e-4513-b0d6-36a34d72725e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2344c834-9a6e-4513-b0d6-36a34d72725e
Content-Type: application/json

--- request body ---
{"handle":"qa-3d685dd02fa1","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2344c834-9a6e-4513-b0d6-36a34d72725e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2344c834-9a6e-4513-b0d6-36a34d72725e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-594b71b1-7ece-4e1b-a6b7-c29274cb676a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-594b71b1-7ece-4e1b-a6b7-c29274cb676a
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-594b71b1-7ece-4e1b-a6b7-c29274cb676a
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
correlation: qa-a2b1b13c-f565-4194-ad7d-5ee3adc13ae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2b1b13c-f565-4194-ad7d-5ee3adc13ae6
Content-Type: application/json

--- request body ---
{"handle":"qa-0a57cad26443","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2b1b13c-f565-4194-ad7d-5ee3adc13ae6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2b1b13c-f565-4194-ad7d-5ee3adc13ae6"}
```
