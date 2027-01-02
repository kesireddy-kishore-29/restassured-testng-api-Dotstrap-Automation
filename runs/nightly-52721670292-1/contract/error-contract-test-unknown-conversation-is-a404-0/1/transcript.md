# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-42088b55-6780-4fdb-902a-eeb42970f0d6` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-5907d22f-cefa-49c7-b537-ea825c005c61` |
| 3 | `GET /v1/conversations/{id}` | 404 | 17 | `qa-166e426f-a720-4579-bbcc-074b25e40811` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-32b4dda1-f6e4-448e-b04a-7493c925aa52` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-94a0a656-984f-4eef-afee-0649ad12c406` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-42088b55-6780-4fdb-902a-eeb42970f0d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42088b55-6780-4fdb-902a-eeb42970f0d6
Content-Type: application/json

--- request body ---
{"handle":"qa-62aaf9ea4fb8","displayName":"QA 62aaf9ea4fb8","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-42088b55-6780-4fdb-902a-eeb42970f0d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 7
Location: /v1/accounts/qa-62aaf9ea4fb8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68b44cce-f4c5-4422-a150-ca5bfd1e24c5","handle":"qa-62aaf9ea4fb8","displayName":"QA 62aaf9ea4fb8","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.775713325Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5907d22f-cefa-49c7-b537-ea825c005c61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5907d22f-cefa-49c7-b537-ea825c005c61
Content-Type: application/json

--- request body ---
{"handle":"qa-62aaf9ea4fb8","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5907d22f-cefa-49c7-b537-ea825c005c61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68b44cce-f4c5-4422-a150-ca5bfd1e24c5"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-166e426f-a720-4579-bbcc-074b25e40811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-166e426f-a720-4579-bbcc-074b25e40811
Content-Type: application/json

--- response: 404 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-166e426f-a720-4579-bbcc-074b25e40811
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-166e426f-a720-4579-bbcc-074b25e40811"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-32b4dda1-f6e4-448e-b04a-7493c925aa52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32b4dda1-f6e4-448e-b04a-7493c925aa52
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-32b4dda1-f6e4-448e-b04a-7493c925aa52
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-94a0a656-984f-4eef-afee-0649ad12c406

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94a0a656-984f-4eef-afee-0649ad12c406
Content-Type: application/json

--- request body ---
{"handle":"qa-62aaf9ea4fb8","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94a0a656-984f-4eef-afee-0649ad12c406
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94a0a656-984f-4eef-afee-0649ad12c406"}
```
