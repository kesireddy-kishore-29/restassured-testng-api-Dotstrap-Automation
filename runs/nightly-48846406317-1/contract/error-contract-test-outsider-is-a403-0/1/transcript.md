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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-b2878085-4c97-42c2-bbed-46aa2144a6c5` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-da08604c-fb0c-4b0c-9987-6f28c9a488b7` |
| 3 | `POST /v1/accounts` | 201 | 23 | `qa-da400057-d745-4891-a444-c030304dd296` |
| 4 | `POST /v1/auth/token` | 200 | 49 | `qa-b89f6639-8f78-4dd3-a7af-a28a2c45f7d3` |
| 5 | `POST /v1/conversations` | 201 | 12 | `qa-c9736d68-3027-4c58-978b-ae77c096a261` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-e5ccb697-f17b-44ef-8507-653ba6dfcd9e` |
| 7 | `GET /v1/conversations/{id}` | 403 | 10 | `qa-ef909a30-ff8d-4f59-8481-d3a241c3ed83` |
| 8 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-098ad2ad-f0f7-4c19-98f4-f8de2d7b3d01` |
| 9 | `POST /v1/auth/token` | 401 | 24 | `qa-6578e687-f6cd-4dbe-9ee9-10cf3361eed7` |
| 10 | `POST /v1/auth/token` | 200 | 39 | `qa-f923102a-4993-4794-baf9-fbaea6dea8b4` |
| 11 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-f3ac8aaa-6b11-46ad-a465-f0acd26579a9` |
| 12 | `POST /v1/auth/token` | 401 | 56 | `qa-d3c4cca7-3db2-4b30-9da7-48fa192ba0c8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-bbd5205f-02c7-488c-b083-3266b9eb9ec2` |
| 14 | `POST /v1/auth/token` | 401 | 30 | `qa-f37bebda-bcdf-4aa1-9e6d-dc71bb4f9baa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b2878085-4c97-42c2-bbed-46aa2144a6c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2878085-4c97-42c2-bbed-46aa2144a6c5
Content-Type: application/json

--- request body ---
{"handle":"qa-b64382b98ec5","displayName":"QA b64382b98ec5","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2878085-4c97-42c2-bbed-46aa2144a6c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Location: /v1/accounts/qa-b64382b98ec5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7d40892-ab1c-4368-84e4-62f18ebbdf75","handle":"qa-b64382b98ec5","displayName":"QA b64382b98ec5","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.037224649Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-da08604c-fb0c-4b0c-9987-6f28c9a488b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da08604c-fb0c-4b0c-9987-6f28c9a488b7
Content-Type: application/json

--- request body ---
{"handle":"qa-3b8e47b932df","displayName":"QA 3b8e47b932df","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-da08604c-fb0c-4b0c-9987-6f28c9a488b7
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
Location: /v1/accounts/qa-3b8e47b932df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_641d240b-2abe-494e-b520-43363e26c5b1","handle":"qa-3b8e47b932df","displayName":"QA 3b8e47b932df","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.090558889Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-da400057-d745-4891-a444-c030304dd296

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da400057-d745-4891-a444-c030304dd296
Content-Type: application/json

--- request body ---
{"handle":"qa-45320d9e3cc5","displayName":"QA 45320d9e3cc5","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-da400057-d745-4891-a444-c030304dd296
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
Location: /v1/accounts/qa-45320d9e3cc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a91a3bfb-2e0f-4798-8891-8dcee4be0d95","handle":"qa-45320d9e3cc5","displayName":"QA 45320d9e3cc5","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.118345273Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b89f6639-8f78-4dd3-a7af-a28a2c45f7d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b89f6639-8f78-4dd3-a7af-a28a2c45f7d3
Content-Type: application/json

--- request body ---
{"handle":"qa-b64382b98ec5","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b89f6639-8f78-4dd3-a7af-a28a2c45f7d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7d40892-ab1c-4368-84e4-62f18ebbdf75"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c9736d68-3027-4c58-978b-ae77c096a261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9736d68-3027-4c58-978b-ae77c096a261
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3b8e47b932df","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9736d68-3027-4c58-978b-ae77c096a261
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
Location: /v1/conversations/cnv_6da3ae73-019d-48a6-955f-baf3f6ebb1b7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6da3ae73-019d-48a6-955f-baf3f6ebb1b7","subject":"Error contract","status":"open","region":"eu","participants":["qa-b64382b98ec5","qa-3b8e47b932df"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.229848308Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e5ccb697-f17b-44ef-8507-653ba6dfcd9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5ccb697-f17b-44ef-8507-653ba6dfcd9e
Content-Type: application/json

--- request body ---
{"handle":"qa-45320d9e3cc5","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5ccb697-f17b-44ef-8507-653ba6dfcd9e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a91a3bfb-2e0f-4798-8891-8dcee4be0d95"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_6da3ae73-019d-48a6-955f-baf3f6ebb1b7
correlation: qa-ef909a30-ff8d-4f59-8481-d3a241c3ed83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef909a30-ff8d-4f59-8481-d3a241c3ed83
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef909a30-ff8d-4f59-8481-d3a241c3ed83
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6da3ae73-019d-48a6-955f-baf3f6ebb1b7","correlationId":"qa-ef909a30-ff8d-4f59-8481-d3a241c3ed83"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-098ad2ad-f0f7-4c19-98f4-f8de2d7b3d01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-098ad2ad-f0f7-4c19-98f4-f8de2d7b3d01
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-098ad2ad-f0f7-4c19-98f4-f8de2d7b3d01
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
correlation: qa-6578e687-f6cd-4dbe-9ee9-10cf3361eed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6578e687-f6cd-4dbe-9ee9-10cf3361eed7
Content-Type: application/json

--- request body ---
{"handle":"qa-45320d9e3cc5","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6578e687-f6cd-4dbe-9ee9-10cf3361eed7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6578e687-f6cd-4dbe-9ee9-10cf3361eed7"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f923102a-4993-4794-baf9-fbaea6dea8b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f923102a-4993-4794-baf9-fbaea6dea8b4
Content-Type: application/json

--- request body ---
{"handle":"qa-3b8e47b932df","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f923102a-4993-4794-baf9-fbaea6dea8b4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_641d240b-2abe-494e-b520-43363e26c5b1"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3ac8aaa-6b11-46ad-a465-f0acd26579a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3ac8aaa-6b11-46ad-a465-f0acd26579a9
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3ac8aaa-6b11-46ad-a465-f0acd26579a9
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
correlation: qa-d3c4cca7-3db2-4b30-9da7-48fa192ba0c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3c4cca7-3db2-4b30-9da7-48fa192ba0c8
Content-Type: application/json

--- request body ---
{"handle":"qa-3b8e47b932df","password":"****"}

--- response: 401 in 56 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3c4cca7-3db2-4b30-9da7-48fa192ba0c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3c4cca7-3db2-4b30-9da7-48fa192ba0c8"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bbd5205f-02c7-488c-b083-3266b9eb9ec2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbd5205f-02c7-488c-b083-3266b9eb9ec2
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bbd5205f-02c7-488c-b083-3266b9eb9ec2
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
correlation: qa-f37bebda-bcdf-4aa1-9e6d-dc71bb4f9baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f37bebda-bcdf-4aa1-9e6d-dc71bb4f9baa
Content-Type: application/json

--- request body ---
{"handle":"qa-b64382b98ec5","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f37bebda-bcdf-4aa1-9e6d-dc71bb4f9baa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f37bebda-bcdf-4aa1-9e6d-dc71bb4f9baa"}
```
