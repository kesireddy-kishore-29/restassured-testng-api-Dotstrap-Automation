# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-b8b8a677-c275-4331-a988-819bbbed736b` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-fb02b85c-8e69-45f3-9706-66ef358967f9` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-29344d5c-3d53-48f1-a449-aab8235f9cd9` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-ad6ffda3-7312-41ed-8762-b4134eee9cae` |
| 5 | `POST /v1/auth/token` | 400 | 7 | `qa-2e92c2b3-61d2-4583-8b53-7996cc7093e6` |
| 6 | `POST /v1/auth/token` | 200 | 57 | `qa-efc9635a-5013-4672-a50f-338b2a3d0039` |
| 7 | `DELETE /v1/accounts/me` | 204 | 68 | `qa-48f21489-d23a-4dac-ad55-e15acca8d904` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-cd630b96-8715-454f-94d3-2e4292127b87` |
| 9 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-7cfd599c-9118-437e-b5b2-fe4812313934` |
| 10 | `POST /v1/auth/token` | 401 | 32 | `qa-354b3fe8-f22c-4788-9aa6-3369a3eed84a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b8b8a677-c275-4331-a988-819bbbed736b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8b8a677-c275-4331-a988-819bbbed736b
Content-Type: application/json

--- request body ---
{"handle":"qa-2481e143ac37","displayName":"QA 2481e143ac37","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8b8a677-c275-4331-a988-819bbbed736b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-2481e143ac37
X-Served-Region: eu
Content-Length: 181

{"id":"acc_17ea23a0-319e-4a55-81a8-af7809eeb1ca","handle":"qa-2481e143ac37","displayName":"QA 2481e143ac37","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.919265339Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fb02b85c-8e69-45f3-9706-66ef358967f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb02b85c-8e69-45f3-9706-66ef358967f9
Content-Type: application/json

--- request body ---
{"handle":"qa-ee3ded66f01e","displayName":"QA ee3ded66f01e","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb02b85c-8e69-45f3-9706-66ef358967f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-ee3ded66f01e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_167b2a75-aae3-46da-9ec3-0b4f0c268e0c","handle":"qa-ee3ded66f01e","displayName":"QA ee3ded66f01e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.951412750Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-29344d5c-3d53-48f1-a449-aab8235f9cd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29344d5c-3d53-48f1-a449-aab8235f9cd9
Content-Type: application/json

--- request body ---
{"handle":"qa-2481e143ac37","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-29344d5c-3d53-48f1-a449-aab8235f9cd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_17ea23a0-319e-4a55-81a8-af7809eeb1ca"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ad6ffda3-7312-41ed-8762-b4134eee9cae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad6ffda3-7312-41ed-8762-b4134eee9cae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ee3ded66f01e","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad6ffda3-7312-41ed-8762-b4134eee9cae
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
Location: /v1/conversations/cnv_0ff42ff2-98be-42b5-a8d2-cff9c366d8d2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0ff42ff2-98be-42b5-a8d2-cff9c366d8d2","subject":"Error contract","status":"open","region":"eu","participants":["qa-2481e143ac37","qa-ee3ded66f01e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.043246596Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2e92c2b3-61d2-4583-8b53-7996cc7093e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e92c2b3-61d2-4583-8b53-7996cc7093e6
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e92c2b3-61d2-4583-8b53-7996cc7093e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-2e92c2b3-61d2-4583-8b53-7996cc7093e6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-efc9635a-5013-4672-a50f-338b2a3d0039

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efc9635a-5013-4672-a50f-338b2a3d0039
Content-Type: application/json

--- request body ---
{"handle":"qa-ee3ded66f01e","password":"****"}

--- response: 200 in 57 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-efc9635a-5013-4672-a50f-338b2a3d0039
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_167b2a75-aae3-46da-9ec3-0b4f0c268e0c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48f21489-d23a-4dac-ad55-e15acca8d904

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48f21489-d23a-4dac-ad55-e15acca8d904
Content-Type: application/json

--- response: 204 in 68 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48f21489-d23a-4dac-ad55-e15acca8d904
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
correlation: qa-cd630b96-8715-454f-94d3-2e4292127b87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd630b96-8715-454f-94d3-2e4292127b87
Content-Type: application/json

--- request body ---
{"handle":"qa-ee3ded66f01e","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd630b96-8715-454f-94d3-2e4292127b87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cd630b96-8715-454f-94d3-2e4292127b87"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7cfd599c-9118-437e-b5b2-fe4812313934

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cfd599c-9118-437e-b5b2-fe4812313934
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7cfd599c-9118-437e-b5b2-fe4812313934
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
correlation: qa-354b3fe8-f22c-4788-9aa6-3369a3eed84a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-354b3fe8-f22c-4788-9aa6-3369a3eed84a
Content-Type: application/json

--- request body ---
{"handle":"qa-2481e143ac37","password":"****"}

--- response: 401 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-354b3fe8-f22c-4788-9aa6-3369a3eed84a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-354b3fe8-f22c-4788-9aa6-3369a3eed84a"}
```
