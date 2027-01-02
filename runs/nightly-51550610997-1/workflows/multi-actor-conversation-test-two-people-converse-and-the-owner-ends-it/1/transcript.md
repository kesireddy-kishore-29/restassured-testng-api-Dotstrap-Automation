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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-23103051-c27e-4767-b29b-d9cfdad5217d` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-64af9534-7665-4d7f-af76-98880c38dea7` |
| 3 | `POST /v1/accounts` | 201 | 18 | `qa-5877f73d-e8a1-4ad5-b2b2-d44caad95107` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-b40bebb8-f86e-4c24-a34d-e6869de2a24d` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-c13c0879-731b-45a8-a49a-7e4e4bfdebf8` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-4dc34f87-053e-4481-bd9c-86ebc9eb2bc9` |
| 7 | `GET /v1/conversations` | 200 | 21 | `qa-82e8dc2f-0990-431b-b39c-73a76ff2c99e` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 16 | `qa-686ea0f7-c485-4aa1-a97f-958be21ca32c` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 15 | `qa-5aa65363-2c7e-4993-89e1-ba87a9606c2b` |
| 10 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-d04b4c0a-9c49-43bd-a4ca-23ef133ef830` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-7369c325-9b15-4111-b81c-f17fb607d58b` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-9ff11b4a-9841-4579-a741-010669212d62` |
| 13 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-f602b2d2-6e62-4d7e-a0bc-f9c7339fe5e1` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-356fbff4-b2be-40d6-a771-803da0518667` |
| 15 | `GET /v1/credits/balance` | 200 | 6 | `qa-21729b94-31fc-45e8-b8d8-751fbda5d241` |
| 16 | `GET /v1/credits/balance` | 200 | 5 | `qa-c27b32c5-1981-4a57-a340-61fca1858197` |
| 17 | `POST /v1/auth/token` | 200 | 10 | `qa-41682503-3c16-4bb8-b5cb-f9123d3d8855` |
| 18 | `GET /v1/conversations/{id}` | 403 | 9 | `qa-0b49aed3-7c91-486f-9fca-3113a0a9de41` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 20 | `qa-77123609-a7a2-4854-80ce-10da508cecd5` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-2c6ab8a8-aba5-49e2-a2a3-1baf97cb73cb` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-4bfdc46f-fde5-4aa0-8219-d604be3a3acf` |
| 22 | `GET /v1/credits/balance` | 200 | 5 | `qa-85b56a9b-2446-4262-826c-753e418d0a67` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-cba60ed4-9c50-443f-86b1-5ebf9f02e1ae` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-986e2e18-2698-4edd-9198-faa48b4f49e7` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-6f3d8c9c-cb3c-4814-899b-8a4a5b2be3e2` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-1e397314-be12-40da-a035-bb334f7d8cec` |
| 27 | `GET /v1/credits/balance` | 200 | 7 | `qa-6b6c866f-85b1-4493-a138-f514730f6123` |
| 28 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-42a6b854-5f7b-42a6-a339-228244b2a694` |
| 29 | `POST /v1/auth/token` | 401 | 6 | `qa-bac684c5-94a6-4204-bacd-bd9ada680ca1` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-cde1c464-cf58-492c-bcf0-b3d8bfdd1a1b` |
| 31 | `POST /v1/auth/token` | 401 | 4 | `qa-ed31077d-3aa9-45a7-9b17-8c150b0bda4b` |
| 32 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3bc5cffd-8174-4d23-a409-e40f4057f9e2` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-c123d714-ab54-48be-b41d-2a7445bb1b58` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-23103051-c27e-4767-b29b-d9cfdad5217d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23103051-c27e-4767-b29b-d9cfdad5217d
Content-Type: application/json

