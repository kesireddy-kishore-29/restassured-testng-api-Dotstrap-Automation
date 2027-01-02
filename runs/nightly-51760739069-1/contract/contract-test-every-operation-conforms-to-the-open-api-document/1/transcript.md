# Transcript: Every operation in the OpenAPI document answers as documented (checked per response)

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#everyOperationConformsToTheOpenApiDocument` |
| Features | FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 23 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-ba231afa-7113-4647-ba2d-4d08c669493a` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-7c53f47c-65a3-4d8b-95f0-fa793984f265` |
| 3 | `GET /health` | 200 | 7 | `qa-74ec678c-5e68-468e-a268-b673d11899c0` |
| 4 | `POST /v1/auth/token` | 200 | 9 | `qa-5627a54c-d847-4e98-a4c1-1178404f4491` |
| 5 | `GET /v1/accounts/me` | 200 | 3 | `qa-2f3d451c-aab3-4250-9472-e15fc2ba68c4` |
| 6 | `PATCH /v1/accounts/me` | 200 | 13 | `qa-14c143dd-f460-4f2b-a548-9d3a5a17e84b` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 34 | `qa-7d2e2b0a-1853-4143-9f2c-29d55092cf96` |
| 8 | `POST /v1/conversations` | 201 | 11 | `qa-d9769499-882c-4801-b97b-72515dfe6040` |
| 9 | `GET /v1/conversations` | 200 | 8 | `qa-e71d13b9-7ab2-4fb4-ac36-8db68950a9ef` |
| 10 | `POST /v1/auth/token` | 200 | 24 | `qa-01a6e090-c2f1-437e-94cd-080dc093e571` |
| 11 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-cbf08745-ede8-4356-85b4-84cea5733dfd` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 14 | `qa-28b61c4b-7112-494f-815b-d9263bab5feb` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-7c986241-154d-4165-b013-433e5bf124d2` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 15 | `qa-700e963e-44e5-4f9e-8f25-177aa18534d3` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-3fa141b5-b799-4c06-8782-eaab18b78928` |
| 16 | `GET /v1/credits/balance` | 200 | 8 | `qa-a4dfcdd3-1636-4a2f-a489-049687d70f5f` |
| 17 | `GET /v1/credits/ledger` | 200 | 7 | `qa-5f2e997a-b304-43c8-9129-f82dd66ee1eb` |
| 18 | `POST /v1/credits/purchases` | 201 | 9 | `qa-a17bf080-38a7-440e-b9cc-d1864eb94051` |
| 19 | `GET /v1/admin/stats` | 403 | 7 | `qa-b6a1b887-7b13-48ae-9b66-8cdb9ec0bf18` |
| 20 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-6cb9f92f-b7f1-4caa-9850-3618c8200e3c` |
| 21 | `POST /v1/auth/token` | 401 | 10 | `qa-c1ff3d79-9b75-4ecd-a850-6e92fb4c23ba` |
| 22 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-59356140-5fda-4326-863e-739d2780aa76` |
| 23 | `POST /v1/auth/token` | 401 | 7 | `qa-5bbca542-379c-4e82-9b74-723f3ab85b3d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ba231afa-7113-4647-ba2d-4d08c669493a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba231afa-7113-4647-ba2d-4d08c669493a
Content-Type: application/json

