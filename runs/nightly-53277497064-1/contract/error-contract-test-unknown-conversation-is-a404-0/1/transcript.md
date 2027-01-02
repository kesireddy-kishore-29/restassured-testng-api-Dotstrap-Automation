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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-04db321d-aff1-4de8-ab0d-dea63ebffcaa` |
| 2 | `POST /v1/auth/token` | 200 | 36 | `qa-2d4701a4-2e6c-4f48-9588-5fe8fa588543` |
| 3 | `GET /v1/conversations/{id}` | 404 | 13 | `qa-8d9c46e5-6480-4e3b-815a-479533abcb2a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-b8027bd6-e6d6-4563-a0d2-f7de06b9094c` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-36d8053b-7d08-4df4-9796-07cbd7cdde36` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-04db321d-aff1-4de8-ab0d-dea63ebffcaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04db321d-aff1-4de8-ab0d-dea63ebffcaa
Content-Type: application/json

--- request body ---
{"handle":"qa-cf8f6d71953e","displayName":"QA cf8f6d71953e","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-04db321d-aff1-4de8-ab0d-dea63ebffcaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Location: /v1/accounts/qa-cf8f6d71953e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_10088ecc-aa36-4caa-a8eb-a3ae4757d58f","handle":"qa-cf8f6d71953e","displayName":"QA cf8f6d71953e","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.015378710Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2d4701a4-2e6c-4f48-9588-5fe8fa588543

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d4701a4-2e6c-4f48-9588-5fe8fa588543
Content-Type: application/json

--- request body ---
{"handle":"qa-cf8f6d71953e","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d4701a4-2e6c-4f48-9588-5fe8fa588543
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_10088ecc-aa36-4caa-a8eb-a3ae4757d58f"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-8d9c46e5-6480-4e3b-815a-479533abcb2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d9c46e5-6480-4e3b-815a-479533abcb2a
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d9c46e5-6480-4e3b-815a-479533abcb2a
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-8d9c46e5-6480-4e3b-815a-479533abcb2a"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8027bd6-e6d6-4563-a0d2-f7de06b9094c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8027bd6-e6d6-4563-a0d2-f7de06b9094c
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8027bd6-e6d6-4563-a0d2-f7de06b9094c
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
correlation: qa-36d8053b-7d08-4df4-9796-07cbd7cdde36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36d8053b-7d08-4df4-9796-07cbd7cdde36
Content-Type: application/json

--- request body ---
{"handle":"qa-cf8f6d71953e","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36d8053b-7d08-4df4-9796-07cbd7cdde36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36d8053b-7d08-4df4-9796-07cbd7cdde36"}
```
