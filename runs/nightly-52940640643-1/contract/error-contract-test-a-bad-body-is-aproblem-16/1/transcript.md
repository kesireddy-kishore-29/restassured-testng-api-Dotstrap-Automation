# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-30ec324e-ad52-4193-bce2-fc154912b821` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-faecd614-7710-4cd0-baeb-c0196a337142` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-3745aa56-f9fc-4e5f-8b27-818bfade5352` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-20f37822-b984-4014-adbe-c838b5f57634` |
| 5 | `POST /v1/credits/purchases` | 415 | 18 | `qa-b1906cf9-79fc-4baa-86af-16855340b6b4` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-eeb6d7da-16e2-4c92-a2f7-2635d95cc7c2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-4b420cca-398f-4553-8341-5e17c0b21713` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-3af3f9eb-9527-42bf-b9be-ef9c0cf3d692` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8d718e7f-35dc-4b1a-b41a-57458a3c0959` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-06c64642-e827-4dd3-a855-71381c0442da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-30ec324e-ad52-4193-bce2-fc154912b821

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30ec324e-ad52-4193-bce2-fc154912b821
Content-Type: application/json

--- request body ---
{"handle":"qa-8ae3e627127e","displayName":"QA 8ae3e627127e","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-30ec324e-ad52-4193-bce2-fc154912b821
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Location: /v1/accounts/qa-8ae3e627127e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a87e81bf-6ec7-4410-9c4f-e9cbb3614d02","handle":"qa-8ae3e627127e","displayName":"QA 8ae3e627127e","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.627390648Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-faecd614-7710-4cd0-baeb-c0196a337142

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faecd614-7710-4cd0-baeb-c0196a337142
Content-Type: application/json

--- request body ---
{"handle":"qa-ab548714ebe6","displayName":"QA ab548714ebe6","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-faecd614-7710-4cd0-baeb-c0196a337142
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Location: /v1/accounts/qa-ab548714ebe6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df915e0c-d082-4236-b15e-dbef25ea623f","handle":"qa-ab548714ebe6","displayName":"QA ab548714ebe6","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.674104839Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3745aa56-f9fc-4e5f-8b27-818bfade5352

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3745aa56-f9fc-4e5f-8b27-818bfade5352
Content-Type: application/json

--- request body ---
{"handle":"qa-8ae3e627127e","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-3745aa56-f9fc-4e5f-8b27-818bfade5352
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a87e81bf-6ec7-4410-9c4f-e9cbb3614d02"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-20f37822-b984-4014-adbe-c838b5f57634

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20f37822-b984-4014-adbe-c838b5f57634
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ab548714ebe6","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-20f37822-b984-4014-adbe-c838b5f57634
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
Location: /v1/conversations/cnv_a290d49f-8548-4d25-b478-5e1c3620611c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a290d49f-8548-4d25-b478-5e1c3620611c","subject":"Error contract","status":"open","region":"eu","participants":["qa-8ae3e627127e","qa-ab548714ebe6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.776857648Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b1906cf9-79fc-4baa-86af-16855340b6b4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-349906fd43804c95ac5ad440afee628e
X-Correlation-Id: qa-b1906cf9-79fc-4baa-86af-16855340b6b4
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1906cf9-79fc-4baa-86af-16855340b6b4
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-b1906cf9-79fc-4baa-86af-16855340b6b4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eeb6d7da-16e2-4c92-a2f7-2635d95cc7c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeb6d7da-16e2-4c92-a2f7-2635d95cc7c2
Content-Type: application/json

--- request body ---
{"handle":"qa-ab548714ebe6","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-eeb6d7da-16e2-4c92-a2f7-2635d95cc7c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df915e0c-d082-4236-b15e-dbef25ea623f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b420cca-398f-4553-8341-5e17c0b21713

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b420cca-398f-4553-8341-5e17c0b21713
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b420cca-398f-4553-8341-5e17c0b21713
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
correlation: qa-3af3f9eb-9527-42bf-b9be-ef9c0cf3d692

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3af3f9eb-9527-42bf-b9be-ef9c0cf3d692
Content-Type: application/json

--- request body ---
{"handle":"qa-ab548714ebe6","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3af3f9eb-9527-42bf-b9be-ef9c0cf3d692
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3af3f9eb-9527-42bf-b9be-ef9c0cf3d692"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d718e7f-35dc-4b1a-b41a-57458a3c0959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d718e7f-35dc-4b1a-b41a-57458a3c0959
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d718e7f-35dc-4b1a-b41a-57458a3c0959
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
correlation: qa-06c64642-e827-4dd3-a855-71381c0442da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06c64642-e827-4dd3-a855-71381c0442da
Content-Type: application/json

--- request body ---
{"handle":"qa-8ae3e627127e","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06c64642-e827-4dd3-a855-71381c0442da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06c64642-e827-4dd3-a855-71381c0442da"}
```
