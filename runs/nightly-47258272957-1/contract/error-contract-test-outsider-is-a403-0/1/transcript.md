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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-4a74780c-867c-415e-a6da-d371611cd87e` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-e0ce3d29-f217-49e0-869d-fb5fd6dc8ba4` |
| 3 | `POST /v1/accounts` | 201 | 29 | `qa-efacdc1a-fff9-4a03-a2b3-22928db5d6cf` |
| 4 | `POST /v1/auth/token` | 200 | 34 | `qa-b6554933-85fe-4b77-803b-2ad6c274bfc2` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-3280b277-d8a3-4736-a9c8-dbcd1b343def` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-30074d39-7183-4b02-b53e-de8bb1ba3667` |
| 7 | `GET /v1/conversations/{id}` | 403 | 14 | `qa-49acb4c7-edca-45b5-913d-69ad12f56936` |
| 8 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-752b4c1f-693a-4247-bc26-41b51cb22cec` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-0831a541-191b-4680-a75f-0154778782ab` |
| 10 | `POST /v1/auth/token` | 200 | 27 | `qa-159ba401-4360-4323-b185-35f052dde2ac` |
| 11 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-d8a4defd-46fc-4b57-bcad-63513eb49e45` |
| 12 | `POST /v1/auth/token` | 401 | 32 | `qa-5b7e6e2b-20c1-4489-b897-252a2c227903` |
| 13 | `DELETE /v1/accounts/me` | 204 | 65 | `qa-5698b8a3-7d95-439b-a6fd-9a6b96fed4b6` |
| 14 | `POST /v1/auth/token` | 401 | 41 | `qa-91b5df93-f7af-4a11-ac21-ad6f62693f4c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4a74780c-867c-415e-a6da-d371611cd87e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a74780c-867c-415e-a6da-d371611cd87e
Content-Type: application/json

--- request body ---
{"handle":"qa-5dd73107c6ac","displayName":"QA 5dd73107c6ac","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a74780c-867c-415e-a6da-d371611cd87e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Location: /v1/accounts/qa-5dd73107c6ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8375f4f5-9eeb-4c73-afd7-71b429cb02a0","handle":"qa-5dd73107c6ac","displayName":"QA 5dd73107c6ac","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.027436131Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e0ce3d29-f217-49e0-869d-fb5fd6dc8ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0ce3d29-f217-49e0-869d-fb5fd6dc8ba4
Content-Type: application/json

--- request body ---
{"handle":"qa-3569add224f7","displayName":"QA 3569add224f7","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0ce3d29-f217-49e0-869d-fb5fd6dc8ba4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Location: /v1/accounts/qa-3569add224f7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60edd814-f7a3-4dd2-a4ed-f400d95b18d3","handle":"qa-3569add224f7","displayName":"QA 3569add224f7","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.095678490Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-efacdc1a-fff9-4a03-a2b3-22928db5d6cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efacdc1a-fff9-4a03-a2b3-22928db5d6cf
Content-Type: application/json

--- request body ---
{"handle":"qa-9a3addb38af6","displayName":"QA 9a3addb38af6","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-efacdc1a-fff9-4a03-a2b3-22928db5d6cf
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
Location: /v1/accounts/qa-9a3addb38af6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a32f22d0-6868-4ac7-a146-6a36832b37bc","handle":"qa-9a3addb38af6","displayName":"QA 9a3addb38af6","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.157660562Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b6554933-85fe-4b77-803b-2ad6c274bfc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6554933-85fe-4b77-803b-2ad6c274bfc2
Content-Type: application/json

--- request body ---
{"handle":"qa-5dd73107c6ac","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6554933-85fe-4b77-803b-2ad6c274bfc2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8375f4f5-9eeb-4c73-afd7-71b429cb02a0"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3280b277-d8a3-4736-a9c8-dbcd1b343def

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3280b277-d8a3-4736-a9c8-dbcd1b343def
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3569add224f7","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3280b277-d8a3-4736-a9c8-dbcd1b343def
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
Location: /v1/conversations/cnv_c8fadc6c-44d6-45bf-96e0-8c2842cc05c1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8fadc6c-44d6-45bf-96e0-8c2842cc05c1","subject":"Error contract","status":"open","region":"eu","participants":["qa-5dd73107c6ac","qa-3569add224f7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.240415082Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-30074d39-7183-4b02-b53e-de8bb1ba3667

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30074d39-7183-4b02-b53e-de8bb1ba3667
Content-Type: application/json

--- request body ---
{"handle":"qa-9a3addb38af6","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-30074d39-7183-4b02-b53e-de8bb1ba3667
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a32f22d0-6868-4ac7-a146-6a36832b37bc"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_c8fadc6c-44d6-45bf-96e0-8c2842cc05c1
correlation: qa-49acb4c7-edca-45b5-913d-69ad12f56936

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49acb4c7-edca-45b5-913d-69ad12f56936
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49acb4c7-edca-45b5-913d-69ad12f56936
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c8fadc6c-44d6-45bf-96e0-8c2842cc05c1","correlationId":"qa-49acb4c7-edca-45b5-913d-69ad12f56936"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-752b4c1f-693a-4247-bc26-41b51cb22cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-752b4c1f-693a-4247-bc26-41b51cb22cec
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-752b4c1f-693a-4247-bc26-41b51cb22cec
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
correlation: qa-0831a541-191b-4680-a75f-0154778782ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0831a541-191b-4680-a75f-0154778782ab
Content-Type: application/json

--- request body ---
{"handle":"qa-9a3addb38af6","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0831a541-191b-4680-a75f-0154778782ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0831a541-191b-4680-a75f-0154778782ab"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-159ba401-4360-4323-b185-35f052dde2ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-159ba401-4360-4323-b185-35f052dde2ac
Content-Type: application/json

--- request body ---
{"handle":"qa-3569add224f7","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-159ba401-4360-4323-b185-35f052dde2ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60edd814-f7a3-4dd2-a4ed-f400d95b18d3"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d8a4defd-46fc-4b57-bcad-63513eb49e45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8a4defd-46fc-4b57-bcad-63513eb49e45
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d8a4defd-46fc-4b57-bcad-63513eb49e45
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
correlation: qa-5b7e6e2b-20c1-4489-b897-252a2c227903

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b7e6e2b-20c1-4489-b897-252a2c227903
Content-Type: application/json

--- request body ---
{"handle":"qa-3569add224f7","password":"****"}

--- response: 401 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b7e6e2b-20c1-4489-b897-252a2c227903
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5b7e6e2b-20c1-4489-b897-252a2c227903"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5698b8a3-7d95-439b-a6fd-9a6b96fed4b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5698b8a3-7d95-439b-a6fd-9a6b96fed4b6
Content-Type: application/json

--- response: 204 in 65 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5698b8a3-7d95-439b-a6fd-9a6b96fed4b6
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
correlation: qa-91b5df93-f7af-4a11-ac21-ad6f62693f4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91b5df93-f7af-4a11-ac21-ad6f62693f4c
Content-Type: application/json

--- request body ---
{"handle":"qa-5dd73107c6ac","password":"****"}

--- response: 401 in 41 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91b5df93-f7af-4a11-ac21-ad6f62693f4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91b5df93-f7af-4a11-ac21-ad6f62693f4c"}
```