--- request body ---
{"handle":"qa-83b44c247cff","displayName":"QA 83b44c247cff","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba231afa-7113-4647-ba2d-4d08c669493a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 6
Location: /v1/accounts/qa-83b44c247cff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d67474e-2820-4cea-abdc-8b8fec6aad55","handle":"qa-83b44c247cff","displayName":"QA 83b44c247cff","region":"eu","role":"user","createdAt":"2026-12-25T09:11:16.259260299Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7c53f47c-65a3-4d8b-95f0-fa793984f265

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c53f47c-65a3-4d8b-95f0-fa793984f265
Content-Type: application/json

--- request body ---
{"handle":"qa-a52c770681b2","displayName":"QA a52c770681b2","password":"****","region":"us"}

--- response: 201 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c53f47c-65a3-4d8b-95f0-fa793984f265
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 6
Location: /v1/accounts/qa-a52c770681b2
X-Served-Region: us
Content-Length: 181

{"id":"acc_6f1e80b9-8b16-43de-9519-ffd1101801ef","handle":"qa-a52c770681b2","displayName":"QA a52c770681b2","region":"us","role":"user","createdAt":"2026-12-25T09:11:16.273927534Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-74ec678c-5e68-468e-a268-b673d11899c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74ec678c-5e68-468e-a268-b673d11899c0
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-74ec678c-5e68-468e-a268-b673d11899c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5627a54c-d847-4e98-a4c1-1178404f4491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5627a54c-d847-4e98-a4c1-1178404f4491
Content-Type: application/json

--- request body ---
{"handle":"qa-83b44c247cff","password":"****"}

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5627a54c-d847-4e98-a4c1-1178404f4491
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d67474e-2820-4cea-abdc-8b8fec6aad55"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f3d451c-aab3-4250-9472-e15fc2ba68c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f3d451c-aab3-4250-9472-e15fc2ba68c4
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f3d451c-aab3-4250-9472-e15fc2ba68c4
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
Content-Length: 181

{"id":"acc_5d67474e-2820-4cea-abdc-8b8fec6aad55","handle":"qa-83b44c247cff","displayName":"QA 83b44c247cff","region":"eu","role":"user","createdAt":"2026-12-25T09:11:16.259260299Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-14c143dd-f460-4f2b-a548-9d3a5a17e84b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14c143dd-f460-4f2b-a548-9d3a5a17e84b
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-14c143dd-f460-4f2b-a548-9d3a5a17e84b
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
Content-Length: 178

{"id":"acc_5d67474e-2820-4cea-abdc-8b8fec6aad55","handle":"qa-83b44c247cff","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-25T09:11:16.259260299Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-a52c770681b2
correlation: qa-7d2e2b0a-1853-4143-9f2c-29d55092cf96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d2e2b0a-1853-4143-9f2c-29d55092cf96
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d2e2b0a-1853-4143-9f2c-29d55092cf96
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
Content-Length: 74

{"handle":"qa-a52c770681b2","displayName":"QA a52c770681b2","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-d9769499-882c-4801-b97b-72515dfe6040

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9769499-882c-4801-b97b-72515dfe6040
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a52c770681b2","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9769499-882c-4801-b97b-72515dfe6040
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
Location: /v1/conversations/cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce
X-Data-Region: us
Content-Length: 238

{"id":"cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-83b44c247cff","qa-a52c770681b2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:16.399118356Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-e71d13b9-7ab2-4fb4-ac36-8db68950a9ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e71d13b9-7ab2-4fb4-ac36-8db68950a9ef
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e71d13b9-7ab2-4fb4-ac36-8db68950a9ef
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
Content-Length: 260

{"items":[{"id":"cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-83b44c247cff","qa-a52c770681b2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:16.399118356Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-01a6e090-c2f1-437e-94cd-080dc093e571

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01a6e090-c2f1-437e-94cd-080dc093e571
Content-Type: application/json

--- request body ---
{"handle":"qa-a52c770681b2","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-01a6e090-c2f1-437e-94cd-080dc093e571
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f1e80b9-8b16-43de-9519-ffd1101801ef"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce
correlation: qa-cbf08745-ede8-4356-85b4-84cea5733dfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbf08745-ede8-4356-85b4-84cea5733dfd
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbf08745-ede8-4356-85b4-84cea5733dfd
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-83b44c247cff","qa-a52c770681b2"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-25T09:11:16.399118356Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce/messages
correlation: qa-28b61c4b-7112-494f-815b-d9263bab5feb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28b61c4b-7112-494f-815b-d9263bab5feb
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-28b61c4b-7112-494f-815b-d9263bab5feb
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
X-Served-Region: us
Content-Length: 215

{"items":[{"id":"msg_10c965ec-cecc-4129-8f06-48bb144ea329","conversationId":"cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce","sender":"qa-83b44c247cff","body":"Hi","createdAt":"2026-12-25T09:11:16.399124275Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce/messages
correlation: qa-7c986241-154d-4165-b013-433e5bf124d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c986241-154d-4165-b013-433e5bf124d2
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c986241-154d-4165-b013-433e5bf124d2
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
X-Served-Region: us
Content-Length: 196

{"id":"msg_537d8d4c-99c5-466e-8d35-48737bbbe40b","conversationId":"cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce","sender":"qa-a52c770681b2","body":"Reply","createdAt":"2026-12-25T09:11:16.503330203Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce/read
correlation: qa-700e963e-44e5-4f9e-8f25-177aa18534d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-700e963e-44e5-4f9e-8f25-177aa18534d3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-700e963e-44e5-4f9e-8f25-177aa18534d3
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
Content-Length: 77

{"conversationId":"cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce/close
correlation: qa-3fa141b5-b799-4c06-8782-eaab18b78928

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fa141b5-b799-4c06-8782-eaab18b78928
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fa141b5-b799-4c06-8782-eaab18b78928
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-83b44c247cff","qa-a52c770681b2"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-25T09:11:16.399118356Z","closedAt":"2026-12-25T09:11:16.539572322Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-a4dfcdd3-1636-4a2f-a489-049687d70f5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4dfcdd3-1636-4a2f-a489-049687d70f5f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4dfcdd3-1636-4a2f-a489-049687d70f5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_5d67474e-2820-4cea-abdc-8b8fec6aad55"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-5f2e997a-b304-43c8-9129-f82dd66ee1eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f2e997a-b304-43c8-9129-f82dd66ee1eb
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f2e997a-b304-43c8-9129-f82dd66ee1eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 393

{"items":[{"id":"led_1bbecfb5-fc4b-46a6-89d3-951fe9bd5591","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-25T09:11:16.259271847Z"},{"id":"led_7f06c65d-a6ca-44e7-b4d2-359b22a0ebe1","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_ba0278a6-83ce-484d-b78c-222fc5a598ce","createdAt":"2026-12-25T09:11:16.399110414Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a17bf080-38a7-440e-b9cc-d1864eb94051

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2c9261d1a0854fd4bf1b742c0b98e4b1
X-Correlation-Id: qa-a17bf080-38a7-440e-b9cc-d1864eb94051
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a17bf080-38a7-440e-b9cc-d1864eb94051
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_ac13ca08-b2ec-45a2-85b4-70428046a7b1
Content-Length: 144

{"id":"pur_ac13ca08-b2ec-45a2-85b4-70428046a7b1","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-25T09:11:16.582362751Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-b6a1b887-7b13-48ae-9b66-8cdb9ec0bf18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6a1b887-7b13-48ae-9b66-8cdb9ec0bf18
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6a1b887-7b13-48ae-9b66-8cdb9ec0bf18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-b6a1b887-7b13-48ae-9b66-8cdb9ec0bf18"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6cb9f92f-b7f1-4caa-9850-3618c8200e3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cb9f92f-b7f1-4caa-9850-3618c8200e3c
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6cb9f92f-b7f1-4caa-9850-3618c8200e3c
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
X-Served-Region: us
```

## 21. POST /v1/auth/token

```text
#21 POST http://localhost:7070/v1/auth/token
correlation: qa-c1ff3d79-9b75-4ecd-a850-6e92fb4c23ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1ff3d79-9b75-4ecd-a850-6e92fb4c23ba
Content-Type: application/json

--- request body ---
{"handle":"qa-a52c770681b2","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1ff3d79-9b75-4ecd-a850-6e92fb4c23ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c1ff3d79-9b75-4ecd-a850-6e92fb4c23ba"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59356140-5fda-4326-863e-739d2780aa76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59356140-5fda-4326-863e-739d2780aa76
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59356140-5fda-4326-863e-739d2780aa76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
```

## 23. POST /v1/auth/token

```text
#23 POST http://localhost:7070/v1/auth/token
correlation: qa-5bbca542-379c-4e82-9b74-723f3ab85b3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bbca542-379c-4e82-9b74-723f3ab85b3d
Content-Type: application/json

--- request body ---
{"handle":"qa-83b44c247cff","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bbca542-379c-4e82-9b74-723f3ab85b3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5bbca542-379c-4e82-9b74-723f3ab85b3d"}
```
