# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-dc27908d-da33-4e22-9b42-b68c25a3bfbf` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-13d68541-996e-4ab4-b442-99f1424402f0` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 25 | `qa-73597011-55fc-4c4b-9c29-31da5e442d22` |
| 4 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-80b851ce-a727-43a1-b282-a6cd9845e92d` |
| 5 | `POST /v1/auth/token` | 401 | 17 | `qa-2ad3435d-b949-4c16-8e69-add686280f0d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc27908d-da33-4e22-9b42-b68c25a3bfbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc27908d-da33-4e22-9b42-b68c25a3bfbf
Content-Type: application/json

--- request body ---
{"handle":"qa-6c79cdc254d3","displayName":"QA 6c79cdc254d3","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc27908d-da33-4e22-9b42-b68c25a3bfbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 5
Location: /v1/accounts/qa-6c79cdc254d3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7b66113c-6769-4659-850d-0a5369799689","handle":"qa-6c79cdc254d3","displayName":"QA 6c79cdc254d3","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.308191467Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-13d68541-996e-4ab4-b442-99f1424402f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13d68541-996e-4ab4-b442-99f1424402f0
Content-Type: application/json

--- request body ---
{"handle":"qa-6c79cdc254d3","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-13d68541-996e-4ab4-b442-99f1424402f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b66113c-6769-4659-850d-0a5369799689"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-73597011-55fc-4c4b-9c29-31da5e442d22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73597011-55fc-4c4b-9c29-31da5e442d22
Content-Type: application/json

--- response: 404 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73597011-55fc-4c4b-9c29-31da5e442d22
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-73597011-55fc-4c4b-9c29-31da5e442d22"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-80b851ce-a727-43a1-b282-a6cd9845e92d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80b851ce-a727-43a1-b282-a6cd9845e92d
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-80b851ce-a727-43a1-b282-a6cd9845e92d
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
correlation: qa-2ad3435d-b949-4c16-8e69-add686280f0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ad3435d-b949-4c16-8e69-add686280f0d
Content-Type: application/json

--- request body ---
{"handle":"qa-6c79cdc254d3","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ad3435d-b949-4c16-8e69-add686280f0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2ad3435d-b949-4c16-8e69-add686280f0d"}
```
