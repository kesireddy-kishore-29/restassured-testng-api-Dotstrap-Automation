# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-a89983fb-fd7c-49e2-99e9-480173ca947d` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-5a372f6d-4db4-4911-a484-a866182d27f2` |
| 3 | `POST /v1/accounts` | 201 | 9 | `qa-7339e6a6-7c19-4756-a3ad-229891722285` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-f85dfed6-db16-44d8-b526-a9722234be28` |
| 5 | `POST /v1/conversations` | 201 | 11 | `qa-d2a01b13-e859-429c-8e33-5eb8e233e999` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-c99a6578-c208-4120-b1a7-e9bc41e5d0bf` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 29 | `qa-58f709c6-1bc0-457c-8528-d846ba56bfc4` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-83eb4b82-8eec-44ae-99ac-0c5ab7893cc0` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-c08e6726-805a-4e67-aa2f-3a79f7cddf0c` |
| 10 | `POST /v1/auth/token` | 200 | 28 | `qa-add892b0-4db8-4428-8a96-1e31069eeedf` |
| 11 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-26423a9a-aa2f-43b8-8434-cb50a505799d` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-06fdad4a-25ab-41de-a6e8-1cdde03c32bf` |
| 13 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-1a5a02b7-f4f6-4824-b401-2a149667e39c` |
| 14 | `POST /v1/auth/token` | 401 | 14 | `qa-7801c478-6c5a-4fe4-8637-a1836690a6de` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a89983fb-fd7c-49e2-99e9-480173ca947d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a89983fb-fd7c-49e2-99e9-480173ca947d
Content-Type: application/json

--- request body ---
{"handle":"qa-a16574480d93","displayName":"QA a16574480d93","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a89983fb-fd7c-49e2-99e9-480173ca947d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-a16574480d93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e808578e-fce0-445d-a29c-ea89a8013d50","handle":"qa-a16574480d93","displayName":"QA a16574480d93","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.347104679Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5a372f6d-4db4-4911-a484-a866182d27f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a372f6d-4db4-4911-a484-a866182d27f2
Content-Type: application/json

--- request body ---
{"handle":"qa-aa6df4b12a75","displayName":"QA aa6df4b12a75","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a372f6d-4db4-4911-a484-a866182d27f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Location: /v1/accounts/qa-aa6df4b12a75
X-Served-Region: eu
Content-Length: 181

{"id":"acc_088619a4-2ef8-45bd-a569-f11a51e9f4e4","handle":"qa-aa6df4b12a75","displayName":"QA aa6df4b12a75","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.395360731Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-7339e6a6-7c19-4756-a3ad-229891722285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7339e6a6-7c19-4756-a3ad-229891722285
Content-Type: application/json

--- request body ---
{"handle":"qa-d2d62783e47c","displayName":"QA d2d62783e47c","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-7339e6a6-7c19-4756-a3ad-229891722285
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Location: /v1/accounts/qa-d2d62783e47c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b5a4de91-91ce-4faa-bc41-66e0b0dd7c57","handle":"qa-d2d62783e47c","displayName":"QA d2d62783e47c","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.415351635Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f85dfed6-db16-44d8-b526-a9722234be28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f85dfed6-db16-44d8-b526-a9722234be28
Content-Type: application/json

--- request body ---
{"handle":"qa-a16574480d93","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-f85dfed6-db16-44d8-b526-a9722234be28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e808578e-fce0-445d-a29c-ea89a8013d50"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d2a01b13-e859-429c-8e33-5eb8e233e999

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2a01b13-e859-429c-8e33-5eb8e233e999
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-aa6df4b12a75","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2a01b13-e859-429c-8e33-5eb8e233e999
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
Location: /v1/conversations/cnv_0ef4c4a1-8799-4cc3-9710-822485d44eb9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0ef4c4a1-8799-4cc3-9710-822485d44eb9","subject":"Error contract","status":"open","region":"eu","participants":["qa-a16574480d93","qa-aa6df4b12a75"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.463914850Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c99a6578-c208-4120-b1a7-e9bc41e5d0bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c99a6578-c208-4120-b1a7-e9bc41e5d0bf
Content-Type: application/json

--- request body ---
{"handle":"qa-d2d62783e47c","password":"****"}

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-c99a6578-c208-4120-b1a7-e9bc41e5d0bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b5a4de91-91ce-4faa-bc41-66e0b0dd7c57"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_0ef4c4a1-8799-4cc3-9710-822485d44eb9/close
correlation: qa-58f709c6-1bc0-457c-8528-d846ba56bfc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58f709c6-1bc0-457c-8528-d846ba56bfc4
Content-Type: application/json

--- response: 403 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58f709c6-1bc0-457c-8528-d846ba56bfc4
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_0ef4c4a1-8799-4cc3-9710-822485d44eb9/close","correlationId":"qa-58f709c6-1bc0-457c-8528-d846ba56bfc4"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83eb4b82-8eec-44ae-99ac-0c5ab7893cc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83eb4b82-8eec-44ae-99ac-0c5ab7893cc0
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83eb4b82-8eec-44ae-99ac-0c5ab7893cc0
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
correlation: qa-c08e6726-805a-4e67-aa2f-3a79f7cddf0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c08e6726-805a-4e67-aa2f-3a79f7cddf0c
Content-Type: application/json

--- request body ---
{"handle":"qa-d2d62783e47c","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c08e6726-805a-4e67-aa2f-3a79f7cddf0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c08e6726-805a-4e67-aa2f-3a79f7cddf0c"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-add892b0-4db8-4428-8a96-1e31069eeedf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-add892b0-4db8-4428-8a96-1e31069eeedf
Content-Type: application/json

--- request body ---
{"handle":"qa-aa6df4b12a75","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-add892b0-4db8-4428-8a96-1e31069eeedf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_088619a4-2ef8-45bd-a569-f11a51e9f4e4"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26423a9a-aa2f-43b8-8434-cb50a505799d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26423a9a-aa2f-43b8-8434-cb50a505799d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26423a9a-aa2f-43b8-8434-cb50a505799d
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
correlation: qa-06fdad4a-25ab-41de-a6e8-1cdde03c32bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06fdad4a-25ab-41de-a6e8-1cdde03c32bf
Content-Type: application/json

--- request body ---
{"handle":"qa-aa6df4b12a75","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06fdad4a-25ab-41de-a6e8-1cdde03c32bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06fdad4a-25ab-41de-a6e8-1cdde03c32bf"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a5a02b7-f4f6-4824-b401-2a149667e39c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a5a02b7-f4f6-4824-b401-2a149667e39c
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a5a02b7-f4f6-4824-b401-2a149667e39c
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
correlation: qa-7801c478-6c5a-4fe4-8637-a1836690a6de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7801c478-6c5a-4fe4-8637-a1836690a6de
Content-Type: application/json

--- request body ---
{"handle":"qa-a16574480d93","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7801c478-6c5a-4fe4-8637-a1836690a6de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7801c478-6c5a-4fe4-8637-a1836690a6de"}
```
