# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 73 | `qa-ec3ba836-1211-4b32-bf25-fa1e42df39e0` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-437b02da-2888-47aa-9413-2ab43a7e2c25` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-0e18cae5-bb4f-4ac1-ab96-723929ac7336` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-a87f6463-0cd6-4b1c-8fb8-4ca55656702f` |
| 5 | `PATCH /v1/accounts/me` | 503 | 13 | `qa-fdc5e54c-159c-4f37-a720-5920be4e50aa` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-c76c766d-dd13-4343-a47d-3cdb6822039f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-41151ce6-90de-498a-88c4-724933abcbd2` |
| 8 | `POST /v1/auth/token` | 401 | 78 | `qa-396576c6-5fd3-4c6f-96de-b995b94cc1d9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-b4272f87-6622-4562-9a0d-6b49043e6fe8` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-7550e6a4-42c9-4022-95cc-50986e7180bc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ec3ba836-1211-4b32-bf25-fa1e42df39e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec3ba836-1211-4b32-bf25-fa1e42df39e0
Content-Type: application/json

--- request body ---
{"handle":"qa-aeae1e5e51f3","displayName":"QA aeae1e5e51f3","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec3ba836-1211-4b32-bf25-fa1e42df39e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-aeae1e5e51f3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e4c7cac-1fd8-4d97-aa92-08dfd73bffd3","handle":"qa-aeae1e5e51f3","displayName":"QA aeae1e5e51f3","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.372180801Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-437b02da-2888-47aa-9413-2ab43a7e2c25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-437b02da-2888-47aa-9413-2ab43a7e2c25
Content-Type: application/json

--- request body ---
{"handle":"qa-221086ea79c2","displayName":"QA 221086ea79c2","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-437b02da-2888-47aa-9413-2ab43a7e2c25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Location: /v1/accounts/qa-221086ea79c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ebdd085-d11f-4cad-97bf-4e5689b88ce9","handle":"qa-221086ea79c2","displayName":"QA 221086ea79c2","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.425729250Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0e18cae5-bb4f-4ac1-ab96-723929ac7336

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e18cae5-bb4f-4ac1-ab96-723929ac7336
Content-Type: application/json

--- request body ---
{"handle":"qa-aeae1e5e51f3","password":"****"}

--- response: 200 in 44 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e18cae5-bb4f-4ac1-ab96-723929ac7336
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e4c7cac-1fd8-4d97-aa92-08dfd73bffd3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a87f6463-0cd6-4b1c-8fb8-4ca55656702f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a87f6463-0cd6-4b1c-8fb8-4ca55656702f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-221086ea79c2","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a87f6463-0cd6-4b1c-8fb8-4ca55656702f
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
Location: /v1/conversations/cnv_f6282df8-3a53-4421-aa44-923bac0d1475
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f6282df8-3a53-4421-aa44-923bac0d1475","subject":"Error contract","status":"open","region":"eu","participants":["qa-aeae1e5e51f3","qa-221086ea79c2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.513595761Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-fdc5e54c-159c-4f37-a720-5920be4e50aa

--- request headers ---
Accept: application/json
X-Fault-Key: d7324c1d-75a9-4989-8c50-d9912fa0c59a
X-Fault: unavailable-once
X-Correlation-Id: qa-fdc5e54c-159c-4f37-a720-5920be4e50aa
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fdc5e54c-159c-4f37-a720-5920be4e50aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-fdc5e54c-159c-4f37-a720-5920be4e50aa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c76c766d-dd13-4343-a47d-3cdb6822039f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c76c766d-dd13-4343-a47d-3cdb6822039f
Content-Type: application/json

--- request body ---
{"handle":"qa-221086ea79c2","password":"****"}

--- response: 200 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c76c766d-dd13-4343-a47d-3cdb6822039f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ebdd085-d11f-4cad-97bf-4e5689b88ce9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-41151ce6-90de-498a-88c4-724933abcbd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41151ce6-90de-498a-88c4-724933abcbd2
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-41151ce6-90de-498a-88c4-724933abcbd2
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-396576c6-5fd3-4c6f-96de-b995b94cc1d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-396576c6-5fd3-4c6f-96de-b995b94cc1d9
Content-Type: application/json

--- request body ---
{"handle":"qa-221086ea79c2","password":"****"}

--- response: 401 in 78 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-396576c6-5fd3-4c6f-96de-b995b94cc1d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-396576c6-5fd3-4c6f-96de-b995b94cc1d9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4272f87-6622-4562-9a0d-6b49043e6fe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4272f87-6622-4562-9a0d-6b49043e6fe8
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4272f87-6622-4562-9a0d-6b49043e6fe8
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7550e6a4-42c9-4022-95cc-50986e7180bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7550e6a4-42c9-4022-95cc-50986e7180bc
Content-Type: application/json

--- request body ---
{"handle":"qa-aeae1e5e51f3","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7550e6a4-42c9-4022-95cc-50986e7180bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7550e6a4-42c9-4022-95cc-50986e7180bc"}
```
