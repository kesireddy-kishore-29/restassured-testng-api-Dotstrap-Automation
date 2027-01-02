# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-3bec2b4d-50cf-4af6-97de-f1de262ab0a6` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-e7df9e73-7db9-4de7-a32e-4865654fb869` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-d453c2ad-d971-466e-acf9-a2d36d346379` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-9171ad8e-0af2-4d74-bc3b-f74a10e5ffec` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 45 | `qa-5f9f5be2-2f39-4ae8-9079-519cae7ddcfc` |
| 6 | `POST /v1/auth/token` | 200 | 68 | `qa-af26096b-28d8-4318-912b-149fe5eb4724` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f9bf9c1e-cb8e-47cc-9079-978785201e57` |
| 8 | `POST /v1/auth/token` | 401 | 43 | `qa-f11d07d2-e9ec-4d04-baf7-457387fce4de` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-05f966ca-fba0-4226-bd32-153015f1c474` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-4dc029ba-1657-4a71-a6ff-8b10e93accec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3bec2b4d-50cf-4af6-97de-f1de262ab0a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bec2b4d-50cf-4af6-97de-f1de262ab0a6
Content-Type: application/json

--- request body ---
{"handle":"qa-6faff89cc647","displayName":"QA 6faff89cc647","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bec2b4d-50cf-4af6-97de-f1de262ab0a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-6faff89cc647
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63a11b53-4a36-4844-b605-d2fec20c25fc","handle":"qa-6faff89cc647","displayName":"QA 6faff89cc647","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.310985223Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e7df9e73-7db9-4de7-a32e-4865654fb869

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7df9e73-7db9-4de7-a32e-4865654fb869
Content-Type: application/json

--- request body ---
{"handle":"qa-b4cda14489ab","displayName":"QA b4cda14489ab","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7df9e73-7db9-4de7-a32e-4865654fb869
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Location: /v1/accounts/qa-b4cda14489ab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62641ca3-729e-4fc7-b960-0197340dbfc3","handle":"qa-b4cda14489ab","displayName":"QA b4cda14489ab","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.362649180Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d453c2ad-d971-466e-acf9-a2d36d346379

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d453c2ad-d971-466e-acf9-a2d36d346379
Content-Type: application/json

--- request body ---
{"handle":"qa-6faff89cc647","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-d453c2ad-d971-466e-acf9-a2d36d346379
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63a11b53-4a36-4844-b605-d2fec20c25fc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9171ad8e-0af2-4d74-bc3b-f74a10e5ffec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9171ad8e-0af2-4d74-bc3b-f74a10e5ffec
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b4cda14489ab","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9171ad8e-0af2-4d74-bc3b-f74a10e5ffec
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
Location: /v1/conversations/cnv_39b3ac52-c999-4a62-aba0-ac8f9bbe28ba
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_39b3ac52-c999-4a62-aba0-ac8f9bbe28ba","subject":"Error contract","status":"open","region":"eu","participants":["qa-6faff89cc647","qa-b4cda14489ab"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.480108307Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_39b3ac52-c999-4a62-aba0-ac8f9bbe28ba/read
correlation: qa-5f9f5be2-2f39-4ae8-9079-519cae7ddcfc

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 28707ff6-5a9a-49dc-b60b-dcd6b99c6b4b
X-Correlation-Id: qa-5f9f5be2-2f39-4ae8-9079-519cae7ddcfc
Content-Type: application/json

--- response: 503 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f9f5be2-2f39-4ae8-9079-519cae7ddcfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_39b3ac52-c999-4a62-aba0-ac8f9bbe28ba/read","correlationId":"qa-5f9f5be2-2f39-4ae8-9079-519cae7ddcfc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-af26096b-28d8-4318-912b-149fe5eb4724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af26096b-28d8-4318-912b-149fe5eb4724
Content-Type: application/json

--- request body ---
{"handle":"qa-b4cda14489ab","password":"****"}

--- response: 200 in 68 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-af26096b-28d8-4318-912b-149fe5eb4724
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62641ca3-729e-4fc7-b960-0197340dbfc3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9bf9c1e-cb8e-47cc-9079-978785201e57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9bf9c1e-cb8e-47cc-9079-978785201e57
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9bf9c1e-cb8e-47cc-9079-978785201e57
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
correlation: qa-f11d07d2-e9ec-4d04-baf7-457387fce4de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f11d07d2-e9ec-4d04-baf7-457387fce4de
Content-Type: application/json

--- request body ---
{"handle":"qa-b4cda14489ab","password":"****"}

--- response: 401 in 43 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f11d07d2-e9ec-4d04-baf7-457387fce4de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f11d07d2-e9ec-4d04-baf7-457387fce4de"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05f966ca-fba0-4226-bd32-153015f1c474

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05f966ca-fba0-4226-bd32-153015f1c474
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05f966ca-fba0-4226-bd32-153015f1c474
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
correlation: qa-4dc029ba-1657-4a71-a6ff-8b10e93accec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dc029ba-1657-4a71-a6ff-8b10e93accec
Content-Type: application/json

--- request body ---
{"handle":"qa-6faff89cc647","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4dc029ba-1657-4a71-a6ff-8b10e93accec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4dc029ba-1657-4a71-a6ff-8b10e93accec"}
```
