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
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-6a5d19ac-3224-4c2e-8e2a-f92a760ed2ed` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-9aa7cbbb-3542-4ebe-90bb-74cc62108780` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-ea7f0c60-680b-4f33-b4a4-4c0f1bf18dc3` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-b28c4346-df4a-46f7-b9be-726741b59f12` |
| 5 | `POST /v1/conversations` | 201 | 17 | `qa-1c4e0f9f-f174-4295-ba53-5fb9908c4997` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-8a674452-d6b2-41d2-928a-cd359a1576f7` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 18 | `qa-71817927-3513-454b-bae8-823faa78eab7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-ec2a64d4-0920-4d6c-a7fc-cff469be2f9f` |
| 9 | `POST /v1/auth/token` | 401 | 20 | `qa-a72340af-fdad-4328-9989-4b1235344738` |
| 10 | `POST /v1/auth/token` | 200 | 34 | `qa-b5e538f0-7285-4c8f-9f7e-c9426da49727` |
| 11 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-6d423cc8-3ccb-4ff4-a464-b7bf7a79ecfe` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-37146329-a04d-4632-942b-1a9eb27e9b64` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-731ac9d5-a33c-478b-ba57-648db6a66d7b` |
| 14 | `POST /v1/auth/token` | 401 | 39 | `qa-92e0aad0-e828-42c6-9efc-3ef8b5c556ea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6a5d19ac-3224-4c2e-8e2a-f92a760ed2ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a5d19ac-3224-4c2e-8e2a-f92a760ed2ed
Content-Type: application/json

--- request body ---
{"handle":"qa-1d25d859b6aa","displayName":"QA 1d25d859b6aa","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a5d19ac-3224-4c2e-8e2a-f92a760ed2ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Location: /v1/accounts/qa-1d25d859b6aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c140048a-2a02-4d59-ab80-d094d07bf9f3","handle":"qa-1d25d859b6aa","displayName":"QA 1d25d859b6aa","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.040605597Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9aa7cbbb-3542-4ebe-90bb-74cc62108780

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aa7cbbb-3542-4ebe-90bb-74cc62108780
Content-Type: application/json

--- request body ---
{"handle":"qa-2be4f36e2992","displayName":"QA 2be4f36e2992","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9aa7cbbb-3542-4ebe-90bb-74cc62108780
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Location: /v1/accounts/qa-2be4f36e2992
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48fdf521-08e3-45c4-838a-40199dc24c52","handle":"qa-2be4f36e2992","displayName":"QA 2be4f36e2992","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.096416940Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-ea7f0c60-680b-4f33-b4a4-4c0f1bf18dc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea7f0c60-680b-4f33-b4a4-4c0f1bf18dc3
Content-Type: application/json

--- request body ---
{"handle":"qa-fc230dc242ee","displayName":"QA fc230dc242ee","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea7f0c60-680b-4f33-b4a4-4c0f1bf18dc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Location: /v1/accounts/qa-fc230dc242ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cb011233-9651-445d-802d-0eb69f83a3a3","handle":"qa-fc230dc242ee","displayName":"QA fc230dc242ee","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.136555142Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b28c4346-df4a-46f7-b9be-726741b59f12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b28c4346-df4a-46f7-b9be-726741b59f12
Content-Type: application/json

--- request body ---
{"handle":"qa-1d25d859b6aa","password":"****"}

--- response: 200 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b28c4346-df4a-46f7-b9be-726741b59f12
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c140048a-2a02-4d59-ab80-d094d07bf9f3"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1c4e0f9f-f174-4295-ba53-5fb9908c4997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c4e0f9f-f174-4295-ba53-5fb9908c4997
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2be4f36e2992","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c4e0f9f-f174-4295-ba53-5fb9908c4997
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
Location: /v1/conversations/cnv_95f9ba12-016b-4c6d-a59d-8f43bf0b6250
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_95f9ba12-016b-4c6d-a59d-8f43bf0b6250","subject":"Error contract","status":"open","region":"eu","participants":["qa-1d25d859b6aa","qa-2be4f36e2992"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.183538286Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8a674452-d6b2-41d2-928a-cd359a1576f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a674452-d6b2-41d2-928a-cd359a1576f7
Content-Type: application/json

--- request body ---
{"handle":"qa-fc230dc242ee","password":"****"}

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a674452-d6b2-41d2-928a-cd359a1576f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb011233-9651-445d-802d-0eb69f83a3a3"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_95f9ba12-016b-4c6d-a59d-8f43bf0b6250/messages
correlation: qa-71817927-3513-454b-bae8-823faa78eab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71817927-3513-454b-bae8-823faa78eab7
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71817927-3513-454b-bae8-823faa78eab7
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_95f9ba12-016b-4c6d-a59d-8f43bf0b6250/messages","correlationId":"qa-71817927-3513-454b-bae8-823faa78eab7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec2a64d4-0920-4d6c-a7fc-cff469be2f9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec2a64d4-0920-4d6c-a7fc-cff469be2f9f
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec2a64d4-0920-4d6c-a7fc-cff469be2f9f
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
correlation: qa-a72340af-fdad-4328-9989-4b1235344738

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a72340af-fdad-4328-9989-4b1235344738
Content-Type: application/json

--- request body ---
{"handle":"qa-fc230dc242ee","password":"****"}

--- response: 401 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a72340af-fdad-4328-9989-4b1235344738
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a72340af-fdad-4328-9989-4b1235344738"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b5e538f0-7285-4c8f-9f7e-c9426da49727

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5e538f0-7285-4c8f-9f7e-c9426da49727
Content-Type: application/json

--- request body ---
{"handle":"qa-2be4f36e2992","password":"****"}

--- response: 200 in 34 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5e538f0-7285-4c8f-9f7e-c9426da49727
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48fdf521-08e3-45c4-838a-40199dc24c52"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d423cc8-3ccb-4ff4-a464-b7bf7a79ecfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d423cc8-3ccb-4ff4-a464-b7bf7a79ecfe
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6d423cc8-3ccb-4ff4-a464-b7bf7a79ecfe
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
correlation: qa-37146329-a04d-4632-942b-1a9eb27e9b64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37146329-a04d-4632-942b-1a9eb27e9b64
Content-Type: application/json

--- request body ---
{"handle":"qa-2be4f36e2992","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37146329-a04d-4632-942b-1a9eb27e9b64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37146329-a04d-4632-942b-1a9eb27e9b64"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-731ac9d5-a33c-478b-ba57-648db6a66d7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-731ac9d5-a33c-478b-ba57-648db6a66d7b
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-731ac9d5-a33c-478b-ba57-648db6a66d7b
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
correlation: qa-92e0aad0-e828-42c6-9efc-3ef8b5c556ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92e0aad0-e828-42c6-9efc-3ef8b5c556ea
Content-Type: application/json

--- request body ---
{"handle":"qa-1d25d859b6aa","password":"****"}

--- response: 401 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92e0aad0-e828-42c6-9efc-3ef8b5c556ea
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-92e0aad0-e828-42c6-9efc-3ef8b5c556ea"}
```
