# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 440 | `qa-7d4c060e-5596-41de-a83c-8d2206f43d5f` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-582b9691-a453-41cd-95c9-6960647eb63e` |
| 3 | `POST /v1/accounts` | 201 | 36 | `qa-7d4cfbca-372b-4e66-bdf9-4a418e2e256c` |
| 4 | `POST /v1/auth/token` | 200 | 23 | `qa-d17b7483-9e06-4fe9-a00d-ccf77cd31c43` |
| 5 | `POST /v1/conversations` | 201 | 31 | `qa-1c2fb750-0aeb-4e47-bbea-d22e9db70e51` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-47fa5fcf-83ee-4cee-8cc6-39efda3207df` |
| 7 | `GET /v1/conversations/{id}` | 403 | 17 | `qa-6386a50a-994e-4552-b3f7-a1651727c534` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 21 | `qa-eda9bc11-35af-4bf0-86f0-9bf0ca475c79` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 10 | `qa-96a1299e-63b1-49c4-8260-3fe4e1d38655` |
| 10 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-51bd2b22-3b44-4044-8a07-bb3145a9ada8` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-88920fd8-998a-45c8-af78-adde8ba00dce` |
| 12 | `POST /v1/auth/token` | 200 | 20 | `qa-a575eda1-1533-4188-84bc-da20034c9ccf` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-bec01c32-e821-4aaf-bb48-2e413de56630` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-dc7e49f2-1412-4e41-b73b-1e40dea0e283` |
| 15 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-4c354460-0fb3-4f54-ae9d-5596d97c6c63` |
| 16 | `POST /v1/auth/token` | 401 | 13 | `qa-afb79422-65a4-45f9-b8f2-d1e760049b9d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7d4c060e-5596-41de-a83c-8d2206f43d5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d4c060e-5596-41de-a83c-8d2206f43d5f
Content-Type: application/json

--- request body ---
{"handle":"qa-4eb53d400853","displayName":"QA 4eb53d400853","password":"****","region":"eu"}

--- response: 201 in 440 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d4c060e-5596-41de-a83c-8d2206f43d5f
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
Location: /v1/accounts/qa-4eb53d400853
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6c6d68bc-0812-4df0-9307-8316b4a3688b","handle":"qa-4eb53d400853","displayName":"QA 4eb53d400853","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.905119418Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-582b9691-a453-41cd-95c9-6960647eb63e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-582b9691-a453-41cd-95c9-6960647eb63e
Content-Type: application/json

--- request body ---
{"handle":"qa-cb3883d6c228","displayName":"QA cb3883d6c228","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-582b9691-a453-41cd-95c9-6960647eb63e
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
Location: /v1/accounts/qa-cb3883d6c228
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b98893a4-9499-4aef-aed7-42913b6d5643","handle":"qa-cb3883d6c228","displayName":"QA cb3883d6c228","region":"eu","role":"user","createdAt":"2026-12-12T17:00:12.221933947Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-7d4cfbca-372b-4e66-bdf9-4a418e2e256c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d4cfbca-372b-4e66-bdf9-4a418e2e256c
Content-Type: application/json

--- request body ---
{"handle":"qa-4e750baf09e1","displayName":"QA 4e750baf09e1","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d4cfbca-372b-4e66-bdf9-4a418e2e256c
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
Location: /v1/accounts/qa-4e750baf09e1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b4c45a7c-7107-4950-9955-a383a79514c3","handle":"qa-4e750baf09e1","displayName":"QA 4e750baf09e1","region":"eu","role":"user","createdAt":"2026-12-12T17:00:12.277559375Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d17b7483-9e06-4fe9-a00d-ccf77cd31c43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d17b7483-9e06-4fe9-a00d-ccf77cd31c43
Content-Type: application/json

--- request body ---
{"handle":"qa-4eb53d400853","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-d17b7483-9e06-4fe9-a00d-ccf77cd31c43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c6d68bc-0812-4df0-9307-8316b4a3688b"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1c2fb750-0aeb-4e47-bbea-d22e9db70e51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c2fb750-0aeb-4e47-bbea-d22e9db70e51
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cb3883d6c228","subject":"Private","message":"Just us"}

--- response: 201 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c2fb750-0aeb-4e47-bbea-d22e9db70e51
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
Location: /v1/conversations/cnv_239f8314-0cf0-4240-b603-9e95fe56043d
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_239f8314-0cf0-4240-b603-9e95fe56043d","subject":"Private","status":"open","region":"eu","participants":["qa-4eb53d400853","qa-cb3883d6c228"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:12.370936252Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-47fa5fcf-83ee-4cee-8cc6-39efda3207df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47fa5fcf-83ee-4cee-8cc6-39efda3207df
Content-Type: application/json

--- request body ---
{"handle":"qa-4e750baf09e1","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-47fa5fcf-83ee-4cee-8cc6-39efda3207df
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b4c45a7c-7107-4950-9955-a383a79514c3"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_239f8314-0cf0-4240-b603-9e95fe56043d
correlation: qa-6386a50a-994e-4552-b3f7-a1651727c534

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6386a50a-994e-4552-b3f7-a1651727c534
Content-Type: application/json

--- response: 403 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6386a50a-994e-4552-b3f7-a1651727c534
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_239f8314-0cf0-4240-b603-9e95fe56043d","correlationId":"qa-6386a50a-994e-4552-b3f7-a1651727c534"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_239f8314-0cf0-4240-b603-9e95fe56043d/messages
correlation: qa-eda9bc11-35af-4bf0-86f0-9bf0ca475c79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda9bc11-35af-4bf0-86f0-9bf0ca475c79
Content-Type: application/json

--- response: 403 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eda9bc11-35af-4bf0-86f0-9bf0ca475c79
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_239f8314-0cf0-4240-b603-9e95fe56043d/messages","correlationId":"qa-eda9bc11-35af-4bf0-86f0-9bf0ca475c79"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_239f8314-0cf0-4240-b603-9e95fe56043d/messages
correlation: qa-96a1299e-63b1-49c4-8260-3fe4e1d38655

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96a1299e-63b1-49c4-8260-3fe4e1d38655
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96a1299e-63b1-49c4-8260-3fe4e1d38655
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_239f8314-0cf0-4240-b603-9e95fe56043d/messages","correlationId":"qa-96a1299e-63b1-49c4-8260-3fe4e1d38655"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-51bd2b22-3b44-4044-8a07-bb3145a9ada8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51bd2b22-3b44-4044-8a07-bb3145a9ada8
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-51bd2b22-3b44-4044-8a07-bb3145a9ada8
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-88920fd8-998a-45c8-af78-adde8ba00dce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88920fd8-998a-45c8-af78-adde8ba00dce
Content-Type: application/json

--- request body ---
{"handle":"qa-4e750baf09e1","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88920fd8-998a-45c8-af78-adde8ba00dce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88920fd8-998a-45c8-af78-adde8ba00dce"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-a575eda1-1533-4188-84bc-da20034c9ccf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a575eda1-1533-4188-84bc-da20034c9ccf
Content-Type: application/json

--- request body ---
{"handle":"qa-cb3883d6c228","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-a575eda1-1533-4188-84bc-da20034c9ccf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b98893a4-9499-4aef-aed7-42913b6d5643"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bec01c32-e821-4aaf-bb48-2e413de56630

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bec01c32-e821-4aaf-bb48-2e413de56630
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bec01c32-e821-4aaf-bb48-2e413de56630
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-dc7e49f2-1412-4e41-b73b-1e40dea0e283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc7e49f2-1412-4e41-b73b-1e40dea0e283
Content-Type: application/json

--- request body ---
{"handle":"qa-cb3883d6c228","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc7e49f2-1412-4e41-b73b-1e40dea0e283
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc7e49f2-1412-4e41-b73b-1e40dea0e283"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c354460-0fb3-4f54-ae9d-5596d97c6c63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c354460-0fb3-4f54-ae9d-5596d97c6c63
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c354460-0fb3-4f54-ae9d-5596d97c6c63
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-afb79422-65a4-45f9-b8f2-d1e760049b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afb79422-65a4-45f9-b8f2-d1e760049b9d
Content-Type: application/json

--- request body ---
{"handle":"qa-4eb53d400853","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afb79422-65a4-45f9-b8f2-d1e760049b9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afb79422-65a4-45f9-b8f2-d1e760049b9d"}
```
