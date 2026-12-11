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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-6fe576f1-a2c3-4ecb-ad71-b40e94034a5e` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-35fd422d-ed09-4f63-871f-a90ee7801f89` |
| 3 | `POST /v1/accounts` | 201 | 36 | `qa-9bca2e19-b858-4736-beac-b885580c998b` |
| 4 | `POST /v1/auth/token` | 200 | 11 | `qa-70d4c7f1-9327-446e-aec4-fcae6f6823ac` |
| 5 | `POST /v1/conversations` | 201 | 7 | `qa-0962dbfd-6234-443e-989d-75a0052f9cc8` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-36dc8d4f-4f4e-455b-b80f-f0cc61588664` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 16 | `qa-ed9835dc-4f26-49ac-838b-6788f8452f96` |
| 8 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-91027392-5366-42a3-804e-e2ea362506c8` |
| 9 | `POST /v1/auth/token` | 401 | 27 | `qa-d2e1755e-a435-4cc2-b193-169624c1c0e7` |
| 10 | `POST /v1/auth/token` | 200 | 62 | `qa-6a5ee12f-a68f-4223-bf92-98f2a62488a9` |
| 11 | `DELETE /v1/accounts/me` | 204 | 46 | `qa-2b7a7050-5a84-4f6e-afd5-bc3dde37bfad` |
| 12 | `POST /v1/auth/token` | 401 | 32 | `qa-db58a944-c8e3-4a34-b152-3dc991a25211` |
| 13 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-8c726d88-0332-4b78-9022-c1522c335260` |
| 14 | `POST /v1/auth/token` | 401 | 82 | `qa-98bc0365-4453-47ca-a562-f1e86acd0035` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6fe576f1-a2c3-4ecb-ad71-b40e94034a5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe576f1-a2c3-4ecb-ad71-b40e94034a5e
Content-Type: application/json

--- request body ---
{"handle":"qa-3acf7589e1b6","displayName":"QA 3acf7589e1b6","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fe576f1-a2c3-4ecb-ad71-b40e94034a5e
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
Location: /v1/accounts/qa-3acf7589e1b6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d65790f-12f8-499d-9f36-c2ce1fc1e787","handle":"qa-3acf7589e1b6","displayName":"QA 3acf7589e1b6","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.074460009Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-35fd422d-ed09-4f63-871f-a90ee7801f89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35fd422d-ed09-4f63-871f-a90ee7801f89
Content-Type: application/json

--- request body ---
{"handle":"qa-b7faeb331fcb","displayName":"QA b7faeb331fcb","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-35fd422d-ed09-4f63-871f-a90ee7801f89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-b7faeb331fcb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd17bc6c-9321-4681-b161-e94ec0a89207","handle":"qa-b7faeb331fcb","displayName":"QA b7faeb331fcb","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.140851182Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-9bca2e19-b858-4736-beac-b885580c998b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bca2e19-b858-4736-beac-b885580c998b
Content-Type: application/json

--- request body ---
{"handle":"qa-2186438442e2","displayName":"QA 2186438442e2","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bca2e19-b858-4736-beac-b885580c998b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Location: /v1/accounts/qa-2186438442e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c0dec313-980a-4443-aa80-e1df0d250c77","handle":"qa-2186438442e2","displayName":"QA 2186438442e2","region":"eu","role":"user","createdAt":"2026-12-04T03:19:53.194392258Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-70d4c7f1-9327-446e-aec4-fcae6f6823ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70d4c7f1-9327-446e-aec4-fcae6f6823ac
Content-Type: application/json

--- request body ---
{"handle":"qa-3acf7589e1b6","password":"****"}

--- response: 200 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-70d4c7f1-9327-446e-aec4-fcae6f6823ac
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d65790f-12f8-499d-9f36-c2ce1fc1e787"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-0962dbfd-6234-443e-989d-75a0052f9cc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0962dbfd-6234-443e-989d-75a0052f9cc8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b7faeb331fcb","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-0962dbfd-6234-443e-989d-75a0052f9cc8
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
Location: /v1/conversations/cnv_5c15d59e-ef87-47f7-8bb8-73c51c3bb3f2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5c15d59e-ef87-47f7-8bb8-73c51c3bb3f2","subject":"Error contract","status":"open","region":"eu","participants":["qa-3acf7589e1b6","qa-b7faeb331fcb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.235366869Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-36dc8d4f-4f4e-455b-b80f-f0cc61588664

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36dc8d4f-4f4e-455b-b80f-f0cc61588664
Content-Type: application/json

--- request body ---
{"handle":"qa-2186438442e2","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-36dc8d4f-4f4e-455b-b80f-f0cc61588664
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c0dec313-980a-4443-aa80-e1df0d250c77"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5c15d59e-ef87-47f7-8bb8-73c51c3bb3f2/messages
correlation: qa-ed9835dc-4f26-49ac-838b-6788f8452f96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed9835dc-4f26-49ac-838b-6788f8452f96
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed9835dc-4f26-49ac-838b-6788f8452f96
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_5c15d59e-ef87-47f7-8bb8-73c51c3bb3f2/messages","correlationId":"qa-ed9835dc-4f26-49ac-838b-6788f8452f96"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-91027392-5366-42a3-804e-e2ea362506c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91027392-5366-42a3-804e-e2ea362506c8
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-91027392-5366-42a3-804e-e2ea362506c8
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
correlation: qa-d2e1755e-a435-4cc2-b193-169624c1c0e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2e1755e-a435-4cc2-b193-169624c1c0e7
Content-Type: application/json

--- request body ---
{"handle":"qa-2186438442e2","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2e1755e-a435-4cc2-b193-169624c1c0e7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d2e1755e-a435-4cc2-b193-169624c1c0e7"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-6a5ee12f-a68f-4223-bf92-98f2a62488a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a5ee12f-a68f-4223-bf92-98f2a62488a9
Content-Type: application/json

--- request body ---
{"handle":"qa-b7faeb331fcb","password":"****"}

--- response: 200 in 62 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a5ee12f-a68f-4223-bf92-98f2a62488a9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd17bc6c-9321-4681-b161-e94ec0a89207"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b7a7050-5a84-4f6e-afd5-bc3dde37bfad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b7a7050-5a84-4f6e-afd5-bc3dde37bfad
Content-Type: application/json

--- response: 204 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b7a7050-5a84-4f6e-afd5-bc3dde37bfad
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
correlation: qa-db58a944-c8e3-4a34-b152-3dc991a25211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db58a944-c8e3-4a34-b152-3dc991a25211
Content-Type: application/json

--- request body ---
{"handle":"qa-b7faeb331fcb","password":"****"}

--- response: 401 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db58a944-c8e3-4a34-b152-3dc991a25211
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db58a944-c8e3-4a34-b152-3dc991a25211"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8c726d88-0332-4b78-9022-c1522c335260

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c726d88-0332-4b78-9022-c1522c335260
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8c726d88-0332-4b78-9022-c1522c335260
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
correlation: qa-98bc0365-4453-47ca-a562-f1e86acd0035

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98bc0365-4453-47ca-a562-f1e86acd0035
Content-Type: application/json

--- request body ---
{"handle":"qa-3acf7589e1b6","password":"****"}

--- response: 401 in 82 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-98bc0365-4453-47ca-a562-f1e86acd0035
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-98bc0365-4453-47ca-a562-f1e86acd0035"}
```
