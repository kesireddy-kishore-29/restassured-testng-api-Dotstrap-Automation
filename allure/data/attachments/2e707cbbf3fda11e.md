# Transcript: A closed conversation refuses new messages with 409

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#closedConversationRefusesMessages` |
| Features | FEAT-CONV-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 363 | `qa-184afd07-1bd2-4934-8ca1-9e894610c912` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-eba61c3f-863f-4544-b725-1ac5c98c98dc` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-db7e9499-5f3a-4fd1-bd0f-6bd79dc79860` |
| 4 | `POST /v1/conversations` | 201 | 49 | `qa-de4d974d-6eb8-4e83-9be8-612d7b491a42` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 50 | `qa-bc7d881a-44ed-4ec2-808b-7629b6d5fb62` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-d906fd73-0796-41a6-b5f6-60a33a7c2849` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 13 | `qa-ac8b69da-d4d1-419c-87bc-346dcffcc03d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-1ea65aa6-d2c6-41bd-ae46-4df1519ab484` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-8e88c68d-d51f-431e-91aa-e782e6612218` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-80216e6a-98e0-4b2e-b53a-eed569133f74` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-4d1e9d79-3c53-4e7b-9eb3-b50295679aa1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-184afd07-1bd2-4934-8ca1-9e894610c912

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-184afd07-1bd2-4934-8ca1-9e894610c912
Content-Type: application/json

--- request body ---
{"handle":"qa-288b46a1be9d","displayName":"QA 288b46a1be9d","password":"****","region":"eu"}

--- response: 201 in 363 ms ---
Date: Sat, 02 Jan 2027 09:19:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-184afd07-1bd2-4934-8ca1-9e894610c912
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
Location: /v1/accounts/qa-288b46a1be9d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_846d7516-abfd-4bc5-b3f7-9455a3e2e9e9","handle":"qa-288b46a1be9d","displayName":"QA 288b46a1be9d","region":"eu","role":"user","createdAt":"2027-01-02T09:19:30.834289664Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-eba61c3f-863f-4544-b725-1ac5c98c98dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eba61c3f-863f-4544-b725-1ac5c98c98dc
Content-Type: application/json

--- request body ---
{"handle":"qa-a59eca0e69f2","displayName":"QA a59eca0e69f2","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-eba61c3f-863f-4544-b725-1ac5c98c98dc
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
Location: /v1/accounts/qa-a59eca0e69f2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19cc0be3-de29-4295-8c11-5681b9d747e7","handle":"qa-a59eca0e69f2","displayName":"QA a59eca0e69f2","region":"eu","role":"user","createdAt":"2027-01-02T09:19:31.139402538Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-db7e9499-5f3a-4fd1-bd0f-6bd79dc79860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db7e9499-5f3a-4fd1-bd0f-6bd79dc79860
Content-Type: application/json

--- request body ---
{"handle":"qa-288b46a1be9d","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-db7e9499-5f3a-4fd1-bd0f-6bd79dc79860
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_846d7516-abfd-4bc5-b3f7-9455a3e2e9e9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-de4d974d-6eb8-4e83-9be8-612d7b491a42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de4d974d-6eb8-4e83-9be8-612d7b491a42
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a59eca0e69f2","subject":"Quick question","message":"Hi"}

--- response: 201 in 49 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-de4d974d-6eb8-4e83-9be8-612d7b491a42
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
Location: /v1/conversations/cnv_ed5bd453-ea19-4da1-bf53-10ab6c3ae9bd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ed5bd453-ea19-4da1-bf53-10ab6c3ae9bd","subject":"Quick question","status":"open","region":"eu","participants":["qa-288b46a1be9d","qa-a59eca0e69f2"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:31.269037898Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ed5bd453-ea19-4da1-bf53-10ab6c3ae9bd/close
correlation: qa-bc7d881a-44ed-4ec2-808b-7629b6d5fb62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc7d881a-44ed-4ec2-808b-7629b6d5fb62
Content-Type: application/json

--- response: 200 in 50 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc7d881a-44ed-4ec2-808b-7629b6d5fb62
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
Content-Length: 283

{"id":"cnv_ed5bd453-ea19-4da1-bf53-10ab6c3ae9bd","subject":"Quick question","status":"closed","region":"eu","participants":["qa-288b46a1be9d","qa-a59eca0e69f2"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:31.269037898Z","closedAt":"2027-01-02T09:19:31.419170059Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d906fd73-0796-41a6-b5f6-60a33a7c2849

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d906fd73-0796-41a6-b5f6-60a33a7c2849
Content-Type: application/json

--- request body ---
{"handle":"qa-a59eca0e69f2","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d906fd73-0796-41a6-b5f6-60a33a7c2849
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19cc0be3-de29-4295-8c11-5681b9d747e7"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ed5bd453-ea19-4da1-bf53-10ab6c3ae9bd/messages
correlation: qa-ac8b69da-d4d1-419c-87bc-346dcffcc03d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac8b69da-d4d1-419c-87bc-346dcffcc03d
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac8b69da-d4d1-419c-87bc-346dcffcc03d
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
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_ed5bd453-ea19-4da1-bf53-10ab6c3ae9bd/messages","correlationId":"qa-ac8b69da-d4d1-419c-87bc-346dcffcc03d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ea65aa6-d2c6-41bd-ae46-4df1519ab484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ea65aa6-d2c6-41bd-ae46-4df1519ab484
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ea65aa6-d2c6-41bd-ae46-4df1519ab484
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
correlation: qa-8e88c68d-d51f-431e-91aa-e782e6612218

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e88c68d-d51f-431e-91aa-e782e6612218
Content-Type: application/json

--- request body ---
{"handle":"qa-a59eca0e69f2","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e88c68d-d51f-431e-91aa-e782e6612218
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e88c68d-d51f-431e-91aa-e782e6612218"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-80216e6a-98e0-4b2e-b53a-eed569133f74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80216e6a-98e0-4b2e-b53a-eed569133f74
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-80216e6a-98e0-4b2e-b53a-eed569133f74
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
correlation: qa-4d1e9d79-3c53-4e7b-9eb3-b50295679aa1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d1e9d79-3c53-4e7b-9eb3-b50295679aa1
Content-Type: application/json

--- request body ---
{"handle":"qa-288b46a1be9d","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d1e9d79-3c53-4e7b-9eb3-b50295679aa1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d1e9d79-3c53-4e7b-9eb3-b50295679aa1"}
```
