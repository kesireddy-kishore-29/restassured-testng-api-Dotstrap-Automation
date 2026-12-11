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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-26a222af-8a6d-4bcf-b815-6902f48796e7` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-1f13b7a8-0285-4a88-bd36-3d4452ae4533` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-1db83edd-95da-43b5-936f-6211261abf66` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-65096925-38e1-4dcb-9cce-ee398908881c` |
| 5 | `PATCH /v1/accounts/me` | 415 | 18 | `qa-0e3b1d32-2c75-413d-b1c4-e20930505cc9` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-901a8f88-6519-4b7c-910e-ea02705a8e71` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-eac8fc5c-1605-41bf-b2c2-ae77a253f91c` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-f33a7413-625a-4c08-9f45-eaf0cd11a3e6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-91e25591-a02d-4c18-b92c-f5903633dc6b` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-a9028541-6331-47f4-9790-487eecfe124c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-26a222af-8a6d-4bcf-b815-6902f48796e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26a222af-8a6d-4bcf-b815-6902f48796e7
Content-Type: application/json

--- request body ---
{"handle":"qa-ab554ecdf7cc","displayName":"QA ab554ecdf7cc","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-26a222af-8a6d-4bcf-b815-6902f48796e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Location: /v1/accounts/qa-ab554ecdf7cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d22d83e5-3f63-46ed-b6e8-7094444f23e6","handle":"qa-ab554ecdf7cc","displayName":"QA ab554ecdf7cc","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.448726870Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1f13b7a8-0285-4a88-bd36-3d4452ae4533

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f13b7a8-0285-4a88-bd36-3d4452ae4533
Content-Type: application/json

--- request body ---
{"handle":"qa-fe63a9ea0147","displayName":"QA fe63a9ea0147","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f13b7a8-0285-4a88-bd36-3d4452ae4533
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Location: /v1/accounts/qa-fe63a9ea0147
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22347cb6-ac4a-4f58-b092-6fdaef5e5405","handle":"qa-fe63a9ea0147","displayName":"QA fe63a9ea0147","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.502924231Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1db83edd-95da-43b5-936f-6211261abf66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1db83edd-95da-43b5-936f-6211261abf66
Content-Type: application/json

--- request body ---
{"handle":"qa-ab554ecdf7cc","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1db83edd-95da-43b5-936f-6211261abf66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d22d83e5-3f63-46ed-b6e8-7094444f23e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-65096925-38e1-4dcb-9cce-ee398908881c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65096925-38e1-4dcb-9cce-ee398908881c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fe63a9ea0147","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-65096925-38e1-4dcb-9cce-ee398908881c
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
Location: /v1/conversations/cnv_55ddc087-fbd6-4c6a-9c58-9a3e30ebe7c7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_55ddc087-fbd6-4c6a-9c58-9a3e30ebe7c7","subject":"Error contract","status":"open","region":"eu","participants":["qa-ab554ecdf7cc","qa-fe63a9ea0147"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.563393428Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-0e3b1d32-2c75-413d-b1c4-e20930505cc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e3b1d32-2c75-413d-b1c4-e20930505cc9
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e3b1d32-2c75-413d-b1c4-e20930505cc9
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-0e3b1d32-2c75-413d-b1c4-e20930505cc9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-901a8f88-6519-4b7c-910e-ea02705a8e71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-901a8f88-6519-4b7c-910e-ea02705a8e71
Content-Type: application/json

--- request body ---
{"handle":"qa-fe63a9ea0147","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-901a8f88-6519-4b7c-910e-ea02705a8e71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22347cb6-ac4a-4f58-b092-6fdaef5e5405"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eac8fc5c-1605-41bf-b2c2-ae77a253f91c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eac8fc5c-1605-41bf-b2c2-ae77a253f91c
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eac8fc5c-1605-41bf-b2c2-ae77a253f91c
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
correlation: qa-f33a7413-625a-4c08-9f45-eaf0cd11a3e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f33a7413-625a-4c08-9f45-eaf0cd11a3e6
Content-Type: application/json

--- request body ---
{"handle":"qa-fe63a9ea0147","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f33a7413-625a-4c08-9f45-eaf0cd11a3e6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f33a7413-625a-4c08-9f45-eaf0cd11a3e6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-91e25591-a02d-4c18-b92c-f5903633dc6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91e25591-a02d-4c18-b92c-f5903633dc6b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-91e25591-a02d-4c18-b92c-f5903633dc6b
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
correlation: qa-a9028541-6331-47f4-9790-487eecfe124c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9028541-6331-47f4-9790-487eecfe124c
Content-Type: application/json

--- request body ---
{"handle":"qa-ab554ecdf7cc","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9028541-6331-47f4-9790-487eecfe124c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a9028541-6331-47f4-9790-487eecfe124c"}
```
