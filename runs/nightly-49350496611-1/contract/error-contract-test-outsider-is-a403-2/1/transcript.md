# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-df13158f-f3fc-4986-8854-5692f266fca8` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-eb9d5c52-798d-48bc-8470-0ee87947d63a` |
| 3 | `POST /v1/accounts` | 201 | 39 | `qa-3220f91f-3bcf-4bdb-b839-6e487f973b53` |
| 4 | `POST /v1/auth/token` | 200 | 21 | `qa-03f1439b-e8d3-421a-9c75-fe290ce38417` |
| 5 | `POST /v1/conversations` | 201 | 7 | `qa-e0209de5-7370-48e1-802a-c22644249c90` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-82d5f8fe-5b8d-4a14-b824-d532b58fd969` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 12 | `qa-2e63ca34-2d9e-476a-8355-39d47789f1e2` |
| 8 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-8a1d346d-2400-46fd-b641-a365d4e03974` |
| 9 | `POST /v1/auth/token` | 401 | 26 | `qa-4c75006f-4771-49d5-bd97-c7cc96aacd24` |
| 10 | `POST /v1/auth/token` | 200 | 18 | `qa-e5233ef6-2a39-4043-820c-f5c8997a8eb6` |
| 11 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-ba26c1fa-9afd-4ba5-b1b9-fcf20d24aa8f` |
| 12 | `POST /v1/auth/token` | 401 | 21 | `qa-b32c141e-ee80-4558-92e0-2d0f5c64725c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-0e09d0f6-a632-466b-88c6-e49f8bc2a6d3` |
| 14 | `POST /v1/auth/token` | 401 | 28 | `qa-e34eebb3-9350-469e-a986-becf43d67e35` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-df13158f-f3fc-4986-8854-5692f266fca8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df13158f-f3fc-4986-8854-5692f266fca8
Content-Type: application/json

--- request body ---
{"handle":"qa-99a1a30e5906","displayName":"QA 99a1a30e5906","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-df13158f-f3fc-4986-8854-5692f266fca8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Location: /v1/accounts/qa-99a1a30e5906
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29bbe396-4560-4609-b106-1be30c1c07fc","handle":"qa-99a1a30e5906","displayName":"QA 99a1a30e5906","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.998725743Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-eb9d5c52-798d-48bc-8470-0ee87947d63a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb9d5c52-798d-48bc-8470-0ee87947d63a
Content-Type: application/json

--- request body ---
{"handle":"qa-f72a68e52584","displayName":"QA f72a68e52584","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb9d5c52-798d-48bc-8470-0ee87947d63a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 10
Location: /v1/accounts/qa-f72a68e52584
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5013dd0a-b8e8-43f1-9029-b3e97d2c770d","handle":"qa-f72a68e52584","displayName":"QA f72a68e52584","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.057781187Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3220f91f-3bcf-4bdb-b839-6e487f973b53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3220f91f-3bcf-4bdb-b839-6e487f973b53
Content-Type: application/json

--- request body ---
{"handle":"qa-ac0bbfb56911","displayName":"QA ac0bbfb56911","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3220f91f-3bcf-4bdb-b839-6e487f973b53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 10
Location: /v1/accounts/qa-ac0bbfb56911
X-Served-Region: eu
Content-Length: 181

{"id":"acc_415bfd3c-16cc-475c-9a06-b7c1c4fe6c7b","handle":"qa-ac0bbfb56911","displayName":"QA ac0bbfb56911","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.107663052Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-03f1439b-e8d3-421a-9c75-fe290ce38417

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03f1439b-e8d3-421a-9c75-fe290ce38417
Content-Type: application/json

--- request body ---
{"handle":"qa-99a1a30e5906","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-03f1439b-e8d3-421a-9c75-fe290ce38417
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29bbe396-4560-4609-b106-1be30c1c07fc"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e0209de5-7370-48e1-802a-c22644249c90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0209de5-7370-48e1-802a-c22644249c90
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f72a68e52584","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0209de5-7370-48e1-802a-c22644249c90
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
Location: /v1/conversations/cnv_bddffedc-3d42-45fb-8c2a-aa882a1c24e5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bddffedc-3d42-45fb-8c2a-aa882a1c24e5","subject":"Error contract","status":"open","region":"eu","participants":["qa-99a1a30e5906","qa-f72a68e52584"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.157274597Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-82d5f8fe-5b8d-4a14-b824-d532b58fd969

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82d5f8fe-5b8d-4a14-b824-d532b58fd969
Content-Type: application/json

--- request body ---
{"handle":"qa-ac0bbfb56911","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-82d5f8fe-5b8d-4a14-b824-d532b58fd969
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_415bfd3c-16cc-475c-9a06-b7c1c4fe6c7b"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_bddffedc-3d42-45fb-8c2a-aa882a1c24e5/messages
correlation: qa-2e63ca34-2d9e-476a-8355-39d47789f1e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e63ca34-2d9e-476a-8355-39d47789f1e2
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e63ca34-2d9e-476a-8355-39d47789f1e2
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_bddffedc-3d42-45fb-8c2a-aa882a1c24e5/messages","correlationId":"qa-2e63ca34-2d9e-476a-8355-39d47789f1e2"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8a1d346d-2400-46fd-b641-a365d4e03974

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a1d346d-2400-46fd-b641-a365d4e03974
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8a1d346d-2400-46fd-b641-a365d4e03974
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-4c75006f-4771-49d5-bd97-c7cc96aacd24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c75006f-4771-49d5-bd97-c7cc96aacd24
Content-Type: application/json

--- request body ---
{"handle":"qa-ac0bbfb56911","password":"****"}

--- response: 401 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c75006f-4771-49d5-bd97-c7cc96aacd24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c75006f-4771-49d5-bd97-c7cc96aacd24"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e5233ef6-2a39-4043-820c-f5c8997a8eb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5233ef6-2a39-4043-820c-f5c8997a8eb6
Content-Type: application/json

--- request body ---
{"handle":"qa-f72a68e52584","password":"****"}

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5233ef6-2a39-4043-820c-f5c8997a8eb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5013dd0a-b8e8-43f1-9029-b3e97d2c770d"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba26c1fa-9afd-4ba5-b1b9-fcf20d24aa8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba26c1fa-9afd-4ba5-b1b9-fcf20d24aa8f
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba26c1fa-9afd-4ba5-b1b9-fcf20d24aa8f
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-b32c141e-ee80-4558-92e0-2d0f5c64725c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b32c141e-ee80-4558-92e0-2d0f5c64725c
Content-Type: application/json

--- request body ---
{"handle":"qa-f72a68e52584","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b32c141e-ee80-4558-92e0-2d0f5c64725c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b32c141e-ee80-4558-92e0-2d0f5c64725c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0e09d0f6-a632-466b-88c6-e49f8bc2a6d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e09d0f6-a632-466b-88c6-e49f8bc2a6d3
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0e09d0f6-a632-466b-88c6-e49f8bc2a6d3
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-e34eebb3-9350-469e-a986-becf43d67e35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e34eebb3-9350-469e-a986-becf43d67e35
Content-Type: application/json

--- request body ---
{"handle":"qa-99a1a30e5906","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e34eebb3-9350-469e-a986-becf43d67e35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e34eebb3-9350-469e-a986-becf43d67e35"}
```
