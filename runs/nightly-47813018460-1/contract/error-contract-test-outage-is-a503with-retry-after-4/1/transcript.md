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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-587e9602-38c7-4c87-8940-ceb28a40afb1` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-e93de4ed-4bcf-4d68-bba8-a04b2a39e2c8` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-9de658c7-e1a8-4a37-88f8-c5b32aa33c3b` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-a293ff87-7347-4971-88c1-373d7c075188` |
| 5 | `DELETE /v1/accounts/me` | 503 | 16 | `qa-a2454b38-8c41-4e40-b4b6-32c815a90f01` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-f67ec337-a558-43a2-8a3e-e1ba1ab9e554` |
| 7 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-178b9126-a4fa-45e2-982d-d89eb6e59313` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-11e80c7c-d802-483a-850d-778a10ba9099` |
| 9 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-f47ff7af-dc26-4ff5-bc70-ecd76fea1d8c` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-5bfc3dc8-d935-403a-9b89-17cb18b2ffa8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-587e9602-38c7-4c87-8940-ceb28a40afb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-587e9602-38c7-4c87-8940-ceb28a40afb1
Content-Type: application/json

--- request body ---
{"handle":"qa-0929db9dce49","displayName":"QA 0929db9dce49","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-587e9602-38c7-4c87-8940-ceb28a40afb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Location: /v1/accounts/qa-0929db9dce49
X-Served-Region: eu
Content-Length: 181

{"id":"acc_780c6a0c-e51b-4e4b-8dad-95077402044f","handle":"qa-0929db9dce49","displayName":"QA 0929db9dce49","region":"eu","role":"user","createdAt":"2026-12-07T11:44:50.971521064Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e93de4ed-4bcf-4d68-bba8-a04b2a39e2c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e93de4ed-4bcf-4d68-bba8-a04b2a39e2c8
Content-Type: application/json

--- request body ---
{"handle":"qa-2852354f4ebf","displayName":"QA 2852354f4ebf","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e93de4ed-4bcf-4d68-bba8-a04b2a39e2c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Location: /v1/accounts/qa-2852354f4ebf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce95a873-7fae-4a3e-b55e-693274b50d64","handle":"qa-2852354f4ebf","displayName":"QA 2852354f4ebf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.010424980Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9de658c7-e1a8-4a37-88f8-c5b32aa33c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9de658c7-e1a8-4a37-88f8-c5b32aa33c3b
Content-Type: application/json

--- request body ---
{"handle":"qa-0929db9dce49","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9de658c7-e1a8-4a37-88f8-c5b32aa33c3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_780c6a0c-e51b-4e4b-8dad-95077402044f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a293ff87-7347-4971-88c1-373d7c075188

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a293ff87-7347-4971-88c1-373d7c075188
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2852354f4ebf","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a293ff87-7347-4971-88c1-373d7c075188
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
Location: /v1/conversations/cnv_4e504e83-b22d-4453-ab6a-cdffb36e08fb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4e504e83-b22d-4453-ab6a-cdffb36e08fb","subject":"Error contract","status":"open","region":"eu","participants":["qa-0929db9dce49","qa-2852354f4ebf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.092802421Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2454b38-8c41-4e40-b4b6-32c815a90f01

--- request headers ---
Accept: application/json
X-Fault-Key: abc7c30a-6499-4ee1-a0be-fa7b5c49e1f2
X-Fault: unavailable-once
X-Correlation-Id: qa-a2454b38-8c41-4e40-b4b6-32c815a90f01
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2454b38-8c41-4e40-b4b6-32c815a90f01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-a2454b38-8c41-4e40-b4b6-32c815a90f01"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f67ec337-a558-43a2-8a3e-e1ba1ab9e554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f67ec337-a558-43a2-8a3e-e1ba1ab9e554
Content-Type: application/json

--- request body ---
{"handle":"qa-2852354f4ebf","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-f67ec337-a558-43a2-8a3e-e1ba1ab9e554
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce95a873-7fae-4a3e-b55e-693274b50d64"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-178b9126-a4fa-45e2-982d-d89eb6e59313

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-178b9126-a4fa-45e2-982d-d89eb6e59313
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-178b9126-a4fa-45e2-982d-d89eb6e59313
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
correlation: qa-11e80c7c-d802-483a-850d-778a10ba9099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11e80c7c-d802-483a-850d-778a10ba9099
Content-Type: application/json

--- request body ---
{"handle":"qa-2852354f4ebf","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11e80c7c-d802-483a-850d-778a10ba9099
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-11e80c7c-d802-483a-850d-778a10ba9099"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f47ff7af-dc26-4ff5-bc70-ecd76fea1d8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f47ff7af-dc26-4ff5-bc70-ecd76fea1d8c
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f47ff7af-dc26-4ff5-bc70-ecd76fea1d8c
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
correlation: qa-5bfc3dc8-d935-403a-9b89-17cb18b2ffa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bfc3dc8-d935-403a-9b89-17cb18b2ffa8
Content-Type: application/json

--- request body ---
{"handle":"qa-0929db9dce49","password":"****"}

--- response: 401 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bfc3dc8-d935-403a-9b89-17cb18b2ffa8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5bfc3dc8-d935-403a-9b89-17cb18b2ffa8"}
```
