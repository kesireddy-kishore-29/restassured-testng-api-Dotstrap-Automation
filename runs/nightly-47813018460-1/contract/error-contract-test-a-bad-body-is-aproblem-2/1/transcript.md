# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-736e4ad6-bfbf-4aff-bfd1-99120b5defe6` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-b9b5e266-e93f-40d6-b9e2-8a5f0663ed16` |
| 3 | `POST /v1/auth/token` | 200 | 62 | `qa-b4e29083-507e-4773-8044-b58e1d7e2c5b` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-01af87dd-3d99-42b8-a12d-c0698d592915` |
| 5 | `POST /v1/auth/token` | 422 | 57 | `qa-a837d74e-3531-47c6-82d7-b5d96ed56384` |
| 6 | `POST /v1/auth/token` | 200 | 71 | `qa-8114f011-256b-431e-b2fa-1c13c339f948` |
| 7 | `DELETE /v1/accounts/me` | 204 | 65 | `qa-e29be017-ec73-461b-a524-df06c413d40c` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-1d5139ce-7937-4b53-8e7e-6ba08dc40389` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-04a9a482-b91f-4b64-b94d-1c40fa732e52` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-f67e35e5-6890-40df-a993-7db6f0145cef` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-736e4ad6-bfbf-4aff-bfd1-99120b5defe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-736e4ad6-bfbf-4aff-bfd1-99120b5defe6
Content-Type: application/json

--- request body ---
{"handle":"qa-7e8a41e8f14a","displayName":"QA 7e8a41e8f14a","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-736e4ad6-bfbf-4aff-bfd1-99120b5defe6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Location: /v1/accounts/qa-7e8a41e8f14a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ed8600a-3eb4-423e-870d-889e6c015e64","handle":"qa-7e8a41e8f14a","displayName":"QA 7e8a41e8f14a","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.359051035Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b9b5e266-e93f-40d6-b9e2-8a5f0663ed16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9b5e266-e93f-40d6-b9e2-8a5f0663ed16
Content-Type: application/json

--- request body ---
{"handle":"qa-f7387ff0ca2b","displayName":"QA f7387ff0ca2b","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9b5e266-e93f-40d6-b9e2-8a5f0663ed16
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
Location: /v1/accounts/qa-f7387ff0ca2b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_65e5795b-26c0-452e-a8ee-adff501028d9","handle":"qa-f7387ff0ca2b","displayName":"QA f7387ff0ca2b","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.400868742Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b4e29083-507e-4773-8044-b58e1d7e2c5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4e29083-507e-4773-8044-b58e1d7e2c5b
Content-Type: application/json

--- request body ---
{"handle":"qa-7e8a41e8f14a","password":"****"}

--- response: 200 in 62 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4e29083-507e-4773-8044-b58e1d7e2c5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ed8600a-3eb4-423e-870d-889e6c015e64"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-01af87dd-3d99-42b8-a12d-c0698d592915

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01af87dd-3d99-42b8-a12d-c0698d592915
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f7387ff0ca2b","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-01af87dd-3d99-42b8-a12d-c0698d592915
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
Location: /v1/conversations/cnv_cdc05f39-47ba-407d-a5e2-5e21214d0752
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cdc05f39-47ba-407d-a5e2-5e21214d0752","subject":"Error contract","status":"open","region":"eu","participants":["qa-7e8a41e8f14a","qa-f7387ff0ca2b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.540221539Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a837d74e-3531-47c6-82d7-b5d96ed56384

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a837d74e-3531-47c6-82d7-b5d96ed56384
Content-Type: application/json

--- request body ---
{"handle":"qa-7e8a41e8f14a","password":"****","ttlSeconds":0}

--- response: 422 in 57 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a837d74e-3531-47c6-82d7-b5d96ed56384
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-a837d74e-3531-47c6-82d7-b5d96ed56384","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8114f011-256b-431e-b2fa-1c13c339f948

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8114f011-256b-431e-b2fa-1c13c339f948
Content-Type: application/json

--- request body ---
{"handle":"qa-f7387ff0ca2b","password":"****"}

--- response: 200 in 71 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8114f011-256b-431e-b2fa-1c13c339f948
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_65e5795b-26c0-452e-a8ee-adff501028d9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e29be017-ec73-461b-a524-df06c413d40c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e29be017-ec73-461b-a524-df06c413d40c
Content-Type: application/json

--- response: 204 in 65 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e29be017-ec73-461b-a524-df06c413d40c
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
correlation: qa-1d5139ce-7937-4b53-8e7e-6ba08dc40389

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d5139ce-7937-4b53-8e7e-6ba08dc40389
Content-Type: application/json

--- request body ---
{"handle":"qa-f7387ff0ca2b","password":"****"}

--- response: 401 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d5139ce-7937-4b53-8e7e-6ba08dc40389
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1d5139ce-7937-4b53-8e7e-6ba08dc40389"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-04a9a482-b91f-4b64-b94d-1c40fa732e52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04a9a482-b91f-4b64-b94d-1c40fa732e52
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-04a9a482-b91f-4b64-b94d-1c40fa732e52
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
correlation: qa-f67e35e5-6890-40df-a993-7db6f0145cef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f67e35e5-6890-40df-a993-7db6f0145cef
Content-Type: application/json

--- request body ---
{"handle":"qa-7e8a41e8f14a","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f67e35e5-6890-40df-a993-7db6f0145cef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f67e35e5-6890-40df-a993-7db6f0145cef"}
```
