# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 263 | `qa-05a8f3ba-e65f-485e-b668-238cfa03445f` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-eaf8e6be-251a-460f-86aa-b1c1163cc68c` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-64409f28-ed53-4418-8e62-d75f47fa5895` |
| 4 | `POST /v1/conversations` | 201 | 52 | `qa-376e443b-3d93-4acf-a2fe-57ba7d843f2d` |
| 5 | `POST /v1/auth/token` | 200 | 13 | `qa-3b1bd404-96df-4639-aca8-59e4d2601780` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-fc6db8df-df22-4028-b8c7-b7f246d367c5` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 20 | `qa-8192a1cd-0011-4353-8bb8-fcd19580c680` |
| 8 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-3a0feb78-b939-4d2f-8854-ca6800ea5796` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-1615cdcb-1c55-4959-ab61-15c6d721d3e6` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-9de06d51-e281-4596-adf8-07ba16a8acad` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-7302abcf-c4f0-44c7-98a5-3f9b373c8aa5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-05a8f3ba-e65f-485e-b668-238cfa03445f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05a8f3ba-e65f-485e-b668-238cfa03445f
Content-Type: application/json

--- request body ---
{"handle":"qa-78801849bedb","displayName":"QA 78801849bedb","password":"****","region":"eu"}

--- response: 201 in 263 ms ---
Date: Thu, 31 Dec 2026 09:35:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-05a8f3ba-e65f-485e-b668-238cfa03445f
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
Location: /v1/accounts/qa-78801849bedb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8b78672a-907e-422b-8c24-e4c83a5a2728","handle":"qa-78801849bedb","displayName":"QA 78801849bedb","region":"eu","role":"user","createdAt":"2026-12-31T09:35:15.797901876Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-eaf8e6be-251a-460f-86aa-b1c1163cc68c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaf8e6be-251a-460f-86aa-b1c1163cc68c
Content-Type: application/json

--- request body ---
{"handle":"qa-1dacf3ce62e9","displayName":"QA 1dacf3ce62e9","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-eaf8e6be-251a-460f-86aa-b1c1163cc68c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-1dacf3ce62e9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f02097d8-7668-4fc6-8e2a-6c8751ffed95","handle":"qa-1dacf3ce62e9","displayName":"QA 1dacf3ce62e9","region":"eu","role":"user","createdAt":"2026-12-31T09:35:16.071817742Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-64409f28-ed53-4418-8e62-d75f47fa5895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64409f28-ed53-4418-8e62-d75f47fa5895
Content-Type: application/json

--- request body ---
{"handle":"qa-78801849bedb","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-64409f28-ed53-4418-8e62-d75f47fa5895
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b78672a-907e-422b-8c24-e4c83a5a2728"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-376e443b-3d93-4acf-a2fe-57ba7d843f2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-376e443b-3d93-4acf-a2fe-57ba7d843f2d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1dacf3ce62e9","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 52 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-376e443b-3d93-4acf-a2fe-57ba7d843f2d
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
Location: /v1/conversations/cnv_21f8f950-f182-4c2a-8606-88a3258dc88a
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_21f8f950-f182-4c2a-8606-88a3258dc88a","subject":"Lunch?","status":"open","region":"eu","participants":["qa-78801849bedb","qa-1dacf3ce62e9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:16.206466795Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-3b1bd404-96df-4639-aca8-59e4d2601780

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b1bd404-96df-4639-aca8-59e4d2601780
Content-Type: application/json

--- request body ---
{"handle":"qa-1dacf3ce62e9","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b1bd404-96df-4639-aca8-59e4d2601780
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f02097d8-7668-4fc6-8e2a-6c8751ffed95"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_21f8f950-f182-4c2a-8606-88a3258dc88a/messages
correlation: qa-fc6db8df-df22-4028-b8c7-b7f246d367c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc6db8df-df22-4028-b8c7-b7f246d367c5
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc6db8df-df22-4028-b8c7-b7f246d367c5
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
Content-Length: 203

{"id":"msg_06567135-51ae-44c7-8165-714cc9ee81bd","conversationId":"cnv_21f8f950-f182-4c2a-8606-88a3258dc88a","sender":"qa-1dacf3ce62e9","body":"Friday works","createdAt":"2026-12-31T09:35:16.291851462Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_21f8f950-f182-4c2a-8606-88a3258dc88a/messages
correlation: qa-8192a1cd-0011-4353-8bb8-fcd19580c680

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8192a1cd-0011-4353-8bb8-fcd19580c680
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8192a1cd-0011-4353-8bb8-fcd19580c680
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
Content-Length: 432

{"items":[{"id":"msg_4eb1d34a-c2d8-4754-a2d4-24f5d4af5574","conversationId":"cnv_21f8f950-f182-4c2a-8606-88a3258dc88a","sender":"qa-78801849bedb","body":"Free on Friday?","createdAt":"2026-12-31T09:35:16.206663443Z"},{"id":"msg_06567135-51ae-44c7-8165-714cc9ee81bd","conversationId":"cnv_21f8f950-f182-4c2a-8606-88a3258dc88a","sender":"qa-1dacf3ce62e9","body":"Friday works","createdAt":"2026-12-31T09:35:16.291851462Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a0feb78-b939-4d2f-8854-ca6800ea5796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a0feb78-b939-4d2f-8854-ca6800ea5796
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a0feb78-b939-4d2f-8854-ca6800ea5796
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
correlation: qa-1615cdcb-1c55-4959-ab61-15c6d721d3e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1615cdcb-1c55-4959-ab61-15c6d721d3e6
Content-Type: application/json

--- request body ---
{"handle":"qa-1dacf3ce62e9","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1615cdcb-1c55-4959-ab61-15c6d721d3e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1615cdcb-1c55-4959-ab61-15c6d721d3e6"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9de06d51-e281-4596-adf8-07ba16a8acad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9de06d51-e281-4596-adf8-07ba16a8acad
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9de06d51-e281-4596-adf8-07ba16a8acad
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-7302abcf-c4f0-44c7-98a5-3f9b373c8aa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7302abcf-c4f0-44c7-98a5-3f9b373c8aa5
Content-Type: application/json

--- request body ---
{"handle":"qa-78801849bedb","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7302abcf-c4f0-44c7-98a5-3f9b373c8aa5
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7302abcf-c4f0-44c7-98a5-3f9b373c8aa5"}
```
