# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 466 | `qa-b31ceaa7-e4bf-4994-8dbe-bf43ae69691e` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-3608a36d-ab91-48c9-aafd-cdbf067c5569` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-ee1cba91-0fac-426b-b740-68644d4ba2e6` |
| 4 | `POST /v1/conversations` | 201 | 63 | `qa-8c540172-de7e-4647-b858-ae192b1798b4` |
| 5 | `GET /v1/conversations` | 200 | 33 | `qa-3d9d62bc-c82b-4a23-a450-dc38e7293900` |
| 6 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-c2c49765-56d8-4f16-ab65-f75c8dbb05c2` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-9fc8eb94-43dc-4140-9a56-490796238a23` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 14 | `qa-02870fad-3e33-489a-a0ba-6eeef54bb44d` |
| 9 | `POST /v1/auth/token` | 200 | 19 | `qa-75dd7530-37cf-49c7-9865-00408bbdbed7` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 9 | `qa-e8e13cc7-16a4-4d71-a579-3963c23eaa7f` |
| 11 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-5a21f68a-f770-41a4-956d-e0f724f70a9c` |
| 12 | `POST /v1/auth/token` | 401 | 13 | `qa-26a264bb-bf96-41bf-b3a9-4c20141494f5` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-d781c4f6-526f-4fef-85d6-c0bfd8c0b775` |
| 14 | `POST /v1/auth/token` | 401 | 11 | `qa-e561cc77-884a-44e9-af98-6e84d5b1a600` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b31ceaa7-e4bf-4994-8dbe-bf43ae69691e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b31ceaa7-e4bf-4994-8dbe-bf43ae69691e
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2dab6a25a7","displayName":"QA 8b2dab6a25a7","password":"****","region":"eu"}

--- response: 201 in 466 ms ---
Date: Tue, 15 Dec 2026 21:50:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-b31ceaa7-e4bf-4994-8dbe-bf43ae69691e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-8b2dab6a25a7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1646ddb2-0df4-47cd-99f3-4df78528a575","handle":"qa-8b2dab6a25a7","displayName":"QA 8b2dab6a25a7","region":"eu","role":"user","createdAt":"2026-12-15T21:50:28.689369328Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3608a36d-ab91-48c9-aafd-cdbf067c5569

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3608a36d-ab91-48c9-aafd-cdbf067c5569
Content-Type: application/json

--- request body ---
{"handle":"qa-7187d56ed2f9","displayName":"QA 7187d56ed2f9","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-3608a36d-ab91-48c9-aafd-cdbf067c5569
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-7187d56ed2f9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd605607-d9ea-4ea3-90ff-a53a09522e49","handle":"qa-7187d56ed2f9","displayName":"QA 7187d56ed2f9","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.098713315Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ee1cba91-0fac-426b-b740-68644d4ba2e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee1cba91-0fac-426b-b740-68644d4ba2e6
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2dab6a25a7","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee1cba91-0fac-426b-b740-68644d4ba2e6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1646ddb2-0df4-47cd-99f3-4df78528a575"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8c540172-de7e-4647-b858-ae192b1798b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c540172-de7e-4647-b858-ae192b1798b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7187d56ed2f9","subject":"Contract check","message":"Hello"}

--- response: 201 in 63 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c540172-de7e-4647-b858-ae192b1798b4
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
Location: /v1/conversations/cnv_d1008924-2ea5-444a-b031-acf12dd068ee
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d1008924-2ea5-444a-b031-acf12dd068ee","subject":"Contract check","status":"open","region":"eu","participants":["qa-8b2dab6a25a7","qa-7187d56ed2f9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:29.275151913Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-3d9d62bc-c82b-4a23-a450-dc38e7293900

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9d62bc-c82b-4a23-a450-dc38e7293900
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d9d62bc-c82b-4a23-a450-dc38e7293900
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
Content-Length: 259

