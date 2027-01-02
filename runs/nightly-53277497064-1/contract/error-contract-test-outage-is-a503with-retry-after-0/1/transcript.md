# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 425 | `qa-811c42fd-1667-4031-8c5a-536355431874` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-478cc04d-618b-4493-bc1f-5a1b3787d53b` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-806e18d4-abb4-4fe1-bf90-54a761a0268e` |
| 4 | `POST /v1/conversations` | 201 | 70 | `qa-e53ef4f3-ecb0-4572-81a9-6e994278d137` |
| 5 | `POST /v1/auth/token` | 503 | 14 | `qa-5a0790ac-09e2-4570-85f9-939cce3fa432` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-59ddf0b5-807e-44ec-a8c6-5bb2d67795e0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-f2fa5ea6-2ae0-4fbf-9744-a1ae9b0a0663` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-37c960cd-c31d-4e0a-9e20-7da3c2b053ca` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-40422266-a52e-4fc0-9dc2-10bd9546b85c` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-f3cfd817-4d0e-411f-b536-88715a1cf242` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-811c42fd-1667-4031-8c5a-536355431874

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-811c42fd-1667-4031-8c5a-536355431874
Content-Type: application/json

--- request body ---
{"handle":"qa-7cef18fc728f","displayName":"QA 7cef18fc728f","password":"****","region":"eu"}

--- response: 201 in 425 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-811c42fd-1667-4031-8c5a-536355431874
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-7cef18fc728f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f4cd931d-6c70-41c0-9196-3169ad20d41d","handle":"qa-7cef18fc728f","displayName":"QA 7cef18fc728f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.790022802Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-478cc04d-618b-4493-bc1f-5a1b3787d53b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-478cc04d-618b-4493-bc1f-5a1b3787d53b
Content-Type: application/json

--- request body ---
{"handle":"qa-fcf5e57de5ca","displayName":"QA fcf5e57de5ca","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-478cc04d-618b-4493-bc1f-5a1b3787d53b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-fcf5e57de5ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bbe82132-996a-4347-9bca-8a855a9893d7","handle":"qa-fcf5e57de5ca","displayName":"QA fcf5e57de5ca","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.149737058Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-806e18d4-abb4-4fe1-bf90-54a761a0268e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-806e18d4-abb4-4fe1-bf90-54a761a0268e
Content-Type: application/json

--- request body ---
{"handle":"qa-7cef18fc728f","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-806e18d4-abb4-4fe1-bf90-54a761a0268e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f4cd931d-6c70-41c0-9196-3169ad20d41d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e53ef4f3-ecb0-4572-81a9-6e994278d137

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e53ef4f3-ecb0-4572-81a9-6e994278d137
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fcf5e57de5ca","subject":"Error contract","message":"Hi"}

--- response: 201 in 70 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-e53ef4f3-ecb0-4572-81a9-6e994278d137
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
Location: /v1/conversations/cnv_c43c91da-9d81-489d-964f-c06aca9f949f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c43c91da-9d81-489d-964f-c06aca9f949f","subject":"Error contract","status":"open","region":"eu","participants":["qa-7cef18fc728f","qa-fcf5e57de5ca"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.345812491Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-5a0790ac-09e2-4570-85f9-939cce3fa432

--- request headers ---
Accept: application/json
X-Fault-Key: 95a91f78-c9bb-4f42-864f-7f18a49d8426
X-Fault: unavailable-once
X-Correlation-Id: qa-5a0790ac-09e2-4570-85f9-939cce3fa432
Content-Type: application/json

--- request body ---
{"handle":"qa-7cef18fc728f","password":"****"}

--- response: 503 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a0790ac-09e2-4570-85f9-939cce3fa432
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-5a0790ac-09e2-4570-85f9-939cce3fa432"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-59ddf0b5-807e-44ec-a8c6-5bb2d67795e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59ddf0b5-807e-44ec-a8c6-5bb2d67795e0
Content-Type: application/json

--- request body ---
{"handle":"qa-fcf5e57de5ca","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-59ddf0b5-807e-44ec-a8c6-5bb2d67795e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bbe82132-996a-4347-9bca-8a855a9893d7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2fa5ea6-2ae0-4fbf-9744-a1ae9b0a0663

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2fa5ea6-2ae0-4fbf-9744-a1ae9b0a0663
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2fa5ea6-2ae0-4fbf-9744-a1ae9b0a0663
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
correlation: qa-37c960cd-c31d-4e0a-9e20-7da3c2b053ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37c960cd-c31d-4e0a-9e20-7da3c2b053ca
Content-Type: application/json

--- request body ---
{"handle":"qa-fcf5e57de5ca","password":"****"}

--- response: 401 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37c960cd-c31d-4e0a-9e20-7da3c2b053ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37c960cd-c31d-4e0a-9e20-7da3c2b053ca"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-40422266-a52e-4fc0-9dc2-10bd9546b85c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40422266-a52e-4fc0-9dc2-10bd9546b85c
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-40422266-a52e-4fc0-9dc2-10bd9546b85c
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
correlation: qa-f3cfd817-4d0e-411f-b536-88715a1cf242

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3cfd817-4d0e-411f-b536-88715a1cf242
Content-Type: application/json

--- request body ---
{"handle":"qa-7cef18fc728f","password":"****"}

--- response: 401 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3cfd817-4d0e-411f-b536-88715a1cf242
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3cfd817-4d0e-411f-b536-88715a1cf242"}
```
