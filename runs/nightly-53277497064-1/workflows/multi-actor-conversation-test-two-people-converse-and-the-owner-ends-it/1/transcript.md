# Transcript: Two people exchange messages; an outsider is kept out; closing stops the thread

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiActorConversationTest#twoPeopleConverseAndTheOwnerEndsIt` |
| Features | FEAT-CONV-01, FEAT-CONV-02, FEAT-CONV-03, FEAT-AUTHZ-01, FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 33 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-e80a6292-cc79-4723-b8a1-ffe3949e3502` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-439679ae-71d8-41f6-af0f-27118940ac57` |
| 3 | `POST /v1/accounts` | 201 | 16 | `qa-bd2b53a1-b71d-4808-8b8d-d801b3e12c53` |
| 4 | `POST /v1/auth/token` | 200 | 12 | `qa-ed53ca1c-92b2-4e5c-a57b-f392e6337c63` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-229b5f6f-4e3c-426b-afc7-b1c2e5ebb646` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-10dfa844-9efb-43b1-a77f-f3c486752c9d` |
| 7 | `GET /v1/conversations` | 200 | 15 | `qa-3aacb6d9-fbef-4f46-a47d-13b66c732cf2` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 25 | `qa-c7db8b02-9625-453a-bd2e-28d8b65ccaa1` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 19 | `qa-a2ac8922-a85d-4e00-862f-a1b96fb240ac` |
| 10 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-bd1e8d6b-0c7f-4499-a651-e9b18cab5f09` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-f0b4c8ea-da0a-48ee-b918-a533c0e62665` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-5b9c90b4-637b-4f96-bd10-894c7dd3c107` |
| 13 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-1441fc34-1c5c-4211-96f1-266a5ef35dee` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 17 | `qa-8d491c7a-94cd-43ce-bb0b-8d97ff16fc01` |
| 15 | `GET /v1/credits/balance` | 200 | 8 | `qa-6065e194-012f-469c-b3df-283721fc514b` |
| 16 | `GET /v1/credits/balance` | 200 | 8 | `qa-2b6e1d8e-0842-4e5f-8695-7fdff6d778d9` |
| 17 | `POST /v1/auth/token` | 200 | 13 | `qa-c55aecde-e0f3-4d0c-b450-86dffe10eff7` |
| 18 | `GET /v1/conversations/{id}` | 403 | 8 | `qa-28b59777-d2ca-45e5-a761-507606a9e6f0` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 15 | `qa-75acaf52-78ba-4d90-ba19-5f5936673e38` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 13 | `qa-e230eb17-37e8-41f4-9580-3801b15d2748` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-e5853258-c3a3-490c-94f3-383bc4775a00` |
| 22 | `GET /v1/credits/balance` | 200 | 6 | `qa-fdbfde87-36c1-448a-ae8c-cde683a37963` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-3ed327da-3caa-4dfb-b973-ef1f3ab0348a` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-60c98cad-cfba-493c-87dc-6dba627dcec6` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-b6cb0678-e3ff-4961-acfa-2407da40bfc4` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 6 | `qa-14c074bc-bcf8-4960-80e7-d4d6fb1fd586` |
| 27 | `GET /v1/credits/balance` | 200 | 7 | `qa-4f4c1640-e671-49c9-92e5-9bae1a4d79f5` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-7ec92c3f-73c7-471d-a721-44e41bee895d` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-eb423e0d-80f7-4485-b197-d3239e038709` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-09c4034b-0973-4818-ba27-936498701e1c` |
| 31 | `POST /v1/auth/token` | 401 | 4 | `qa-d3982e21-5c0a-4876-a84b-186edaa35214` |
| 32 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-a7156793-d9a8-4732-a86d-be196299a436` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-6fc521b2-5df7-4a11-801c-0be860af6e93` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e80a6292-cc79-4723-b8a1-ffe3949e3502

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e80a6292-cc79-4723-b8a1-ffe3949e3502
Content-Type: application/json

--- request body ---
{"handle":"qa-9810d6d31633","displayName":"QA 9810d6d31633","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e80a6292-cc79-4723-b8a1-ffe3949e3502
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-9810d6d31633
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5bb00cf9-0eb4-4595-9cb6-9ea3a81e5fa9","handle":"qa-9810d6d31633","displayName":"QA 9810d6d31633","region":"eu","role":"user","createdAt":"2027-01-02T09:19:42.420128255Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-439679ae-71d8-41f6-af0f-27118940ac57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-439679ae-71d8-41f6-af0f-27118940ac57
Content-Type: application/json

--- request body ---
{"handle":"qa-3c101efadd6b","displayName":"QA 3c101efadd6b","password":"****","region":"us"}

--- response: 201 in 27 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-439679ae-71d8-41f6-af0f-27118940ac57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-3c101efadd6b
X-Served-Region: us
Content-Length: 181

{"id":"acc_5fda57df-2491-48e2-b875-3cd64f7da5de","handle":"qa-3c101efadd6b","displayName":"QA 3c101efadd6b","region":"us","role":"user","createdAt":"2027-01-02T09:19:42.469584434Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-bd2b53a1-b71d-4808-8b8d-d801b3e12c53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd2b53a1-b71d-4808-8b8d-d801b3e12c53
Content-Type: application/json

--- request body ---
{"handle":"qa-47ee2c217803","displayName":"QA 47ee2c217803","password":"****","region":"in"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd2b53a1-b71d-4808-8b8d-d801b3e12c53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-47ee2c217803
X-Served-Region: in
Content-Length: 181

{"id":"acc_6c7e0d8a-27f4-410e-81eb-952d07828e56","handle":"qa-47ee2c217803","displayName":"QA 47ee2c217803","region":"in","role":"user","createdAt":"2027-01-02T09:19:42.497796627Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ed53ca1c-92b2-4e5c-a57b-f392e6337c63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed53ca1c-92b2-4e5c-a57b-f392e6337c63
Content-Type: application/json

--- request body ---
{"handle":"qa-9810d6d31633","password":"****"}

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed53ca1c-92b2-4e5c-a57b-f392e6337c63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5bb00cf9-0eb4-4595-9cb6-9ea3a81e5fa9"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-229b5f6f-4e3c-426b-afc7-b1c2e5ebb646

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-229b5f6f-4e3c-426b-afc7-b1c2e5ebb646
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3c101efadd6b","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-229b5f6f-4e3c-426b-afc7-b1c2e5ebb646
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
Location: /v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8
X-Data-Region: us
Content-Length: 238

{"id":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","subject":"Project kickoff","status":"open","region":"us","participants":["qa-9810d6d31633","qa-3c101efadd6b"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:42.543186230Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-10dfa844-9efb-43b1-a77f-f3c486752c9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10dfa844-9efb-43b1-a77f-f3c486752c9d
Content-Type: application/json

--- request body ---
{"handle":"qa-3c101efadd6b","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-10dfa844-9efb-43b1-a77f-f3c486752c9d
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5fda57df-2491-48e2-b875-3cd64f7da5de"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-3aacb6d9-fbef-4f46-a47d-13b66c732cf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aacb6d9-fbef-4f46-a47d-13b66c732cf2
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3aacb6d9-fbef-4f46-a47d-13b66c732cf2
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
Content-Length: 260

{"items":[{"id":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","subject":"Project kickoff","status":"open","region":"us","participants":["qa-9810d6d31633","qa-3c101efadd6b"],"messageCount":1,"unreadCount":1,"createdAt":"2027-01-02T09:19:42.543186230Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages
correlation: qa-c7db8b02-9625-453a-bd2e-28d8b65ccaa1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7db8b02-9625-453a-bd2e-28d8b65ccaa1
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7db8b02-9625-453a-bd2e-28d8b65ccaa1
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
Content-Length: 234

{"items":[{"id":"msg_da3d7e94-a166-4835-93cb-743e75ff939c","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-9810d6d31633","body":"Hi Ben, got a minute?","createdAt":"2027-01-02T09:19:42.543208133Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/read
correlation: qa-a2ac8922-a85d-4e00-862f-a1b96fb240ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2ac8922-a85d-4e00-862f-a1b96fb240ac
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2ac8922-a85d-4e00-862f-a1b96fb240ac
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
Content-Length: 77

{"conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8
correlation: qa-bd1e8d6b-0c7f-4499-a651-e9b18cab5f09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd1e8d6b-0c7f-4499-a651-e9b18cab5f09
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd1e8d6b-0c7f-4499-a651-e9b18cab5f09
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","subject":"Project kickoff","status":"open","region":"us","participants":["qa-9810d6d31633","qa-3c101efadd6b"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:42.543186230Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages
correlation: qa-f0b4c8ea-da0a-48ee-b918-a533c0e62665

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0b4c8ea-da0a-48ee-b918-a533c0e62665
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0b4c8ea-da0a-48ee-b918-a533c0e62665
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
X-Served-Region: us
Content-Length: 206

{"id":"msg_84a79ef5-c0f0-4c90-9a0d-12da5d21e31f","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-3c101efadd6b","body":"Sure, now works","createdAt":"2027-01-02T09:19:42.731477768Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages
correlation: qa-5b9c90b4-637b-4f96-bd10-894c7dd3c107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b9c90b4-637b-4f96-bd10-894c7dd3c107
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b9c90b4-637b-4f96-bd10-894c7dd3c107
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
X-Served-Region: us
Content-Length: 202

{"id":"msg_464a377d-573d-44a5-8032-b8aefb9452b8","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-3c101efadd6b","body":"Calling you","createdAt":"2027-01-02T09:19:42.749633460Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8
correlation: qa-1441fc34-1c5c-4211-96f1-266a5ef35dee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1441fc34-1c5c-4211-96f1-266a5ef35dee
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1441fc34-1c5c-4211-96f1-266a5ef35dee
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","subject":"Project kickoff","status":"open","region":"us","participants":["qa-9810d6d31633","qa-3c101efadd6b"],"messageCount":3,"unreadCount":2,"createdAt":"2027-01-02T09:19:42.543186230Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages
correlation: qa-8d491c7a-94cd-43ce-bb0b-8d97ff16fc01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d491c7a-94cd-43ce-bb0b-8d97ff16fc01
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d491c7a-94cd-43ce-bb0b-8d97ff16fc01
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
Content-Length: 644

{"items":[{"id":"msg_da3d7e94-a166-4835-93cb-743e75ff939c","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-9810d6d31633","body":"Hi Ben, got a minute?","createdAt":"2027-01-02T09:19:42.543208133Z"},{"id":"msg_84a79ef5-c0f0-4c90-9a0d-12da5d21e31f","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-3c101efadd6b","body":"Sure, now works","createdAt":"2027-01-02T09:19:42.731477768Z"},{"id":"msg_464a377d-573d-44a5-8032-b8aefb9452b8","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-3c101efadd6b","body":"Calling you","createdAt":"2027-01-02T09:19:42.749633460Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-6065e194-012f-469c-b3df-283721fc514b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6065e194-012f-469c-b3df-283721fc514b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-6065e194-012f-469c-b3df-283721fc514b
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
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_5bb00cf9-0eb4-4595-9cb6-9ea3a81e5fa9"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-2b6e1d8e-0842-4e5f-8695-7fdff6d778d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b6e1d8e-0842-4e5f-8695-7fdff6d778d9
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b6e1d8e-0842-4e5f-8695-7fdff6d778d9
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
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_5fda57df-2491-48e2-b875-3cd64f7da5de"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-c55aecde-e0f3-4d0c-b450-86dffe10eff7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c55aecde-e0f3-4d0c-b450-86dffe10eff7
Content-Type: application/json

--- request body ---
{"handle":"qa-47ee2c217803","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c55aecde-e0f3-4d0c-b450-86dffe10eff7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c7e0d8a-27f4-410e-81eb-952d07828e56"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8
correlation: qa-28b59777-d2ca-45e5-a761-507606a9e6f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28b59777-d2ca-45e5-a761-507606a9e6f0
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28b59777-d2ca-45e5-a761-507606a9e6f0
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
X-Served-Region: in
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","correlationId":"qa-28b59777-d2ca-45e5-a761-507606a9e6f0"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages
correlation: qa-75acaf52-78ba-4d90-ba19-5f5936673e38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75acaf52-78ba-4d90-ba19-5f5936673e38
Content-Type: application/json

--- response: 403 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75acaf52-78ba-4d90-ba19-5f5936673e38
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages","correlationId":"qa-75acaf52-78ba-4d90-ba19-5f5936673e38"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages
correlation: qa-e230eb17-37e8-41f4-9580-3801b15d2748

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e230eb17-37e8-41f4-9580-3801b15d2748
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e230eb17-37e8-41f4-9580-3801b15d2748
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages","correlationId":"qa-e230eb17-37e8-41f4-9580-3801b15d2748"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-e5853258-c3a3-490c-94f3-383bc4775a00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5853258-c3a3-490c-94f3-383bc4775a00
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5853258-c3a3-490c-94f3-383bc4775a00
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
X-Served-Region: in
Content-Length: 22

{"items":[],"total":0}
```

