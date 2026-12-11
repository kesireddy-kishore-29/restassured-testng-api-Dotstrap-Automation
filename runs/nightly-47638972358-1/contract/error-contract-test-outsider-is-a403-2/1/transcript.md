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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-943c7317-abed-4872-a149-4a2306001614` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-4f77ec99-cb64-4791-92c7-c1ea307b56ab` |
| 3 | `POST /v1/accounts` | 201 | 32 | `qa-46305f67-058b-4bc9-96ef-040f36ca9f59` |
| 4 | `POST /v1/auth/token` | 200 | 22 | `qa-c78d5eb3-64e7-4ff7-a4e6-f3693f27117f` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-892ec518-98d6-45d3-ac9b-4942f976999d` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-f471ebaa-db15-46af-a8ec-9e363fbc8c08` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 10 | `qa-feddbd8e-f151-4262-8ba4-a95ff78b6118` |
| 8 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-305028c5-9884-4ff5-8a21-d465184b5aa6` |
| 9 | `POST /v1/auth/token` | 401 | 25 | `qa-92ee6058-53c9-4d12-83bf-105d6032dd98` |
| 10 | `POST /v1/auth/token` | 200 | 29 | `qa-bef1f107-3852-4413-b659-e185377d6ffd` |
| 11 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-6dfa3610-b536-4bfe-a811-8eec6ce05c59` |
| 12 | `POST /v1/auth/token` | 401 | 13 | `qa-d5b35fc9-6c3e-420c-b875-bcc14acd7aa5` |
| 13 | `DELETE /v1/accounts/me` | 204 | 50 | `qa-2504b923-325b-47b7-bb86-46de434106aa` |
| 14 | `POST /v1/auth/token` | 401 | 18 | `qa-73a26127-9166-4db0-8aa1-9bdc1d528666` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-943c7317-abed-4872-a149-4a2306001614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-943c7317-abed-4872-a149-4a2306001614
Content-Type: application/json

--- request body ---
{"handle":"qa-939e676155e2","displayName":"QA 939e676155e2","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-943c7317-abed-4872-a149-4a2306001614
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-939e676155e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_11d9aa40-b4fd-4198-9542-3c0a164e0326","handle":"qa-939e676155e2","displayName":"QA 939e676155e2","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.168035091Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4f77ec99-cb64-4791-92c7-c1ea307b56ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f77ec99-cb64-4791-92c7-c1ea307b56ab
Content-Type: application/json

--- request body ---
{"handle":"qa-1c1f69af9d0d","displayName":"QA 1c1f69af9d0d","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f77ec99-cb64-4791-92c7-c1ea307b56ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Location: /v1/accounts/qa-1c1f69af9d0d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d547dfe4-ddda-487b-9dac-d03620d30565","handle":"qa-1c1f69af9d0d","displayName":"QA 1c1f69af9d0d","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.229480124Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-46305f67-058b-4bc9-96ef-040f36ca9f59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46305f67-058b-4bc9-96ef-040f36ca9f59
Content-Type: application/json

--- request body ---
{"handle":"qa-4abbcb9966c7","displayName":"QA 4abbcb9966c7","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-46305f67-058b-4bc9-96ef-040f36ca9f59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Location: /v1/accounts/qa-4abbcb9966c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2d2adc38-09ab-4bad-b189-7d69bd070122","handle":"qa-4abbcb9966c7","displayName":"QA 4abbcb9966c7","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.276676143Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-c78d5eb3-64e7-4ff7-a4e6-f3693f27117f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c78d5eb3-64e7-4ff7-a4e6-f3693f27117f
Content-Type: application/json

--- request body ---
{"handle":"qa-939e676155e2","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c78d5eb3-64e7-4ff7-a4e6-f3693f27117f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11d9aa40-b4fd-4198-9542-3c0a164e0326"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-892ec518-98d6-45d3-ac9b-4942f976999d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-892ec518-98d6-45d3-ac9b-4942f976999d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1c1f69af9d0d","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-892ec518-98d6-45d3-ac9b-4942f976999d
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
Location: /v1/conversations/cnv_678f82e9-4433-4946-80ba-701bf350536f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_678f82e9-4433-4946-80ba-701bf350536f","subject":"Error contract","status":"open","region":"eu","participants":["qa-939e676155e2","qa-1c1f69af9d0d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.328268770Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f471ebaa-db15-46af-a8ec-9e363fbc8c08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f471ebaa-db15-46af-a8ec-9e363fbc8c08
Content-Type: application/json

--- request body ---
{"handle":"qa-4abbcb9966c7","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f471ebaa-db15-46af-a8ec-9e363fbc8c08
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2d2adc38-09ab-4bad-b189-7d69bd070122"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_678f82e9-4433-4946-80ba-701bf350536f/messages
correlation: qa-feddbd8e-f151-4262-8ba4-a95ff78b6118

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-feddbd8e-f151-4262-8ba4-a95ff78b6118
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-feddbd8e-f151-4262-8ba4-a95ff78b6118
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_678f82e9-4433-4946-80ba-701bf350536f/messages","correlationId":"qa-feddbd8e-f151-4262-8ba4-a95ff78b6118"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-305028c5-9884-4ff5-8a21-d465184b5aa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-305028c5-9884-4ff5-8a21-d465184b5aa6
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-305028c5-9884-4ff5-8a21-d465184b5aa6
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
correlation: qa-92ee6058-53c9-4d12-83bf-105d6032dd98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92ee6058-53c9-4d12-83bf-105d6032dd98
Content-Type: application/json

--- request body ---
{"handle":"qa-4abbcb9966c7","password":"****"}

--- response: 401 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92ee6058-53c9-4d12-83bf-105d6032dd98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-92ee6058-53c9-4d12-83bf-105d6032dd98"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-bef1f107-3852-4413-b659-e185377d6ffd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bef1f107-3852-4413-b659-e185377d6ffd
Content-Type: application/json

--- request body ---
{"handle":"qa-1c1f69af9d0d","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-bef1f107-3852-4413-b659-e185377d6ffd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d547dfe4-ddda-487b-9dac-d03620d30565"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6dfa3610-b536-4bfe-a811-8eec6ce05c59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dfa3610-b536-4bfe-a811-8eec6ce05c59
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6dfa3610-b536-4bfe-a811-8eec6ce05c59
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
correlation: qa-d5b35fc9-6c3e-420c-b875-bcc14acd7aa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5b35fc9-6c3e-420c-b875-bcc14acd7aa5
Content-Type: application/json

--- request body ---
{"handle":"qa-1c1f69af9d0d","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5b35fc9-6c3e-420c-b875-bcc14acd7aa5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d5b35fc9-6c3e-420c-b875-bcc14acd7aa5"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2504b923-325b-47b7-bb86-46de434106aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2504b923-325b-47b7-bb86-46de434106aa
Content-Type: application/json

--- response: 204 in 50 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2504b923-325b-47b7-bb86-46de434106aa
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
correlation: qa-73a26127-9166-4db0-8aa1-9bdc1d528666

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73a26127-9166-4db0-8aa1-9bdc1d528666
Content-Type: application/json

--- request body ---
{"handle":"qa-939e676155e2","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73a26127-9166-4db0-8aa1-9bdc1d528666
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-73a26127-9166-4db0-8aa1-9bdc1d528666"}
```