{"items":[{"id":"cnv_d1008924-2ea5-444a-b031-acf12dd068ee","subject":"Contract check","status":"open","region":"eu","participants":["qa-8b2dab6a25a7","qa-7187d56ed2f9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:29.275151913Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_d1008924-2ea5-444a-b031-acf12dd068ee
correlation: qa-c2c49765-56d8-4f16-ab65-f75c8dbb05c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2c49765-56d8-4f16-ab65-f75c8dbb05c2
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2c49765-56d8-4f16-ab65-f75c8dbb05c2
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d1008924-2ea5-444a-b031-acf12dd068ee","subject":"Contract check","status":"open","region":"eu","participants":["qa-8b2dab6a25a7","qa-7187d56ed2f9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:29.275151913Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d1008924-2ea5-444a-b031-acf12dd068ee/messages
correlation: qa-9fc8eb94-43dc-4140-9a56-490796238a23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fc8eb94-43dc-4140-9a56-490796238a23
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fc8eb94-43dc-4140-9a56-490796238a23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 197

{"id":"msg_8b20e4fb-c6b7-457e-8dcd-64436abc74a3","conversationId":"cnv_d1008924-2ea5-444a-b031-acf12dd068ee","sender":"qa-8b2dab6a25a7","body":"Second","createdAt":"2026-12-15T21:50:29.473389653Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_d1008924-2ea5-444a-b031-acf12dd068ee/messages
correlation: qa-02870fad-3e33-489a-a0ba-6eeef54bb44d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02870fad-3e33-489a-a0ba-6eeef54bb44d
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-02870fad-3e33-489a-a0ba-6eeef54bb44d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_4dc584cd-7179-4742-a9d6-570cae14e2ab","conversationId":"cnv_d1008924-2ea5-444a-b031-acf12dd068ee","sender":"qa-8b2dab6a25a7","body":"Hello","createdAt":"2026-12-15T21:50:29.275452163Z"},{"id":"msg_8b20e4fb-c6b7-457e-8dcd-64436abc74a3","conversationId":"cnv_d1008924-2ea5-444a-b031-acf12dd068ee","sender":"qa-8b2dab6a25a7","body":"Second","createdAt":"2026-12-15T21:50:29.473389653Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-75dd7530-37cf-49c7-9865-00408bbdbed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75dd7530-37cf-49c7-9865-00408bbdbed7
Content-Type: application/json

--- request body ---
{"handle":"qa-7187d56ed2f9","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-75dd7530-37cf-49c7-9865-00408bbdbed7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd605607-d9ea-4ea3-90ff-a53a09522e49"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_d1008924-2ea5-444a-b031-acf12dd068ee/read
correlation: qa-e8e13cc7-16a4-4d71-a579-3963c23eaa7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8e13cc7-16a4-4d71-a579-3963c23eaa7f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8e13cc7-16a4-4d71-a579-3963c23eaa7f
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
Content-Length: 77

{"conversationId":"cnv_d1008924-2ea5-444a-b031-acf12dd068ee","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a21f68a-f770-41a4-956d-e0f724f70a9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a21f68a-f770-41a4-956d-e0f724f70a9c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a21f68a-f770-41a4-956d-e0f724f70a9c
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-26a264bb-bf96-41bf-b3a9-4c20141494f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26a264bb-bf96-41bf-b3a9-4c20141494f5
Content-Type: application/json

--- request body ---
{"handle":"qa-7187d56ed2f9","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26a264bb-bf96-41bf-b3a9-4c20141494f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-26a264bb-bf96-41bf-b3a9-4c20141494f5"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d781c4f6-526f-4fef-85d6-c0bfd8c0b775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d781c4f6-526f-4fef-85d6-c0bfd8c0b775
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d781c4f6-526f-4fef-85d6-c0bfd8c0b775
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-e561cc77-884a-44e9-af98-6e84d5b1a600

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e561cc77-884a-44e9-af98-6e84d5b1a600
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2dab6a25a7","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e561cc77-884a-44e9-af98-6e84d5b1a600
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e561cc77-884a-44e9-af98-6e84d5b1a600"}
```