## 22. GET /v1/credits/balance

```text
#22 GET http://localhost:7070/v1/credits/balance
correlation: qa-fdbfde87-36c1-448a-ae8c-cde683a37963

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdbfde87-36c1-448a-ae8c-cde683a37963
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdbfde87-36c1-448a-ae8c-cde683a37963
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
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_6c7e0d8a-27f4-410e-81eb-952d07828e56"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/close
correlation: qa-3ed327da-3caa-4dfb-b973-ef1f3ab0348a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ed327da-3caa-4dfb-b973-ef1f3ab0348a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ed327da-3caa-4dfb-b973-ef1f3ab0348a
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
Content-Length: 284

{"id":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-9810d6d31633","qa-3c101efadd6b"],"messageCount":3,"unreadCount":2,"createdAt":"2027-01-02T09:19:42.543186230Z","closedAt":"2027-01-02T09:19:43.112187531Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/close
correlation: qa-60c98cad-cfba-493c-87dc-6dba627dcec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60c98cad-cfba-493c-87dc-6dba627dcec6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-60c98cad-cfba-493c-87dc-6dba627dcec6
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
Content-Length: 284

{"id":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-9810d6d31633","qa-3c101efadd6b"],"messageCount":3,"unreadCount":2,"createdAt":"2027-01-02T09:19:42.543186230Z","closedAt":"2027-01-02T09:19:43.112187531Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages
correlation: qa-b6cb0678-e3ff-4961-acfa-2407da40bfc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6cb0678-e3ff-4961-acfa-2407da40bfc4
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6cb0678-e3ff-4961-acfa-2407da40bfc4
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
X-Served-Region: us
Content-Length: 644

{"items":[{"id":"msg_da3d7e94-a166-4835-93cb-743e75ff939c","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-9810d6d31633","body":"Hi Ben, got a minute?","createdAt":"2027-01-02T09:19:42.543208133Z"},{"id":"msg_84a79ef5-c0f0-4c90-9a0d-12da5d21e31f","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-3c101efadd6b","body":"Sure, now works","createdAt":"2027-01-02T09:19:42.731477768Z"},{"id":"msg_464a377d-573d-44a5-8032-b8aefb9452b8","conversationId":"cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8","sender":"qa-3c101efadd6b","body":"Calling you","createdAt":"2027-01-02T09:19:42.749633460Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages
correlation: qa-14c074bc-bcf8-4960-80e7-d4d6fb1fd586

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14c074bc-bcf8-4960-80e7-d4d6fb1fd586
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14c074bc-bcf8-4960-80e7-d4d6fb1fd586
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
X-Served-Region: us
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_f7518d37-3179-4f3f-90e7-8066f2616cd8/messages","correlationId":"qa-14c074bc-bcf8-4960-80e7-d4d6fb1fd586"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-4f4c1640-e671-49c9-92e5-9bae1a4d79f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f4c1640-e671-49c9-92e5-9bae1a4d79f5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f4c1640-e671-49c9-92e5-9bae1a4d79f5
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
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_5fda57df-2491-48e2-b875-3cd64f7da5de"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ec92c3f-73c7-471d-a721-44e41bee895d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ec92c3f-73c7-471d-a721-44e41bee895d
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ec92c3f-73c7-471d-a721-44e41bee895d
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
X-Served-Region: in
```

