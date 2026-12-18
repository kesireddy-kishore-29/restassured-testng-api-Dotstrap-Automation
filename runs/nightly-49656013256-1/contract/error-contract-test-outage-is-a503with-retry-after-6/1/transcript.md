# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-41a3c0e6-a26d-4a02-aeae-55e7612c88e1` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-162f0a61-918a-40d9-a279-29f553644736` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-5730f71c-7df6-4384-9a77-36698da24da2` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-5f33c1dd-4766-4cc8-a36e-026c36a1e6f6` |
| 5 | `POST /v1/conversations` | 503 | 4 | `qa-f64af7f0-d2d4-49d4-811c-a5f2644b49d7` |
| 6 | `POST /v1/auth/token` | 200 | 51 | `qa-c6ee06f9-3e5c-4b28-8ef6-2608758f0bae` |
| 7 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-d722f675-896c-4252-8af9-98b788da4ed1` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-2a78fac0-fac9-4dbb-afa8-a653c743093b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f8dd037a-d15a-4a5b-8f87-8b96fbdf8cb5` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-1e59c64f-d349-4fdc-a702-52dc70984753` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-41a3c0e6-a26d-4a02-aeae-55e7612c88e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41a3c0e6-a26d-4a02-aeae-55e7612c88e1
Content-Type: application/json

--- request body ---
{"handle":"qa-daaff1555921","displayName":"QA daaff1555921","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-41a3c0e6-a26d-4a02-aeae-55e7612c88e1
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
Location: /v1/accounts/qa-daaff1555921
X-Served-Region: eu
Content-Length: 181

{"id":"acc_39a3a64e-de36-4923-82a9-bc82914901e6","handle":"qa-daaff1555921","displayName":"QA daaff1555921","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.461420234Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-162f0a61-918a-40d9-a279-29f553644736

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-162f0a61-918a-40d9-a279-29f553644736
Content-Type: application/json

--- request body ---
{"handle":"qa-3ef49d0156fc","displayName":"QA 3ef49d0156fc","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-162f0a61-918a-40d9-a279-29f553644736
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
Location: /v1/accounts/qa-3ef49d0156fc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_254a3569-13b1-45f8-8298-013e576e6599","handle":"qa-3ef49d0156fc","displayName":"QA 3ef49d0156fc","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.524888082Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5730f71c-7df6-4384-9a77-36698da24da2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5730f71c-7df6-4384-9a77-36698da24da2
Content-Type: application/json

--- request body ---
{"handle":"qa-daaff1555921","password":"****"}

--- response: 200 in 51 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-5730f71c-7df6-4384-9a77-36698da24da2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_39a3a64e-de36-4923-82a9-bc82914901e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5f33c1dd-4766-4cc8-a36e-026c36a1e6f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f33c1dd-4766-4cc8-a36e-026c36a1e6f6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3ef49d0156fc","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f33c1dd-4766-4cc8-a36e-026c36a1e6f6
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
Location: /v1/conversations/cnv_419ffe71-5fc2-47a8-9bbd-f7a91b64e9ec
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_419ffe71-5fc2-47a8-9bbd-f7a91b64e9ec","subject":"Error contract","status":"open","region":"eu","participants":["qa-daaff1555921","qa-3ef49d0156fc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.609965536Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f64af7f0-d2d4-49d4-811c-a5f2644b49d7

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d1b07746-8bbd-4be7-9337-79cc7413268e
X-Correlation-Id: qa-f64af7f0-d2d4-49d4-811c-a5f2644b49d7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-daaff1555921","subject":"Probe","message":"Hi"}

--- response: 503 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f64af7f0-d2d4-49d4-811c-a5f2644b49d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-f64af7f0-d2d4-49d4-811c-a5f2644b49d7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c6ee06f9-3e5c-4b28-8ef6-2608758f0bae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6ee06f9-3e5c-4b28-8ef6-2608758f0bae
Content-Type: application/json

--- request body ---
{"handle":"qa-3ef49d0156fc","password":"****"}

--- response: 200 in 51 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6ee06f9-3e5c-4b28-8ef6-2608758f0bae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_254a3569-13b1-45f8-8298-013e576e6599"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d722f675-896c-4252-8af9-98b788da4ed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d722f675-896c-4252-8af9-98b788da4ed1
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d722f675-896c-4252-8af9-98b788da4ed1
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
correlation: qa-2a78fac0-fac9-4dbb-afa8-a653c743093b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a78fac0-fac9-4dbb-afa8-a653c743093b
Content-Type: application/json

--- request body ---
{"handle":"qa-3ef49d0156fc","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a78fac0-fac9-4dbb-afa8-a653c743093b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a78fac0-fac9-4dbb-afa8-a653c743093b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8dd037a-d15a-4a5b-8f87-8b96fbdf8cb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8dd037a-d15a-4a5b-8f87-8b96fbdf8cb5
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8dd037a-d15a-4a5b-8f87-8b96fbdf8cb5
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
correlation: qa-1e59c64f-d349-4fdc-a702-52dc70984753

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e59c64f-d349-4fdc-a702-52dc70984753
Content-Type: application/json

--- request body ---
{"handle":"qa-daaff1555921","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e59c64f-d349-4fdc-a702-52dc70984753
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e59c64f-d349-4fdc-a702-52dc70984753"}
```
