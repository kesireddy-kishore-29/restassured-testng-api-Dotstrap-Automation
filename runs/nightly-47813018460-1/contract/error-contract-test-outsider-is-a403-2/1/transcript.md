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
| 1 | `POST /v1/accounts` | 201 | 58 | `qa-a61f0674-938b-4495-9460-1db0484fc35f` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-7bf2ec81-244a-40a2-b6de-15062d105a1a` |
| 3 | `POST /v1/accounts` | 201 | 63 | `qa-c77355a2-7a5a-4434-b295-f45ef8287d48` |
| 4 | `POST /v1/auth/token` | 200 | 45 | `qa-a260b8df-d580-4f3b-913a-abef3b298228` |
| 5 | `POST /v1/conversations` | 201 | 12 | `qa-044badaf-8073-4ae9-8db9-8d12cbe59402` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-0e8cad55-aa61-411d-8eca-dcd72c8bd55c` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 14 | `qa-a846cc3b-84eb-4970-9d29-11eee798bda9` |
| 8 | `DELETE /v1/accounts/me` | 204 | 55 | `qa-e89e584e-4ade-404d-aaf6-32044b75a417` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-0faf92e9-77fa-403f-9ee5-f784268956b5` |
| 10 | `POST /v1/auth/token` | 200 | 60 | `qa-929cd491-b550-4f2b-ba01-a96563f6a002` |
| 11 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-f177ed3f-25a0-4306-b244-fc5d80d48501` |
| 12 | `POST /v1/auth/token` | 401 | 33 | `qa-58b418a1-a7cb-478d-809f-0168132eac06` |
| 13 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-65972f58-e427-4295-8038-8f9176cfd363` |
| 14 | `POST /v1/auth/token` | 401 | 31 | `qa-7d9a3e43-c8de-4395-b35c-5a522fbe574e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a61f0674-938b-4495-9460-1db0484fc35f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a61f0674-938b-4495-9460-1db0484fc35f
Content-Type: application/json

--- request body ---
{"handle":"qa-5f9007e0f193","displayName":"QA 5f9007e0f193","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a61f0674-938b-4495-9460-1db0484fc35f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Location: /v1/accounts/qa-5f9007e0f193
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68710a04-02e2-4022-bdd5-ed68be95801c","handle":"qa-5f9007e0f193","displayName":"QA 5f9007e0f193","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.506091644Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7bf2ec81-244a-40a2-b6de-15062d105a1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bf2ec81-244a-40a2-b6de-15062d105a1a
Content-Type: application/json

--- request body ---
{"handle":"qa-07fa48d094ae","displayName":"QA 07fa48d094ae","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bf2ec81-244a-40a2-b6de-15062d105a1a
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
Location: /v1/accounts/qa-07fa48d094ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9413c484-3af6-4693-9e35-52a3c42f1293","handle":"qa-07fa48d094ae","displayName":"QA 07fa48d094ae","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.570533731Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c77355a2-7a5a-4434-b295-f45ef8287d48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c77355a2-7a5a-4434-b295-f45ef8287d48
Content-Type: application/json

--- request body ---
{"handle":"qa-d2868aae4e8b","displayName":"QA d2868aae4e8b","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c77355a2-7a5a-4434-b295-f45ef8287d48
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
Location: /v1/accounts/qa-d2868aae4e8b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47de0001-8e32-4fd2-8837-6be39134857e","handle":"qa-d2868aae4e8b","displayName":"QA d2868aae4e8b","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.655336199Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a260b8df-d580-4f3b-913a-abef3b298228

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a260b8df-d580-4f3b-913a-abef3b298228
Content-Type: application/json

--- request body ---
{"handle":"qa-5f9007e0f193","password":"****"}

--- response: 200 in 45 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a260b8df-d580-4f3b-913a-abef3b298228
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68710a04-02e2-4022-bdd5-ed68be95801c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-044badaf-8073-4ae9-8db9-8d12cbe59402

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-044badaf-8073-4ae9-8db9-8d12cbe59402
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-07fa48d094ae","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-044badaf-8073-4ae9-8db9-8d12cbe59402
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
Location: /v1/conversations/cnv_ac6cc36f-2db3-47e6-8011-ffb4ce0a94cc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ac6cc36f-2db3-47e6-8011-ffb4ce0a94cc","subject":"Error contract","status":"open","region":"eu","participants":["qa-5f9007e0f193","qa-07fa48d094ae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.767416055Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0e8cad55-aa61-411d-8eca-dcd72c8bd55c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e8cad55-aa61-411d-8eca-dcd72c8bd55c
Content-Type: application/json

--- request body ---
{"handle":"qa-d2868aae4e8b","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e8cad55-aa61-411d-8eca-dcd72c8bd55c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47de0001-8e32-4fd2-8837-6be39134857e"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ac6cc36f-2db3-47e6-8011-ffb4ce0a94cc/messages
correlation: qa-a846cc3b-84eb-4970-9d29-11eee798bda9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a846cc3b-84eb-4970-9d29-11eee798bda9
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a846cc3b-84eb-4970-9d29-11eee798bda9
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ac6cc36f-2db3-47e6-8011-ffb4ce0a94cc/messages","correlationId":"qa-a846cc3b-84eb-4970-9d29-11eee798bda9"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e89e584e-4ade-404d-aaf6-32044b75a417

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e89e584e-4ade-404d-aaf6-32044b75a417
Content-Type: application/json

--- response: 204 in 55 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e89e584e-4ade-404d-aaf6-32044b75a417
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
correlation: qa-0faf92e9-77fa-403f-9ee5-f784268956b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0faf92e9-77fa-403f-9ee5-f784268956b5
Content-Type: application/json

--- request body ---
{"handle":"qa-d2868aae4e8b","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0faf92e9-77fa-403f-9ee5-f784268956b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0faf92e9-77fa-403f-9ee5-f784268956b5"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-929cd491-b550-4f2b-ba01-a96563f6a002

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-929cd491-b550-4f2b-ba01-a96563f6a002
Content-Type: application/json

--- request body ---
{"handle":"qa-07fa48d094ae","password":"****"}

--- response: 200 in 60 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-929cd491-b550-4f2b-ba01-a96563f6a002
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9413c484-3af6-4693-9e35-52a3c42f1293"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f177ed3f-25a0-4306-b244-fc5d80d48501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f177ed3f-25a0-4306-b244-fc5d80d48501
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f177ed3f-25a0-4306-b244-fc5d80d48501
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
correlation: qa-58b418a1-a7cb-478d-809f-0168132eac06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58b418a1-a7cb-478d-809f-0168132eac06
Content-Type: application/json

--- request body ---
{"handle":"qa-07fa48d094ae","password":"****"}

--- response: 401 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58b418a1-a7cb-478d-809f-0168132eac06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-58b418a1-a7cb-478d-809f-0168132eac06"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65972f58-e427-4295-8038-8f9176cfd363

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65972f58-e427-4295-8038-8f9176cfd363
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65972f58-e427-4295-8038-8f9176cfd363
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
correlation: qa-7d9a3e43-c8de-4395-b35c-5a522fbe574e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d9a3e43-c8de-4395-b35c-5a522fbe574e
Content-Type: application/json

--- request body ---
{"handle":"qa-5f9007e0f193","password":"****"}

--- response: 401 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d9a3e43-c8de-4395-b35c-5a522fbe574e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d9a3e43-c8de-4395-b35c-5a522fbe574e"}
```
