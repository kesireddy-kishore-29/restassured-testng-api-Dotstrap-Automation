# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-5bc85814-b192-4bbe-bfe1-d79b6ad9a6bc` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-74650147-f5a4-4205-ba59-5cbc6fc49ecc` |
| 3 | `POST /v1/accounts` | 201 | 25 | `qa-11a0b44c-12f4-404e-9519-921df65288ef` |
| 4 | `POST /v1/auth/token` | 200 | 53 | `qa-8786e9ac-d535-4d75-a264-c761db23a775` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-1684de6d-e789-4cea-bf35-6d8c595fa6ac` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-c375682f-7e59-4662-8fa9-63856cb259ef` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 11 | `qa-b22cb92a-2802-4f93-aa9d-5600a786a160` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-fa66c672-4a80-4f72-8d62-8051738a4338` |
| 9 | `POST /v1/auth/token` | 401 | 24 | `qa-07f23ec7-2b35-4747-b238-05c70a051cbe` |
| 10 | `POST /v1/auth/token` | 200 | 29 | `qa-78404826-b6eb-4822-9c6d-ed7ef867f91d` |
| 11 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-1afc5cab-6793-48d0-bec6-27b6e5e60aaa` |
| 12 | `POST /v1/auth/token` | 401 | 6 | `qa-aaaf3b8f-097f-422f-b701-dd66295b9789` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-a37a8c44-06e7-46b0-9ab9-8d1a994e7838` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-2940a156-14d4-4bad-924c-8cddf2937883` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bc85814-b192-4bbe-bfe1-d79b6ad9a6bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bc85814-b192-4bbe-bfe1-d79b6ad9a6bc
Content-Type: application/json

--- request body ---
{"handle":"qa-3c09159f4525","displayName":"QA 3c09159f4525","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bc85814-b192-4bbe-bfe1-d79b6ad9a6bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Location: /v1/accounts/qa-3c09159f4525
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2478e0b1-0826-4db3-b297-eca4845b5f2f","handle":"qa-3c09159f4525","displayName":"QA 3c09159f4525","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.994964453Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-74650147-f5a4-4205-ba59-5cbc6fc49ecc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74650147-f5a4-4205-ba59-5cbc6fc49ecc
Content-Type: application/json

--- request body ---
{"handle":"qa-2a6e0a909810","displayName":"QA 2a6e0a909810","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-74650147-f5a4-4205-ba59-5cbc6fc49ecc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 10
Location: /v1/accounts/qa-2a6e0a909810
X-Served-Region: eu
Content-Length: 181

{"id":"acc_efca93d6-7f18-4839-85b2-00673c4a0c21","handle":"qa-2a6e0a909810","displayName":"QA 2a6e0a909810","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.060087354Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-11a0b44c-12f4-404e-9519-921df65288ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11a0b44c-12f4-404e-9519-921df65288ef
Content-Type: application/json

--- request body ---
{"handle":"qa-1b17497932bc","displayName":"QA 1b17497932bc","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-11a0b44c-12f4-404e-9519-921df65288ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 10
Location: /v1/accounts/qa-1b17497932bc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a1d2635-4ed6-4c8b-ab59-f2e81488339b","handle":"qa-1b17497932bc","displayName":"QA 1b17497932bc","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.093162278Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-8786e9ac-d535-4d75-a264-c761db23a775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8786e9ac-d535-4d75-a264-c761db23a775
Content-Type: application/json

--- request body ---
{"handle":"qa-3c09159f4525","password":"****"}

--- response: 200 in 53 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8786e9ac-d535-4d75-a264-c761db23a775
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2478e0b1-0826-4db3-b297-eca4845b5f2f"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1684de6d-e789-4cea-bf35-6d8c595fa6ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1684de6d-e789-4cea-bf35-6d8c595fa6ac
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a6e0a909810","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-1684de6d-e789-4cea-bf35-6d8c595fa6ac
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
Location: /v1/conversations/cnv_86159b72-329f-4be9-9d45-a47c25dac83c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_86159b72-329f-4be9-9d45-a47c25dac83c","subject":"Error contract","status":"open","region":"eu","participants":["qa-3c09159f4525","qa-2a6e0a909810"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.172868681Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c375682f-7e59-4662-8fa9-63856cb259ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c375682f-7e59-4662-8fa9-63856cb259ef
Content-Type: application/json

--- request body ---
{"handle":"qa-1b17497932bc","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c375682f-7e59-4662-8fa9-63856cb259ef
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a1d2635-4ed6-4c8b-ab59-f2e81488339b"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_86159b72-329f-4be9-9d45-a47c25dac83c/read
correlation: qa-b22cb92a-2802-4f93-aa9d-5600a786a160

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b22cb92a-2802-4f93-aa9d-5600a786a160
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b22cb92a-2802-4f93-aa9d-5600a786a160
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_86159b72-329f-4be9-9d45-a47c25dac83c/read","correlationId":"qa-b22cb92a-2802-4f93-aa9d-5600a786a160"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa66c672-4a80-4f72-8d62-8051738a4338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa66c672-4a80-4f72-8d62-8051738a4338
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa66c672-4a80-4f72-8d62-8051738a4338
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
correlation: qa-07f23ec7-2b35-4747-b238-05c70a051cbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07f23ec7-2b35-4747-b238-05c70a051cbe
Content-Type: application/json

--- request body ---
{"handle":"qa-1b17497932bc","password":"****"}

--- response: 401 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07f23ec7-2b35-4747-b238-05c70a051cbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-07f23ec7-2b35-4747-b238-05c70a051cbe"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-78404826-b6eb-4822-9c6d-ed7ef867f91d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78404826-b6eb-4822-9c6d-ed7ef867f91d
Content-Type: application/json

--- request body ---
{"handle":"qa-2a6e0a909810","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-78404826-b6eb-4822-9c6d-ed7ef867f91d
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_efca93d6-7f18-4839-85b2-00673c4a0c21"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1afc5cab-6793-48d0-bec6-27b6e5e60aaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1afc5cab-6793-48d0-bec6-27b6e5e60aaa
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1afc5cab-6793-48d0-bec6-27b6e5e60aaa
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
correlation: qa-aaaf3b8f-097f-422f-b701-dd66295b9789

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaaf3b8f-097f-422f-b701-dd66295b9789
Content-Type: application/json

--- request body ---
{"handle":"qa-2a6e0a909810","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aaaf3b8f-097f-422f-b701-dd66295b9789
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aaaf3b8f-097f-422f-b701-dd66295b9789"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a37a8c44-06e7-46b0-9ab9-8d1a994e7838

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a37a8c44-06e7-46b0-9ab9-8d1a994e7838
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a37a8c44-06e7-46b0-9ab9-8d1a994e7838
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
correlation: qa-2940a156-14d4-4bad-924c-8cddf2937883

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2940a156-14d4-4bad-924c-8cddf2937883
Content-Type: application/json

--- request body ---
{"handle":"qa-3c09159f4525","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2940a156-14d4-4bad-924c-8cddf2937883
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2940a156-14d4-4bad-924c-8cddf2937883"}
```
