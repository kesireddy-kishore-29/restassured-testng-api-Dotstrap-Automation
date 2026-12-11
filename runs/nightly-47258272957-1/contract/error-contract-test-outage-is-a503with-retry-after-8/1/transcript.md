# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 67 | `qa-3b419f13-82e7-4b63-90d9-fc8dc40c454d` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-34643f4f-6e24-43df-96fa-4130577bc8c9` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-1bc32ee8-f683-45ec-9f64-0ff8f5cace1b` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-fd56e1ae-a905-42ef-9cef-fbdb4a9653f3` |
| 5 | `GET /v1/conversations/{id}` | 503 | 18 | `qa-e282d849-02ab-4b17-8b4c-c251f7e14c3a` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-c5716e6a-e182-404a-af3b-606f9c57bdcf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-1982c4f3-d96f-4306-8863-de1912a17bd6` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-1cf97412-4e36-4715-ac2e-39de48dc24a0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-4cfb576c-a1b0-47dc-842b-68fb442e2545` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-04cd5922-bd91-4686-9602-2aee7a3b3400` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3b419f13-82e7-4b63-90d9-fc8dc40c454d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b419f13-82e7-4b63-90d9-fc8dc40c454d
Content-Type: application/json

--- request body ---
{"handle":"qa-66ffeade6792","displayName":"QA 66ffeade6792","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b419f13-82e7-4b63-90d9-fc8dc40c454d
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
Location: /v1/accounts/qa-66ffeade6792
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a311ae63-e028-4055-91ac-66a02bbff258","handle":"qa-66ffeade6792","displayName":"QA 66ffeade6792","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.330273358Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-34643f4f-6e24-43df-96fa-4130577bc8c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34643f4f-6e24-43df-96fa-4130577bc8c9
Content-Type: application/json

--- request body ---
{"handle":"qa-33aa7799401e","displayName":"QA 33aa7799401e","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-34643f4f-6e24-43df-96fa-4130577bc8c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 6
Location: /v1/accounts/qa-33aa7799401e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_66a02e0c-e250-4dd4-a22e-8ff7ab17707c","handle":"qa-33aa7799401e","displayName":"QA 33aa7799401e","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.421184281Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1bc32ee8-f683-45ec-9f64-0ff8f5cace1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bc32ee8-f683-45ec-9f64-0ff8f5cace1b
Content-Type: application/json

--- request body ---
{"handle":"qa-66ffeade6792","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bc32ee8-f683-45ec-9f64-0ff8f5cace1b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a311ae63-e028-4055-91ac-66a02bbff258"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fd56e1ae-a905-42ef-9cef-fbdb4a9653f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd56e1ae-a905-42ef-9cef-fbdb4a9653f3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-33aa7799401e","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd56e1ae-a905-42ef-9cef-fbdb4a9653f3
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
Location: /v1/conversations/cnv_df3a2d4e-de53-4405-b9ec-7aebd9ee2dd8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_df3a2d4e-de53-4405-b9ec-7aebd9ee2dd8","subject":"Error contract","status":"open","region":"eu","participants":["qa-66ffeade6792","qa-33aa7799401e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.526293027Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_df3a2d4e-de53-4405-b9ec-7aebd9ee2dd8
correlation: qa-e282d849-02ab-4b17-8b4c-c251f7e14c3a

--- request headers ---
Accept: application/json
X-Fault-Key: 97c7fdfd-300a-4052-96b2-8b7fb913e10e
X-Fault: unavailable-once
X-Correlation-Id: qa-e282d849-02ab-4b17-8b4c-c251f7e14c3a
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e282d849-02ab-4b17-8b4c-c251f7e14c3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_df3a2d4e-de53-4405-b9ec-7aebd9ee2dd8","correlationId":"qa-e282d849-02ab-4b17-8b4c-c251f7e14c3a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c5716e6a-e182-404a-af3b-606f9c57bdcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5716e6a-e182-404a-af3b-606f9c57bdcf
Content-Type: application/json

--- request body ---
{"handle":"qa-33aa7799401e","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5716e6a-e182-404a-af3b-606f9c57bdcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_66a02e0c-e250-4dd4-a22e-8ff7ab17707c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1982c4f3-d96f-4306-8863-de1912a17bd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1982c4f3-d96f-4306-8863-de1912a17bd6
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1982c4f3-d96f-4306-8863-de1912a17bd6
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
correlation: qa-1cf97412-4e36-4715-ac2e-39de48dc24a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cf97412-4e36-4715-ac2e-39de48dc24a0
Content-Type: application/json

--- request body ---
{"handle":"qa-33aa7799401e","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1cf97412-4e36-4715-ac2e-39de48dc24a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1cf97412-4e36-4715-ac2e-39de48dc24a0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4cfb576c-a1b0-47dc-842b-68fb442e2545

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cfb576c-a1b0-47dc-842b-68fb442e2545
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4cfb576c-a1b0-47dc-842b-68fb442e2545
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
correlation: qa-04cd5922-bd91-4686-9602-2aee7a3b3400

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04cd5922-bd91-4686-9602-2aee7a3b3400
Content-Type: application/json

--- request body ---
{"handle":"qa-66ffeade6792","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04cd5922-bd91-4686-9602-2aee7a3b3400
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-04cd5922-bd91-4686-9602-2aee7a3b3400"}
```
