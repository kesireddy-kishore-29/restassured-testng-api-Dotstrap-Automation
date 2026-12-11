# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-a33b7a37-49a2-4dd9-b80d-7e69f3675285` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-08545b0d-b08c-40cb-aa2e-8814a41972e4` |
| 3 | `POST /v1/accounts` | 201 | 13 | `qa-21e01e93-0ede-4971-b2d0-2106d7c20b41` |
| 4 | `POST /v1/auth/token` | 200 | 20 | `qa-e8005357-5a03-415b-bda0-8258c9fa64a7` |
| 5 | `POST /v1/conversations` | 201 | 7 | `qa-5ff6dd8a-a38c-4cd3-babc-99de6545abc2` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-6fe48aed-057c-473a-a1d3-8ae282383bef` |
| 7 | `GET /v1/conversations/{id}` | 403 | 14 | `qa-ef2f83a7-8721-414d-aa18-c56936b17ff7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 46 | `qa-eabe626c-ff22-4900-a6a7-9c8e527ff4a2` |
| 9 | `POST /v1/auth/token` | 401 | 23 | `qa-22a92d13-8b2f-4e59-86d6-6b62187fc4be` |
| 10 | `POST /v1/auth/token` | 200 | 23 | `qa-aed5af3d-858c-40e1-85d1-0e9dc471a9a3` |
| 11 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-c2274db7-91b4-40a0-958d-6b800a1d84d9` |
| 12 | `POST /v1/auth/token` | 401 | 11 | `qa-fe7b6f15-c282-45bc-b2a7-dd2a39c5c34c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 52 | `qa-a7397b96-3c0c-41b2-b19b-4931c7687a85` |
| 14 | `POST /v1/auth/token` | 401 | 14 | `qa-78f57c0c-b1f9-4aff-bd72-0a75315f1316` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a33b7a37-49a2-4dd9-b80d-7e69f3675285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a33b7a37-49a2-4dd9-b80d-7e69f3675285
Content-Type: application/json

--- request body ---
{"handle":"qa-32b39034eac6","displayName":"QA 32b39034eac6","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a33b7a37-49a2-4dd9-b80d-7e69f3675285
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Location: /v1/accounts/qa-32b39034eac6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_baf2d448-3434-43d6-a9fb-931a3820b915","handle":"qa-32b39034eac6","displayName":"QA 32b39034eac6","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.014175322Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-08545b0d-b08c-40cb-aa2e-8814a41972e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08545b0d-b08c-40cb-aa2e-8814a41972e4
Content-Type: application/json

--- request body ---
{"handle":"qa-81dde6a65f84","displayName":"QA 81dde6a65f84","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-08545b0d-b08c-40cb-aa2e-8814a41972e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Location: /v1/accounts/qa-81dde6a65f84
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60b79387-4382-4233-b8c2-3188c5079e41","handle":"qa-81dde6a65f84","displayName":"QA 81dde6a65f84","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.074961279Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-21e01e93-0ede-4971-b2d0-2106d7c20b41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21e01e93-0ede-4971-b2d0-2106d7c20b41
Content-Type: application/json

--- request body ---
{"handle":"qa-cadbf3383a17","displayName":"QA cadbf3383a17","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-21e01e93-0ede-4971-b2d0-2106d7c20b41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Location: /v1/accounts/qa-cadbf3383a17
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b63142b4-ff6f-477a-bb34-93314b0547e2","handle":"qa-cadbf3383a17","displayName":"QA cadbf3383a17","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.096886752Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e8005357-5a03-415b-bda0-8258c9fa64a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8005357-5a03-415b-bda0-8258c9fa64a7
Content-Type: application/json

--- request body ---
{"handle":"qa-32b39034eac6","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8005357-5a03-415b-bda0-8258c9fa64a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_baf2d448-3434-43d6-a9fb-931a3820b915"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5ff6dd8a-a38c-4cd3-babc-99de6545abc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ff6dd8a-a38c-4cd3-babc-99de6545abc2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-81dde6a65f84","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ff6dd8a-a38c-4cd3-babc-99de6545abc2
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
Location: /v1/conversations/cnv_ff69efb7-f6a7-4a47-ad18-96d1c7449468
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ff69efb7-f6a7-4a47-ad18-96d1c7449468","subject":"Error contract","status":"open","region":"eu","participants":["qa-32b39034eac6","qa-81dde6a65f84"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.158301219Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6fe48aed-057c-473a-a1d3-8ae282383bef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe48aed-057c-473a-a1d3-8ae282383bef
Content-Type: application/json

--- request body ---
{"handle":"qa-cadbf3383a17","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fe48aed-057c-473a-a1d3-8ae282383bef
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b63142b4-ff6f-477a-bb34-93314b0547e2"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_ff69efb7-f6a7-4a47-ad18-96d1c7449468
correlation: qa-ef2f83a7-8721-414d-aa18-c56936b17ff7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef2f83a7-8721-414d-aa18-c56936b17ff7
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef2f83a7-8721-414d-aa18-c56936b17ff7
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ff69efb7-f6a7-4a47-ad18-96d1c7449468","correlationId":"qa-ef2f83a7-8721-414d-aa18-c56936b17ff7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eabe626c-ff22-4900-a6a7-9c8e527ff4a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eabe626c-ff22-4900-a6a7-9c8e527ff4a2
Content-Type: application/json

--- response: 204 in 46 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eabe626c-ff22-4900-a6a7-9c8e527ff4a2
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
correlation: qa-22a92d13-8b2f-4e59-86d6-6b62187fc4be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22a92d13-8b2f-4e59-86d6-6b62187fc4be
Content-Type: application/json

--- request body ---
{"handle":"qa-cadbf3383a17","password":"****"}

--- response: 401 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22a92d13-8b2f-4e59-86d6-6b62187fc4be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22a92d13-8b2f-4e59-86d6-6b62187fc4be"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-aed5af3d-858c-40e1-85d1-0e9dc471a9a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aed5af3d-858c-40e1-85d1-0e9dc471a9a3
Content-Type: application/json

--- request body ---
{"handle":"qa-81dde6a65f84","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-aed5af3d-858c-40e1-85d1-0e9dc471a9a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60b79387-4382-4233-b8c2-3188c5079e41"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c2274db7-91b4-40a0-958d-6b800a1d84d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2274db7-91b4-40a0-958d-6b800a1d84d9
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c2274db7-91b4-40a0-958d-6b800a1d84d9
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
correlation: qa-fe7b6f15-c282-45bc-b2a7-dd2a39c5c34c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe7b6f15-c282-45bc-b2a7-dd2a39c5c34c
Content-Type: application/json

--- request body ---
{"handle":"qa-81dde6a65f84","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe7b6f15-c282-45bc-b2a7-dd2a39c5c34c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe7b6f15-c282-45bc-b2a7-dd2a39c5c34c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a7397b96-3c0c-41b2-b19b-4931c7687a85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7397b96-3c0c-41b2-b19b-4931c7687a85
Content-Type: application/json

--- response: 204 in 52 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a7397b96-3c0c-41b2-b19b-4931c7687a85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-78f57c0c-b1f9-4aff-bd72-0a75315f1316

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78f57c0c-b1f9-4aff-bd72-0a75315f1316
Content-Type: application/json

--- request body ---
{"handle":"qa-32b39034eac6","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78f57c0c-b1f9-4aff-bd72-0a75315f1316
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78f57c0c-b1f9-4aff-bd72-0a75315f1316"}
```
