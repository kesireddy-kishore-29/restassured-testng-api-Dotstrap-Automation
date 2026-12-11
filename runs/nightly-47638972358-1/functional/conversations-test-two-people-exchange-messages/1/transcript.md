# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 275 | `qa-96232fce-f775-4142-9c11-154b14b94d63` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-74a695ab-6594-4e0a-9853-42b232954778` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-540971dd-9f7b-4ff9-a306-a149f0080e0e` |
| 4 | `POST /v1/conversations` | 201 | 67 | `qa-66328bf7-94e6-42f2-8316-ae4af9f00d35` |
| 5 | `POST /v1/auth/token` | 200 | 24 | `qa-92d4bd32-6e63-46e7-83dd-f139f44158ec` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-97835791-ad75-4ec5-a778-4fefed9e99b6` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 26 | `qa-46629a05-f510-4d30-8426-07154854a0ee` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-6160feca-d7f6-4422-a279-569e09274802` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-550bedb3-6602-44c4-bc8f-6f10d5abc0dd` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c4302be2-5594-4521-9f68-a705e27b5507` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-dbc59df3-38a3-4014-8280-057c3d48fa92` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-96232fce-f775-4142-9c11-154b14b94d63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96232fce-f775-4142-9c11-154b14b94d63
Content-Type: application/json

--- request body ---
{"handle":"qa-851d63f69f3e","displayName":"QA 851d63f69f3e","password":"****","region":"eu"}

--- response: 201 in 275 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-96232fce-f775-4142-9c11-154b14b94d63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-851d63f69f3e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b28fa79-9187-491f-a510-ce138627a55f","handle":"qa-851d63f69f3e","displayName":"QA 851d63f69f3e","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.654909085Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-74a695ab-6594-4e0a-9853-42b232954778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74a695ab-6594-4e0a-9853-42b232954778
Content-Type: application/json

--- request body ---
{"handle":"qa-3597c67319ab","displayName":"QA 3597c67319ab","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-74a695ab-6594-4e0a-9853-42b232954778
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-3597c67319ab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c7dd134-943b-459d-989b-acbcff0d53f3","handle":"qa-3597c67319ab","displayName":"QA 3597c67319ab","region":"eu","role":"user","createdAt":"2026-12-06T10:32:57.011039959Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-540971dd-9f7b-4ff9-a306-a149f0080e0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-540971dd-9f7b-4ff9-a306-a149f0080e0e
Content-Type: application/json

--- request body ---
{"handle":"qa-851d63f69f3e","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-540971dd-9f7b-4ff9-a306-a149f0080e0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b28fa79-9187-491f-a510-ce138627a55f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-66328bf7-94e6-42f2-8316-ae4af9f00d35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66328bf7-94e6-42f2-8316-ae4af9f00d35
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3597c67319ab","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 67 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-66328bf7-94e6-42f2-8316-ae4af9f00d35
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
Location: /v1/conversations/cnv_f274ad37-1f8f-4d78-b532-22e38db997e1
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_f274ad37-1f8f-4d78-b532-22e38db997e1","subject":"Lunch?","status":"open","region":"eu","participants":["qa-851d63f69f3e","qa-3597c67319ab"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:57.167152729Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-92d4bd32-6e63-46e7-83dd-f139f44158ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92d4bd32-6e63-46e7-83dd-f139f44158ec
Content-Type: application/json

--- request body ---
{"handle":"qa-3597c67319ab","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-92d4bd32-6e63-46e7-83dd-f139f44158ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c7dd134-943b-459d-989b-acbcff0d53f3"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_f274ad37-1f8f-4d78-b532-22e38db997e1/messages
correlation: qa-97835791-ad75-4ec5-a778-4fefed9e99b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97835791-ad75-4ec5-a778-4fefed9e99b6
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-97835791-ad75-4ec5-a778-4fefed9e99b6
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
Content-Length: 203

{"id":"msg_40a6f283-bee6-48b7-bb2e-3af0b614b4b8","conversationId":"cnv_f274ad37-1f8f-4d78-b532-22e38db997e1","sender":"qa-3597c67319ab","body":"Friday works","createdAt":"2026-12-06T10:32:57.284861810Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_f274ad37-1f8f-4d78-b532-22e38db997e1/messages
correlation: qa-46629a05-f510-4d30-8426-07154854a0ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46629a05-f510-4d30-8426-07154854a0ee
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-46629a05-f510-4d30-8426-07154854a0ee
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
Content-Length: 432

{"items":[{"id":"msg_e53d7244-0628-429c-bb19-126496cf4ef9","conversationId":"cnv_f274ad37-1f8f-4d78-b532-22e38db997e1","sender":"qa-851d63f69f3e","body":"Free on Friday?","createdAt":"2026-12-06T10:32:57.167319742Z"},{"id":"msg_40a6f283-bee6-48b7-bb2e-3af0b614b4b8","conversationId":"cnv_f274ad37-1f8f-4d78-b532-22e38db997e1","sender":"qa-3597c67319ab","body":"Friday works","createdAt":"2026-12-06T10:32:57.284861810Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6160feca-d7f6-4422-a279-569e09274802

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6160feca-d7f6-4422-a279-569e09274802
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6160feca-d7f6-4422-a279-569e09274802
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
correlation: qa-550bedb3-6602-44c4-bc8f-6f10d5abc0dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-550bedb3-6602-44c4-bc8f-6f10d5abc0dd
Content-Type: application/json

--- request body ---
{"handle":"qa-3597c67319ab","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-550bedb3-6602-44c4-bc8f-6f10d5abc0dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-550bedb3-6602-44c4-bc8f-6f10d5abc0dd"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c4302be2-5594-4521-9f68-a705e27b5507

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4302be2-5594-4521-9f68-a705e27b5507
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c4302be2-5594-4521-9f68-a705e27b5507
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-dbc59df3-38a3-4014-8280-057c3d48fa92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbc59df3-38a3-4014-8280-057c3d48fa92
Content-Type: application/json

--- request body ---
{"handle":"qa-851d63f69f3e","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbc59df3-38a3-4014-8280-057c3d48fa92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dbc59df3-38a3-4014-8280-057c3d48fa92"}
```
