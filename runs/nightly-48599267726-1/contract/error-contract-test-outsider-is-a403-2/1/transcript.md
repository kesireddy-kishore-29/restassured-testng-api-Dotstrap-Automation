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
| 1 | `POST /v1/accounts` | 201 | 92 | `qa-cfcc3a8a-c8bb-4cb9-b9d0-3febda9a349d` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-e54af041-11bd-4174-aafc-d7bcaa5582e3` |
| 3 | `POST /v1/accounts` | 201 | 51 | `qa-0092c764-177c-4597-9bbb-a11385f8aac2` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-b691a473-bafa-4bd5-92e4-a1198eaac445` |
| 5 | `POST /v1/conversations` | 201 | 29 | `qa-c5e10351-9de4-4b1f-9158-a917eccfd16e` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-4f3790c8-f514-4485-a75a-79c40cd25f96` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 34 | `qa-942c8b02-d4a9-481d-b9f5-3355ad453d2a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-bc3f19d1-9c19-4e89-9212-6fbaaea4d19e` |
| 9 | `POST /v1/auth/token` | 401 | 29 | `qa-7cdb2600-dbdc-431c-b010-2cb2edf7fb4a` |
| 10 | `POST /v1/auth/token` | 200 | 18 | `qa-b5b6173b-fd97-45f9-8bd0-f33f1aff5acb` |
| 11 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-608bb53f-969f-4805-82a0-7f853a1246f1` |
| 12 | `POST /v1/auth/token` | 401 | 48 | `qa-8dc1f222-2805-448d-a0b1-41a0d896c1e8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-63dad6f9-94b9-4fda-b612-7254433be671` |
| 14 | `POST /v1/auth/token` | 401 | 23 | `qa-25735122-a81d-40c5-b9ba-f8436c2f1d1d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cfcc3a8a-c8bb-4cb9-b9d0-3febda9a349d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfcc3a8a-c8bb-4cb9-b9d0-3febda9a349d
Content-Type: application/json

--- request body ---
{"handle":"qa-a441a069d10e","displayName":"QA a441a069d10e","password":"****","region":"eu"}

--- response: 201 in 92 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfcc3a8a-c8bb-4cb9-b9d0-3febda9a349d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-a441a069d10e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99368261-f42d-4a6a-a596-9e4d7f54b783","handle":"qa-a441a069d10e","displayName":"QA a441a069d10e","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.750990048Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e54af041-11bd-4174-aafc-d7bcaa5582e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e54af041-11bd-4174-aafc-d7bcaa5582e3
Content-Type: application/json

--- request body ---
{"handle":"qa-224e331aa8b7","displayName":"QA 224e331aa8b7","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e54af041-11bd-4174-aafc-d7bcaa5582e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Location: /v1/accounts/qa-224e331aa8b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3979fc73-c8fb-4423-a146-78d27352b6ef","handle":"qa-224e331aa8b7","displayName":"QA 224e331aa8b7","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.856777602Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-0092c764-177c-4597-9bbb-a11385f8aac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0092c764-177c-4597-9bbb-a11385f8aac2
Content-Type: application/json

--- request body ---
{"handle":"qa-e0da4f07d37b","displayName":"QA e0da4f07d37b","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0092c764-177c-4597-9bbb-a11385f8aac2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-e0da4f07d37b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2a7005ef-58b0-4c51-a60b-2d7f657a913c","handle":"qa-e0da4f07d37b","displayName":"QA e0da4f07d37b","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.948699317Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b691a473-bafa-4bd5-92e4-a1198eaac445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b691a473-bafa-4bd5-92e4-a1198eaac445
Content-Type: application/json

--- request body ---
{"handle":"qa-a441a069d10e","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b691a473-bafa-4bd5-92e4-a1198eaac445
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99368261-f42d-4a6a-a596-9e4d7f54b783"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c5e10351-9de4-4b1f-9158-a917eccfd16e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5e10351-9de4-4b1f-9158-a917eccfd16e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-224e331aa8b7","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5e10351-9de4-4b1f-9158-a917eccfd16e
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
Location: /v1/conversations/cnv_475ca6b5-2099-4371-a9f7-33a3e73255cd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_475ca6b5-2099-4371-a9f7-33a3e73255cd","subject":"Error contract","status":"open","region":"eu","participants":["qa-a441a069d10e","qa-224e331aa8b7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:20.044187227Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4f3790c8-f514-4485-a75a-79c40cd25f96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f3790c8-f514-4485-a75a-79c40cd25f96
Content-Type: application/json

--- request body ---
{"handle":"qa-e0da4f07d37b","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f3790c8-f514-4485-a75a-79c40cd25f96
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2a7005ef-58b0-4c51-a60b-2d7f657a913c"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_475ca6b5-2099-4371-a9f7-33a3e73255cd/messages
correlation: qa-942c8b02-d4a9-481d-b9f5-3355ad453d2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-942c8b02-d4a9-481d-b9f5-3355ad453d2a
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-942c8b02-d4a9-481d-b9f5-3355ad453d2a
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_475ca6b5-2099-4371-a9f7-33a3e73255cd/messages","correlationId":"qa-942c8b02-d4a9-481d-b9f5-3355ad453d2a"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc3f19d1-9c19-4e89-9212-6fbaaea4d19e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc3f19d1-9c19-4e89-9212-6fbaaea4d19e
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc3f19d1-9c19-4e89-9212-6fbaaea4d19e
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-7cdb2600-dbdc-431c-b010-2cb2edf7fb4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cdb2600-dbdc-431c-b010-2cb2edf7fb4a
Content-Type: application/json

--- request body ---
{"handle":"qa-e0da4f07d37b","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7cdb2600-dbdc-431c-b010-2cb2edf7fb4a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7cdb2600-dbdc-431c-b010-2cb2edf7fb4a"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b5b6173b-fd97-45f9-8bd0-f33f1aff5acb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5b6173b-fd97-45f9-8bd0-f33f1aff5acb
Content-Type: application/json

--- request body ---
{"handle":"qa-224e331aa8b7","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5b6173b-fd97-45f9-8bd0-f33f1aff5acb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979fc73-c8fb-4423-a146-78d27352b6ef"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-608bb53f-969f-4805-82a0-7f853a1246f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-608bb53f-969f-4805-82a0-7f853a1246f1
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-608bb53f-969f-4805-82a0-7f853a1246f1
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
correlation: qa-8dc1f222-2805-448d-a0b1-41a0d896c1e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dc1f222-2805-448d-a0b1-41a0d896c1e8
Content-Type: application/json

--- request body ---
{"handle":"qa-224e331aa8b7","password":"****"}

--- response: 401 in 48 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8dc1f222-2805-448d-a0b1-41a0d896c1e8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8dc1f222-2805-448d-a0b1-41a0d896c1e8"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-63dad6f9-94b9-4fda-b612-7254433be671

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63dad6f9-94b9-4fda-b612-7254433be671
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-63dad6f9-94b9-4fda-b612-7254433be671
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
correlation: qa-25735122-a81d-40c5-b9ba-f8436c2f1d1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25735122-a81d-40c5-b9ba-f8436c2f1d1d
Content-Type: application/json

--- request body ---
{"handle":"qa-a441a069d10e","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25735122-a81d-40c5-b9ba-f8436c2f1d1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25735122-a81d-40c5-b9ba-f8436c2f1d1d"}
```
