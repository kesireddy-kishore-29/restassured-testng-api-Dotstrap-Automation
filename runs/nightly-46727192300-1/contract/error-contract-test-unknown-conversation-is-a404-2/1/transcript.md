# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-bb424928-588d-4db3-bc09-ed5e10c2adb6` |
| 2 | `POST /v1/auth/token` | 200 | 48 | `qa-e9aa18e5-b8b9-4afa-83b4-caf9e20278f8` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 23 | `qa-d2d03131-5b67-4708-a46d-a48e37c3ae58` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1ef22811-c44f-4ff4-9f24-99fa1f47e614` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-1feef306-d654-45a2-93fa-d8df4179e22f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bb424928-588d-4db3-bc09-ed5e10c2adb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb424928-588d-4db3-bc09-ed5e10c2adb6
Content-Type: application/json

--- request body ---
{"handle":"qa-29adeacd9ab3","displayName":"QA 29adeacd9ab3","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb424928-588d-4db3-bc09-ed5e10c2adb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 5
Location: /v1/accounts/qa-29adeacd9ab3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01779696-c051-4ac7-b36f-92bb4ab3fa20","handle":"qa-29adeacd9ab3","displayName":"QA 29adeacd9ab3","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.977020770Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e9aa18e5-b8b9-4afa-83b4-caf9e20278f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9aa18e5-b8b9-4afa-83b4-caf9e20278f8
Content-Type: application/json

--- request body ---
{"handle":"qa-29adeacd9ab3","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9aa18e5-b8b9-4afa-83b4-caf9e20278f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01779696-c051-4ac7-b36f-92bb4ab3fa20"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-d2d03131-5b67-4708-a46d-a48e37c3ae58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2d03131-5b67-4708-a46d-a48e37c3ae58
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2d03131-5b67-4708-a46d-a48e37c3ae58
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-d2d03131-5b67-4708-a46d-a48e37c3ae58"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ef22811-c44f-4ff4-9f24-99fa1f47e614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ef22811-c44f-4ff4-9f24-99fa1f47e614
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ef22811-c44f-4ff4-9f24-99fa1f47e614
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
correlation: qa-1feef306-d654-45a2-93fa-d8df4179e22f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1feef306-d654-45a2-93fa-d8df4179e22f
Content-Type: application/json

--- request body ---
{"handle":"qa-29adeacd9ab3","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1feef306-d654-45a2-93fa-d8df4179e22f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1feef306-d654-45a2-93fa-d8df4179e22f"}
```