--- request body ---
{"handle":"qa-7683daed9893","displayName":"QA 7683daed9893","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-23103051-c27e-4767-b29b-d9cfdad5217d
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
Location: /v1/accounts/qa-7683daed9893
X-Served-Region: eu
Content-Length: 181

{"id":"acc_84327e5f-3cd9-4e3b-9282-eca860eb7205","handle":"qa-7683daed9893","displayName":"QA 7683daed9893","region":"eu","role":"user","createdAt":"2026-12-24T08:59:14.763532343Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-64af9534-7665-4d7f-af76-98880c38dea7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64af9534-7665-4d7f-af76-98880c38dea7
Content-Type: application/json

--- request body ---
{"handle":"qa-4cbea40a046b","displayName":"QA 4cbea40a046b","password":"****","region":"us"}

--- response: 201 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-64af9534-7665-4d7f-af76-98880c38dea7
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
Location: /v1/accounts/qa-4cbea40a046b
X-Served-Region: us
Content-Length: 181

{"id":"acc_a2d27c32-604a-4b46-8d93-7a29ab91a4c0","handle":"qa-4cbea40a046b","displayName":"QA 4cbea40a046b","region":"us","role":"user","createdAt":"2026-12-24T08:59:14.794540192Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-5877f73d-e8a1-4ad5-b2b2-d44caad95107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5877f73d-e8a1-4ad5-b2b2-d44caad95107
Content-Type: application/json

--- request body ---
{"handle":"qa-54fea02f4146","displayName":"QA 54fea02f4146","password":"****","region":"in"}

--- response: 201 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-5877f73d-e8a1-4ad5-b2b2-d44caad95107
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
Location: /v1/accounts/qa-54fea02f4146
X-Served-Region: in
Content-Length: 181

{"id":"acc_d4d0d31a-d496-48fa-8cbc-a5a5be3ab127","handle":"qa-54fea02f4146","displayName":"QA 54fea02f4146","region":"in","role":"user","createdAt":"2026-12-24T08:59:14.822917085Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b40bebb8-f86e-4c24-a34d-e6869de2a24d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b40bebb8-f86e-4c24-a34d-e6869de2a24d
Content-Type: application/json

--- request body ---
{"handle":"qa-7683daed9893","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b40bebb8-f86e-4c24-a34d-e6869de2a24d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_84327e5f-3cd9-4e3b-9282-eca860eb7205"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c13c0879-731b-45a8-a49a-7e4e4bfdebf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c13c0879-731b-45a8-a49a-7e4e4bfdebf8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4cbea40a046b","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c13c0879-731b-45a8-a49a-7e4e4bfdebf8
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
Location: /v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b
X-Data-Region: us
Content-Length: 238

{"id":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7683daed9893","qa-4cbea40a046b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:14.872883365Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4dc34f87-053e-4481-bd9c-86ebc9eb2bc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dc34f87-053e-4481-bd9c-86ebc9eb2bc9
Content-Type: application/json

--- request body ---
{"handle":"qa-4cbea40a046b","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dc34f87-053e-4481-bd9c-86ebc9eb2bc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2d27c32-604a-4b46-8d93-7a29ab91a4c0"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-82e8dc2f-0990-431b-b39c-73a76ff2c99e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82e8dc2f-0990-431b-b39c-73a76ff2c99e
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-82e8dc2f-0990-431b-b39c-73a76ff2c99e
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

{"items":[{"id":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7683daed9893","qa-4cbea40a046b"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-24T08:59:14.872883365Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages
correlation: qa-686ea0f7-c485-4aa1-a97f-958be21ca32c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-686ea0f7-c485-4aa1-a97f-958be21ca32c
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-686ea0f7-c485-4aa1-a97f-958be21ca32c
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

{"items":[{"id":"msg_dc0adb28-6079-48fa-8890-b2a3068ab259","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-7683daed9893","body":"Hi Ben, got a minute?","createdAt":"2026-12-24T08:59:14.872916887Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/read
correlation: qa-5aa65363-2c7e-4993-89e1-ba87a9606c2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5aa65363-2c7e-4993-89e1-ba87a9606c2b
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5aa65363-2c7e-4993-89e1-ba87a9606c2b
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

{"conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b
correlation: qa-d04b4c0a-9c49-43bd-a4ca-23ef133ef830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d04b4c0a-9c49-43bd-a4ca-23ef133ef830
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d04b4c0a-9c49-43bd-a4ca-23ef133ef830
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

{"id":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7683daed9893","qa-4cbea40a046b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:14.872883365Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages
correlation: qa-7369c325-9b15-4111-b81c-f17fb607d58b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7369c325-9b15-4111-b81c-f17fb607d58b
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7369c325-9b15-4111-b81c-f17fb607d58b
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

{"id":"msg_0492eca7-20e5-4963-9c52-c096e4441817","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-4cbea40a046b","body":"Sure, now works","createdAt":"2026-12-24T08:59:15.083815898Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages
correlation: qa-9ff11b4a-9841-4579-a741-010669212d62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ff11b4a-9841-4579-a741-010669212d62
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ff11b4a-9841-4579-a741-010669212d62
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

{"id":"msg_3001308b-4a88-479f-8fda-85588376b720","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-4cbea40a046b","body":"Calling you","createdAt":"2026-12-24T08:59:15.115254487Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b
correlation: qa-f602b2d2-6e62-4d7e-a0bc-f9c7339fe5e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f602b2d2-6e62-4d7e-a0bc-f9c7339fe5e1
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f602b2d2-6e62-4d7e-a0bc-f9c7339fe5e1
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

{"id":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7683daed9893","qa-4cbea40a046b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-24T08:59:14.872883365Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages
correlation: qa-356fbff4-b2be-40d6-a771-803da0518667

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-356fbff4-b2be-40d6-a771-803da0518667
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-356fbff4-b2be-40d6-a771-803da0518667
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

{"items":[{"id":"msg_dc0adb28-6079-48fa-8890-b2a3068ab259","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-7683daed9893","body":"Hi Ben, got a minute?","createdAt":"2026-12-24T08:59:14.872916887Z"},{"id":"msg_0492eca7-20e5-4963-9c52-c096e4441817","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-4cbea40a046b","body":"Sure, now works","createdAt":"2026-12-24T08:59:15.083815898Z"},{"id":"msg_3001308b-4a88-479f-8fda-85588376b720","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-4cbea40a046b","body":"Calling you","createdAt":"2026-12-24T08:59:15.115254487Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-21729b94-31fc-45e8-b8d8-751fbda5d241

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21729b94-31fc-45e8-b8d8-751fbda5d241
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-21729b94-31fc-45e8-b8d8-751fbda5d241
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

{"balance":4,"currency":"credits","accountId":"acc_84327e5f-3cd9-4e3b-9282-eca860eb7205"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-c27b32c5-1981-4a57-a340-61fca1858197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c27b32c5-1981-4a57-a340-61fca1858197
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c27b32c5-1981-4a57-a340-61fca1858197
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

{"balance":3,"currency":"credits","accountId":"acc_a2d27c32-604a-4b46-8d93-7a29ab91a4c0"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-41682503-3c16-4bb8-b5cb-f9123d3d8855

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41682503-3c16-4bb8-b5cb-f9123d3d8855
Content-Type: application/json

--- request body ---
{"handle":"qa-54fea02f4146","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-41682503-3c16-4bb8-b5cb-f9123d3d8855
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d4d0d31a-d496-48fa-8cbc-a5a5be3ab127"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b
correlation: qa-0b49aed3-7c91-486f-9fca-3113a0a9de41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b49aed3-7c91-486f-9fca-3113a0a9de41
Content-Type: application/json

--- response: 403 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b49aed3-7c91-486f-9fca-3113a0a9de41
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","correlationId":"qa-0b49aed3-7c91-486f-9fca-3113a0a9de41"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages
correlation: qa-77123609-a7a2-4854-80ce-10da508cecd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77123609-a7a2-4854-80ce-10da508cecd5
Content-Type: application/json

--- response: 403 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77123609-a7a2-4854-80ce-10da508cecd5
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages","correlationId":"qa-77123609-a7a2-4854-80ce-10da508cecd5"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages
correlation: qa-2c6ab8a8-aba5-49e2-a2a3-1baf97cb73cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c6ab8a8-aba5-49e2-a2a3-1baf97cb73cb
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c6ab8a8-aba5-49e2-a2a3-1baf97cb73cb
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages","correlationId":"qa-2c6ab8a8-aba5-49e2-a2a3-1baf97cb73cb"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-4bfdc46f-fde5-4aa0-8219-d604be3a3acf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bfdc46f-fde5-4aa0-8219-d604be3a3acf
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bfdc46f-fde5-4aa0-8219-d604be3a3acf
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
correlation: qa-85b56a9b-2446-4262-826c-753e418d0a67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85b56a9b-2446-4262-826c-753e418d0a67
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-85b56a9b-2446-4262-826c-753e418d0a67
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

{"balance":5,"currency":"credits","accountId":"acc_d4d0d31a-d496-48fa-8cbc-a5a5be3ab127"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/close
correlation: qa-cba60ed4-9c50-443f-86b1-5ebf9f02e1ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cba60ed4-9c50-443f-86b1-5ebf9f02e1ae
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-cba60ed4-9c50-443f-86b1-5ebf9f02e1ae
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

{"id":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-7683daed9893","qa-4cbea40a046b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-24T08:59:14.872883365Z","closedAt":"2026-12-24T08:59:15.664508729Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/close
correlation: qa-986e2e18-2698-4edd-9198-faa48b4f49e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-986e2e18-2698-4edd-9198-faa48b4f49e7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-986e2e18-2698-4edd-9198-faa48b4f49e7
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

{"id":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-7683daed9893","qa-4cbea40a046b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-24T08:59:14.872883365Z","closedAt":"2026-12-24T08:59:15.664508729Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages
correlation: qa-6f3d8c9c-cb3c-4814-899b-8a4a5b2be3e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f3d8c9c-cb3c-4814-899b-8a4a5b2be3e2
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f3d8c9c-cb3c-4814-899b-8a4a5b2be3e2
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

{"items":[{"id":"msg_dc0adb28-6079-48fa-8890-b2a3068ab259","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-7683daed9893","body":"Hi Ben, got a minute?","createdAt":"2026-12-24T08:59:14.872916887Z"},{"id":"msg_0492eca7-20e5-4963-9c52-c096e4441817","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-4cbea40a046b","body":"Sure, now works","createdAt":"2026-12-24T08:59:15.083815898Z"},{"id":"msg_3001308b-4a88-479f-8fda-85588376b720","conversationId":"cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b","sender":"qa-4cbea40a046b","body":"Calling you","createdAt":"2026-12-24T08:59:15.115254487Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages
correlation: qa-1e397314-be12-40da-a035-bb334f7d8cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e397314-be12-40da-a035-bb334f7d8cec
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e397314-be12-40da-a035-bb334f7d8cec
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_ba5c7d80-c8d0-4ec2-a2b0-a4f707a4353b/messages","correlationId":"qa-1e397314-be12-40da-a035-bb334f7d8cec"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-6b6c866f-85b1-4493-a138-f514730f6123

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b6c866f-85b1-4493-a138-f514730f6123
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b6c866f-85b1-4493-a138-f514730f6123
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

{"balance":3,"currency":"credits","accountId":"acc_a2d27c32-604a-4b46-8d93-7a29ab91a4c0"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42a6b854-5f7b-42a6-a339-228244b2a694

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42a6b854-5f7b-42a6-a339-228244b2a694
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42a6b854-5f7b-42a6-a339-228244b2a694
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
correlation: qa-bac684c5-94a6-4204-bacd-bd9ada680ca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bac684c5-94a6-4204-bacd-bd9ada680ca1
Content-Type: application/json

--- request body ---
{"handle":"qa-54fea02f4146","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bac684c5-94a6-4204-bacd-bd9ada680ca1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bac684c5-94a6-4204-bacd-bd9ada680ca1"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cde1c464-cf58-492c-bcf0-b3d8bfdd1a1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cde1c464-cf58-492c-bcf0-b3d8bfdd1a1b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cde1c464-cf58-492c-bcf0-b3d8bfdd1a1b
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
correlation: qa-ed31077d-3aa9-45a7-9b17-8c150b0bda4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed31077d-3aa9-45a7-9b17-8c150b0bda4b
Content-Type: application/json

--- request body ---
{"handle":"qa-4cbea40a046b","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed31077d-3aa9-45a7-9b17-8c150b0bda4b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed31077d-3aa9-45a7-9b17-8c150b0bda4b"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3bc5cffd-8174-4d23-a409-e40f4057f9e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bc5cffd-8174-4d23-a409-e40f4057f9e2
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3bc5cffd-8174-4d23-a409-e40f4057f9e2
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
correlation: qa-c123d714-ab54-48be-b41d-2a7445bb1b58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c123d714-ab54-48be-b41d-2a7445bb1b58
Content-Type: application/json

--- request body ---
{"handle":"qa-7683daed9893","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c123d714-ab54-48be-b41d-2a7445bb1b58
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c123d714-ab54-48be-b41d-2a7445bb1b58"}
```