## 29. POST /v1/auth/token

```text
#29 POST http://localhost:7070/v1/auth/token
correlation: qa-eb423e0d-80f7-4485-b197-d3239e038709

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb423e0d-80f7-4485-b197-d3239e038709
Content-Type: application/json

--- request body ---
{"handle":"qa-47ee2c217803","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb423e0d-80f7-4485-b197-d3239e038709
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb423e0d-80f7-4485-b197-d3239e038709"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09c4034b-0973-4818-ba27-936498701e1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09c4034b-0973-4818-ba27-936498701e1c
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09c4034b-0973-4818-ba27-936498701e1c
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
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-d3982e21-5c0a-4876-a84b-186edaa35214

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3982e21-5c0a-4876-a84b-186edaa35214
Content-Type: application/json

--- request body ---
{"handle":"qa-3c101efadd6b","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3982e21-5c0a-4876-a84b-186edaa35214
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3982e21-5c0a-4876-a84b-186edaa35214"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a7156793-d9a8-4732-a86d-be196299a436

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7156793-d9a8-4732-a86d-be196299a436
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a7156793-d9a8-4732-a86d-be196299a436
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
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-6fc521b2-5df7-4a11-801c-0be860af6e93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fc521b2-5df7-4a11-801c-0be860af6e93
Content-Type: application/json

--- request body ---
{"handle":"qa-9810d6d31633","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6fc521b2-5df7-4a11-801c-0be860af6e93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6fc521b2-5df7-4a11-801c-0be860af6e93"}
```
