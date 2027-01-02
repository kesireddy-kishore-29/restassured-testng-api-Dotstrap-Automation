# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 83 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-50fa1a0f-80c5-46f4-a870-16ac85a29d56` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-a9f61e28-6aea-4925-847e-2e1d9242d24a` |
| 3 | `GET /v1/accounts/me` | 200 | 18 | `qa-4c257a07-0a6a-4eee-81b0-317560c59782` |
| 4 | `GET /v1/accounts/me` | 200 | 14 | `qa-495c2aa0-f672-4078-b7b0-c5b48a804ca2` |
| 5 | `GET /v1/accounts/me` | 200 | 19 | `qa-20143358-663c-4958-a425-b9cf36c78219` |
| 6 | `GET /v1/accounts/me` | 200 | 13 | `qa-336ff1a5-f3c3-4fd2-8a22-876e7f37bb44` |
| 7 | `GET /v1/accounts/me` | 200 | 11 | `qa-e6d27db8-4109-4792-96bd-a62cb671fbc6` |
| 8 | `GET /v1/accounts/me` | 200 | 9 | `qa-3b2ac61c-d628-42cc-9902-028de20881f7` |
| 9 | `GET /v1/accounts/me` | 200 | 7 | `qa-c9ada46f-dc0c-4d68-8489-242e82b1f695` |
| 10 | `GET /v1/accounts/me` | 200 | 7 | `qa-bd4e6602-1f96-4390-892e-25b43571b7f2` |
| 11 | `GET /v1/accounts/me` | 200 | 7 | `qa-759c3647-db3b-4125-a227-1caf81806a1c` |
| 12 | `GET /v1/accounts/me` | 200 | 7 | `qa-0471f1f8-9386-4f4b-9e10-34d408277cc7` |
| 13 | `GET /v1/accounts/me` | 200 | 14 | `qa-d12332c8-5b90-49f1-b6fd-7e9d677119a5` |
| 14 | `GET /v1/accounts/me` | 200 | 13 | `qa-d59c6763-5a15-4481-b919-32e1f83bbf4f` |
| 15 | `GET /v1/accounts/me` | 200 | 8 | `qa-11b3cad1-249b-435c-971e-33baa4f2602e` |
| 16 | `GET /v1/accounts/me` | 200 | 9 | `qa-36385ed6-fa54-486d-87d8-5ea3266dcb34` |
| 17 | `GET /v1/accounts/me` | 200 | 9 | `qa-0b14bd36-d781-4d9f-ab3b-4997555984f5` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-015fddfb-882c-4e16-abc2-4ed1cdd3b06e` |
| 19 | `GET /v1/accounts/me` | 200 | 7 | `qa-d4521b63-f214-4f9c-a066-9fbb54d3b7d9` |
| 20 | `GET /v1/accounts/me` | 200 | 10 | `qa-c65a2fce-8213-4a98-a6c7-755b08946354` |
| 21 | `GET /v1/accounts/me` | 200 | 11 | `qa-68a73db8-6595-4f34-8c96-02c7a84af555` |
| 22 | `GET /v1/accounts/me` | 200 | 10 | `qa-85e58a82-d343-4b44-aad4-95a8abb14626` |
| 23 | `GET /v1/accounts/me` | 200 | 17 | `qa-c29f9d18-8530-47bc-91cb-01f002a50c49` |
| 24 | `GET /v1/accounts/me` | 200 | 8 | `qa-54f1a570-3b52-4468-a9c2-3c21c1991081` |
| 25 | `GET /v1/accounts/me` | 200 | 7 | `qa-c81f6e24-0be9-44b9-834c-ca120df816df` |
| 26 | `GET /v1/accounts/me` | 200 | 6 | `qa-9b7d1155-77c5-48b9-af2c-3fee2dc8c663` |
| 27 | `GET /v1/accounts/me` | 200 | 8 | `qa-b3c3d519-26bf-44eb-a384-2ab02891fd9a` |
| 28 | `GET /v1/accounts/me` | 200 | 10 | `qa-3b5c89cb-342b-4a38-99bf-bd558dd76d66` |
| 29 | `GET /v1/accounts/me` | 200 | 9 | `qa-04e1ed3e-0244-4aed-90a4-4296fcca9492` |
| 30 | `GET /v1/accounts/me` | 200 | 10 | `qa-5da32307-c7eb-4e73-bad9-a31c901fe1eb` |
| 31 | `GET /v1/accounts/me` | 200 | 11 | `qa-b0a7dde7-b3e3-45c7-b958-55b8c8d1a525` |
| 32 | `GET /v1/accounts/me` | 200 | 8 | `qa-6052e04c-e01e-4669-8c6e-38dd1a1e0947` |
| 33 | `GET /v1/accounts/me` | 200 | 8 | `qa-57815c24-381a-4c93-b93b-d5ada6f0641e` |
| 34 | `GET /v1/accounts/me` | 200 | 8 | `qa-061e89cf-ae54-46eb-922c-9a46f773fce6` |
| 35 | `GET /v1/accounts/me` | 200 | 12 | `qa-17a8a097-c8aa-4042-b7f5-d56f70641fa1` |
| 36 | `GET /v1/accounts/me` | 200 | 13 | `qa-892564a2-4e20-4b3c-8814-3620a7e6b6c3` |
| 37 | `GET /v1/accounts/me` | 200 | 11 | `qa-98744d96-5115-4755-93ac-ee207f9e9753` |
| 38 | `GET /v1/accounts/me` | 200 | 41 | `qa-0c7897a5-6afd-47f9-8e69-595116148376` |
| 39 | `GET /v1/accounts/me` | 200 | 6 | `qa-3344be49-1c98-47f2-8e9f-c0ce12ba6336` |
| 40 | `GET /v1/accounts/me` | 200 | 5 | `qa-2fea9da6-9548-4f3a-9799-62043ac8f6fd` |
| 41 | `GET /v1/accounts/me` | 200 | 6 | `qa-fd6e5321-fdd4-47d1-a9cb-42dd2f14ab8a` |
| 42 | `GET /v1/accounts/me` | 200 | 7 | `qa-0638d332-8763-4f9e-b3fd-e8dacc950e3b` |
| 43 | `GET /v1/accounts/me` | 200 | 5 | `qa-e49536a6-144c-4a7e-ba52-fd4a722b3525` |
| 44 | `GET /v1/accounts/me` | 200 | 6 | `qa-1476c840-bb57-4d2e-9984-5560b8ab7d78` |
| 45 | `GET /v1/accounts/me` | 200 | 5 | `qa-8203bcca-61f6-4de9-b526-a86773f9d6da` |
| 46 | `GET /v1/accounts/me` | 200 | 6 | `qa-53845056-748a-474e-bac3-3a518c9753cc` |
| 47 | `GET /v1/accounts/me` | 200 | 5 | `qa-96b2d153-d425-4297-a7ef-42212331a4cf` |
| 48 | `GET /v1/accounts/me` | 200 | 6 | `qa-836af441-31ce-40c8-8c1e-28c466d1d445` |
| 49 | `GET /v1/accounts/me` | 200 | 6 | `qa-7026bc83-7e83-4c8c-8908-1d1f16c30a52` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-dba32e4e-cb34-49f2-b185-ae285a8d6d9a` |
| 51 | `GET /v1/accounts/me` | 200 | 7 | `qa-7e93ec95-09cc-46f9-9ea8-dd1c18030c70` |
| 52 | `GET /v1/accounts/me` | 200 | 8 | `qa-0a9554a8-866c-471e-98a0-66a8e0048549` |
| 53 | `GET /v1/accounts/me` | 200 | 5 | `qa-a6038afa-7ab4-45cf-b35f-668448610e32` |
| 54 | `GET /v1/accounts/me` | 200 | 8 | `qa-d2c6b0ed-d002-4c48-9729-0b66cc6768df` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-9f4de763-463f-465c-962a-edeef53e970c` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-b397d46d-b413-45e2-91f0-0f039ce2d0a3` |
| 57 | `GET /v1/accounts/me` | 200 | 5 | `qa-4cdd7197-fd8b-4723-ba98-7d5843e5489b` |
| 58 | `GET /v1/accounts/me` | 200 | 8 | `qa-4d21b61b-7dcc-4f82-bf4a-1a5b30ef196f` |
| 59 | `GET /v1/accounts/me` | 200 | 12 | `qa-be68ce05-356d-41d5-a248-41ddb6087f9d` |
| 60 | `GET /v1/accounts/me` | 200 | 12 | `qa-2c867814-def3-4dfc-ad47-47d92e5b238d` |
| 61 | `GET /v1/accounts/me` | 200 | 6 | `qa-1d1db7b2-f230-49fa-9c44-3a940354c93f` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-8fb79003-297e-4343-8dd0-8b09d437b8a7` |
| 63 | `GET /v1/accounts/me` | 429 | 7 | `qa-9eb6704a-fcb9-49de-a31b-4e9c01c3da60` |
| 64 | `GET /v1/accounts/me` | 429 | 7 | `qa-9998c0c5-cd2b-4bc7-834c-c12de343146d` |
| 65 | `GET /v1/accounts/me` | 429 | 10 | `qa-5c6cec77-18db-4452-b744-a3a2fe8756bc` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-1470e305-e1dd-49f8-96ca-30f51c93ae29` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-76bacbb4-2bc7-4c34-aaeb-73baf30c400c` |
| 68 | `GET /v1/accounts/me` | 429 | 5 | `qa-59ae075f-5c8f-4b93-8e71-c7ffeea603af` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-da035d74-ec89-40fc-9f32-1e6db1415a6f` |
| 70 | `GET /v1/accounts/me` | 429 | 5 | `qa-e4c9f174-c515-490c-a0f6-761d50b46d31` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-081801a1-175f-431e-81b3-c28d9faf312e` |
| 72 | `GET /v1/accounts/me` | 429 | 5 | `qa-fc6f1d15-95a8-4596-a7b9-948f0973bf2f` |
| 73 | `GET /v1/accounts/me` | 429 | 6 | `qa-6530d638-b794-4a7d-a922-5e1bb4479f7e` |
| 74 | `GET /v1/accounts/me` | 429 | 7 | `qa-73a4a113-1023-4c8b-9222-c4615a14893c` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-21a2f945-11cd-439f-b6df-fbb2349d9cc3` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-ce2bd8e4-d913-4bc7-ac3f-ba6a5ad6cb99` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-8813b5b5-ddfe-4743-b8d9-4c299a9a253a` |
| 78 | `GET /v1/accounts/me` | 429 | 5 | `qa-af3b22b8-b23e-44df-830b-2f1789dd3220` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-cfd7c892-6420-4fe0-aba8-57867ea20b39` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-7f244532-e58d-4720-b525-f3a847c1b3d0` |
| 81 | `GET /v1/accounts/me` | 200 | 5 | `qa-15e0316f-ea97-43dc-a663-7e47358d2aa0` |
| 82 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-a88957b0-b1d0-41ce-9f48-53c6fba42b67` |
| 83 | `POST /v1/auth/token` | 401 | 5 | `qa-452fe40c-5485-4fe9-8ea7-cdd19e2c72ee` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-50fa1a0f-80c5-46f4-a870-16ac85a29d56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50fa1a0f-80c5-46f4-a870-16ac85a29d56
Content-Type: application/json

--- request body ---
{"handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-50fa1a0f-80c5-46f4-a870-16ac85a29d56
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
Location: /v1/accounts/qa-26bfe7a2c91b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a9f61e28-6aea-4925-847e-2e1d9242d24a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9f61e28-6aea-4925-847e-2e1d9242d24a
Content-Type: application/json

--- request body ---
{"handle":"qa-26bfe7a2c91b","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9f61e28-6aea-4925-847e-2e1d9242d24a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-4c257a07-0a6a-4eee-81b0-317560c59782

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c257a07-0a6a-4eee-81b0-317560c59782
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c257a07-0a6a-4eee-81b0-317560c59782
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
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-495c2aa0-f672-4078-b7b0-c5b48a804ca2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-495c2aa0-f672-4078-b7b0-c5b48a804ca2
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-495c2aa0-f672-4078-b7b0-c5b48a804ca2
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
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-20143358-663c-4958-a425-b9cf36c78219

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20143358-663c-4958-a425-b9cf36c78219
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-20143358-663c-4958-a425-b9cf36c78219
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
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-336ff1a5-f3c3-4fd2-8a22-876e7f37bb44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336ff1a5-f3c3-4fd2-8a22-876e7f37bb44
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-336ff1a5-f3c3-4fd2-8a22-876e7f37bb44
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
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6d27db8-4109-4792-96bd-a62cb671fbc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6d27db8-4109-4792-96bd-a62cb671fbc6
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6d27db8-4109-4792-96bd-a62cb671fbc6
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
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b2ac61c-d628-42cc-9902-028de20881f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b2ac61c-d628-42cc-9902-028de20881f7
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b2ac61c-d628-42cc-9902-028de20881f7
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
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9ada46f-dc0c-4d68-8489-242e82b1f695

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9ada46f-dc0c-4d68-8489-242e82b1f695
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9ada46f-dc0c-4d68-8489-242e82b1f695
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
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd4e6602-1f96-4390-892e-25b43571b7f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd4e6602-1f96-4390-892e-25b43571b7f2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd4e6602-1f96-4390-892e-25b43571b7f2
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-759c3647-db3b-4125-a227-1caf81806a1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-759c3647-db3b-4125-a227-1caf81806a1c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-759c3647-db3b-4125-a227-1caf81806a1c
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-0471f1f8-9386-4f4b-9e10-34d408277cc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0471f1f8-9386-4f4b-9e10-34d408277cc7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0471f1f8-9386-4f4b-9e10-34d408277cc7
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-d12332c8-5b90-49f1-b6fd-7e9d677119a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d12332c8-5b90-49f1-b6fd-7e9d677119a5
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d12332c8-5b90-49f1-b6fd-7e9d677119a5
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-d59c6763-5a15-4481-b919-32e1f83bbf4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d59c6763-5a15-4481-b919-32e1f83bbf4f
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d59c6763-5a15-4481-b919-32e1f83bbf4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-11b3cad1-249b-435c-971e-33baa4f2602e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11b3cad1-249b-435c-971e-33baa4f2602e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-11b3cad1-249b-435c-971e-33baa4f2602e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 47
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-36385ed6-fa54-486d-87d8-5ea3266dcb34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36385ed6-fa54-486d-87d8-5ea3266dcb34
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-36385ed6-fa54-486d-87d8-5ea3266dcb34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 46
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b14bd36-d781-4d9f-ab3b-4997555984f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b14bd36-d781-4d9f-ab3b-4997555984f5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b14bd36-d781-4d9f-ab3b-4997555984f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 45
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-015fddfb-882c-4e16-abc2-4ed1cdd3b06e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-015fddfb-882c-4e16-abc2-4ed1cdd3b06e
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-015fddfb-882c-4e16-abc2-4ed1cdd3b06e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 44
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4521b63-f214-4f9c-a066-9fbb54d3b7d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4521b63-f214-4f9c-a066-9fbb54d3b7d9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4521b63-f214-4f9c-a066-9fbb54d3b7d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 43
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-c65a2fce-8213-4a98-a6c7-755b08946354

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c65a2fce-8213-4a98-a6c7-755b08946354
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c65a2fce-8213-4a98-a6c7-755b08946354
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 42
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-68a73db8-6595-4f34-8c96-02c7a84af555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68a73db8-6595-4f34-8c96-02c7a84af555
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-68a73db8-6595-4f34-8c96-02c7a84af555
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 41
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-85e58a82-d343-4b44-aad4-95a8abb14626

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85e58a82-d343-4b44-aad4-95a8abb14626
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-85e58a82-d343-4b44-aad4-95a8abb14626
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 40
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-c29f9d18-8530-47bc-91cb-01f002a50c49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c29f9d18-8530-47bc-91cb-01f002a50c49
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c29f9d18-8530-47bc-91cb-01f002a50c49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 39
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-54f1a570-3b52-4468-a9c2-3c21c1991081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54f1a570-3b52-4468-a9c2-3c21c1991081
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-54f1a570-3b52-4468-a9c2-3c21c1991081
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 38
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-c81f6e24-0be9-44b9-834c-ca120df816df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c81f6e24-0be9-44b9-834c-ca120df816df
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c81f6e24-0be9-44b9-834c-ca120df816df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 37
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b7d1155-77c5-48b9-af2c-3fee2dc8c663

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b7d1155-77c5-48b9-af2c-3fee2dc8c663
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b7d1155-77c5-48b9-af2c-3fee2dc8c663
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 36
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-b3c3d519-26bf-44eb-a384-2ab02891fd9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3c3d519-26bf-44eb-a384-2ab02891fd9a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3c3d519-26bf-44eb-a384-2ab02891fd9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 35
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b5c89cb-342b-4a38-99bf-bd558dd76d66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b5c89cb-342b-4a38-99bf-bd558dd76d66
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b5c89cb-342b-4a38-99bf-bd558dd76d66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 34
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-04e1ed3e-0244-4aed-90a4-4296fcca9492

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04e1ed3e-0244-4aed-90a4-4296fcca9492
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-04e1ed3e-0244-4aed-90a4-4296fcca9492
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 33
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-5da32307-c7eb-4e73-bad9-a31c901fe1eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5da32307-c7eb-4e73-bad9-a31c901fe1eb
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5da32307-c7eb-4e73-bad9-a31c901fe1eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 32
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-b0a7dde7-b3e3-45c7-b958-55b8c8d1a525

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0a7dde7-b3e3-45c7-b958-55b8c8d1a525
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0a7dde7-b3e3-45c7-b958-55b8c8d1a525
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 31
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-6052e04c-e01e-4669-8c6e-38dd1a1e0947

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6052e04c-e01e-4669-8c6e-38dd1a1e0947
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-6052e04c-e01e-4669-8c6e-38dd1a1e0947
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 30
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-57815c24-381a-4c93-b93b-d5ada6f0641e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57815c24-381a-4c93-b93b-d5ada6f0641e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-57815c24-381a-4c93-b93b-d5ada6f0641e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 29
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-061e89cf-ae54-46eb-922c-9a46f773fce6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-061e89cf-ae54-46eb-922c-9a46f773fce6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-061e89cf-ae54-46eb-922c-9a46f773fce6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 28
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-17a8a097-c8aa-4042-b7f5-d56f70641fa1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17a8a097-c8aa-4042-b7f5-d56f70641fa1
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-17a8a097-c8aa-4042-b7f5-d56f70641fa1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 27
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-892564a2-4e20-4b3c-8814-3620a7e6b6c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-892564a2-4e20-4b3c-8814-3620a7e6b6c3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-892564a2-4e20-4b3c-8814-3620a7e6b6c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 26
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-98744d96-5115-4755-93ac-ee207f9e9753

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98744d96-5115-4755-93ac-ee207f9e9753
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-98744d96-5115-4755-93ac-ee207f9e9753
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 25
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c7897a5-6afd-47f9-8e69-595116148376

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c7897a5-6afd-47f9-8e69-595116148376
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c7897a5-6afd-47f9-8e69-595116148376
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 24
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-3344be49-1c98-47f2-8e9f-c0ce12ba6336

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3344be49-1c98-47f2-8e9f-c0ce12ba6336
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-3344be49-1c98-47f2-8e9f-c0ce12ba6336
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 23
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-2fea9da6-9548-4f3a-9799-62043ac8f6fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fea9da6-9548-4f3a-9799-62043ac8f6fd
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fea9da6-9548-4f3a-9799-62043ac8f6fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 22
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd6e5321-fdd4-47d1-a9cb-42dd2f14ab8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd6e5321-fdd4-47d1-a9cb-42dd2f14ab8a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd6e5321-fdd4-47d1-a9cb-42dd2f14ab8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 21
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-0638d332-8763-4f9e-b3fd-e8dacc950e3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0638d332-8763-4f9e-b3fd-e8dacc950e3b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0638d332-8763-4f9e-b3fd-e8dacc950e3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 20
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-e49536a6-144c-4a7e-ba52-fd4a722b3525

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e49536a6-144c-4a7e-ba52-fd4a722b3525
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e49536a6-144c-4a7e-ba52-fd4a722b3525
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 19
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-1476c840-bb57-4d2e-9984-5560b8ab7d78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1476c840-bb57-4d2e-9984-5560b8ab7d78
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1476c840-bb57-4d2e-9984-5560b8ab7d78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 18
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-8203bcca-61f6-4de9-b526-a86773f9d6da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8203bcca-61f6-4de9-b526-a86773f9d6da
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8203bcca-61f6-4de9-b526-a86773f9d6da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 17
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-53845056-748a-474e-bac3-3a518c9753cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53845056-748a-474e-bac3-3a518c9753cc
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-53845056-748a-474e-bac3-3a518c9753cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 16
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-96b2d153-d425-4297-a7ef-42212331a4cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96b2d153-d425-4297-a7ef-42212331a4cf
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-96b2d153-d425-4297-a7ef-42212331a4cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-836af441-31ce-40c8-8c1e-28c466d1d445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-836af441-31ce-40c8-8c1e-28c466d1d445
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-836af441-31ce-40c8-8c1e-28c466d1d445
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-7026bc83-7e83-4c8c-8908-1d1f16c30a52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7026bc83-7e83-4c8c-8908-1d1f16c30a52
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7026bc83-7e83-4c8c-8908-1d1f16c30a52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-dba32e4e-cb34-49f2-b185-ae285a8d6d9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dba32e4e-cb34-49f2-b185-ae285a8d6d9a
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-dba32e4e-cb34-49f2-b185-ae285a8d6d9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e93ec95-09cc-46f9-9ea8-dd1c18030c70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e93ec95-09cc-46f9-9ea8-dd1c18030c70
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e93ec95-09cc-46f9-9ea8-dd1c18030c70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a9554a8-866c-471e-98a0-66a8e0048549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a9554a8-866c-471e-98a0-66a8e0048549
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a9554a8-866c-471e-98a0-66a8e0048549
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6038afa-7ab4-45cf-b35f-668448610e32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6038afa-7ab4-45cf-b35f-668448610e32
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6038afa-7ab4-45cf-b35f-668448610e32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-d2c6b0ed-d002-4c48-9729-0b66cc6768df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2c6b0ed-d002-4c48-9729-0b66cc6768df
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2c6b0ed-d002-4c48-9729-0b66cc6768df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f4de763-463f-465c-962a-edeef53e970c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f4de763-463f-465c-962a-edeef53e970c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f4de763-463f-465c-962a-edeef53e970c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-b397d46d-b413-45e2-91f0-0f039ce2d0a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b397d46d-b413-45e2-91f0-0f039ce2d0a3
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b397d46d-b413-45e2-91f0-0f039ce2d0a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-4cdd7197-fd8b-4723-ba98-7d5843e5489b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cdd7197-fd8b-4723-ba98-7d5843e5489b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cdd7197-fd8b-4723-ba98-7d5843e5489b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-4d21b61b-7dcc-4f82-bf4a-1a5b30ef196f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d21b61b-7dcc-4f82-bf4a-1a5b30ef196f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d21b61b-7dcc-4f82-bf4a-1a5b30ef196f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-be68ce05-356d-41d5-a248-41ddb6087f9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be68ce05-356d-41d5-a248-41ddb6087f9d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-be68ce05-356d-41d5-a248-41ddb6087f9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c867814-def3-4dfc-ad47-47d92e5b238d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c867814-def3-4dfc-ad47-47d92e5b238d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c867814-def3-4dfc-ad47-47d92e5b238d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d1db7b2-f230-49fa-9c44-3a940354c93f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d1db7b2-f230-49fa-9c44-3a940354c93f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d1db7b2-f230-49fa-9c44-3a940354c93f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-8fb79003-297e-4343-8dd0-8b09d437b8a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fb79003-297e-4343-8dd0-8b09d437b8a7
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fb79003-297e-4343-8dd0-8b09d437b8a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-9eb6704a-fcb9-49de-a31b-4e9c01c3da60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9eb6704a-fcb9-49de-a31b-4e9c01c3da60
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9eb6704a-fcb9-49de-a31b-4e9c01c3da60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9eb6704a-fcb9-49de-a31b-4e9c01c3da60"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-9998c0c5-cd2b-4bc7-834c-c12de343146d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9998c0c5-cd2b-4bc7-834c-c12de343146d
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9998c0c5-cd2b-4bc7-834c-c12de343146d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9998c0c5-cd2b-4bc7-834c-c12de343146d"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c6cec77-18db-4452-b744-a3a2fe8756bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c6cec77-18db-4452-b744-a3a2fe8756bc
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c6cec77-18db-4452-b744-a3a2fe8756bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5c6cec77-18db-4452-b744-a3a2fe8756bc"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-1470e305-e1dd-49f8-96ca-30f51c93ae29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1470e305-e1dd-49f8-96ca-30f51c93ae29
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1470e305-e1dd-49f8-96ca-30f51c93ae29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1470e305-e1dd-49f8-96ca-30f51c93ae29"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-76bacbb4-2bc7-4c34-aaeb-73baf30c400c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76bacbb4-2bc7-4c34-aaeb-73baf30c400c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76bacbb4-2bc7-4c34-aaeb-73baf30c400c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-76bacbb4-2bc7-4c34-aaeb-73baf30c400c"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-59ae075f-5c8f-4b93-8e71-c7ffeea603af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59ae075f-5c8f-4b93-8e71-c7ffeea603af
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59ae075f-5c8f-4b93-8e71-c7ffeea603af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-59ae075f-5c8f-4b93-8e71-c7ffeea603af"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-da035d74-ec89-40fc-9f32-1e6db1415a6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da035d74-ec89-40fc-9f32-1e6db1415a6f
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da035d74-ec89-40fc-9f32-1e6db1415a6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-da035d74-ec89-40fc-9f32-1e6db1415a6f"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4c9f174-c515-490c-a0f6-761d50b46d31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4c9f174-c515-490c-a0f6-761d50b46d31
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4c9f174-c515-490c-a0f6-761d50b46d31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e4c9f174-c515-490c-a0f6-761d50b46d31"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-081801a1-175f-431e-81b3-c28d9faf312e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-081801a1-175f-431e-81b3-c28d9faf312e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-081801a1-175f-431e-81b3-c28d9faf312e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-081801a1-175f-431e-81b3-c28d9faf312e"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc6f1d15-95a8-4596-a7b9-948f0973bf2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc6f1d15-95a8-4596-a7b9-948f0973bf2f
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc6f1d15-95a8-4596-a7b9-948f0973bf2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fc6f1d15-95a8-4596-a7b9-948f0973bf2f"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-6530d638-b794-4a7d-a922-5e1bb4479f7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6530d638-b794-4a7d-a922-5e1bb4479f7e
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6530d638-b794-4a7d-a922-5e1bb4479f7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6530d638-b794-4a7d-a922-5e1bb4479f7e"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-73a4a113-1023-4c8b-9222-c4615a14893c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73a4a113-1023-4c8b-9222-c4615a14893c
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73a4a113-1023-4c8b-9222-c4615a14893c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-73a4a113-1023-4c8b-9222-c4615a14893c"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-21a2f945-11cd-439f-b6df-fbb2349d9cc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21a2f945-11cd-439f-b6df-fbb2349d9cc3
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21a2f945-11cd-439f-b6df-fbb2349d9cc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-21a2f945-11cd-439f-b6df-fbb2349d9cc3"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce2bd8e4-d913-4bc7-ac3f-ba6a5ad6cb99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce2bd8e4-d913-4bc7-ac3f-ba6a5ad6cb99
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce2bd8e4-d913-4bc7-ac3f-ba6a5ad6cb99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ce2bd8e4-d913-4bc7-ac3f-ba6a5ad6cb99"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-8813b5b5-ddfe-4743-b8d9-4c299a9a253a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8813b5b5-ddfe-4743-b8d9-4c299a9a253a
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8813b5b5-ddfe-4743-b8d9-4c299a9a253a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8813b5b5-ddfe-4743-b8d9-4c299a9a253a"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-af3b22b8-b23e-44df-830b-2f1789dd3220

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af3b22b8-b23e-44df-830b-2f1789dd3220
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af3b22b8-b23e-44df-830b-2f1789dd3220
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-af3b22b8-b23e-44df-830b-2f1789dd3220"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-cfd7c892-6420-4fe0-aba8-57867ea20b39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfd7c892-6420-4fe0-aba8-57867ea20b39
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfd7c892-6420-4fe0-aba8-57867ea20b39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cfd7c892-6420-4fe0-aba8-57867ea20b39"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f244532-e58d-4720-b525-f3a847c1b3d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f244532-e58d-4720-b525-f3a847c1b3d0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f244532-e58d-4720-b525-f3a847c1b3d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7f244532-e58d-4720-b525-f3a847c1b3d0"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-15e0316f-ea97-43dc-a663-7e47358d2aa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15e0316f-ea97-43dc-a663-7e47358d2aa0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-15e0316f-ea97-43dc-a663-7e47358d2aa0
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
Content-Length: 181

{"id":"acc_d42d86cd-11b5-4ca3-a3ec-8fcdd9cc42c4","handle":"qa-26bfe7a2c91b","displayName":"QA 26bfe7a2c91b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.415642857Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a88957b0-b1d0-41ce-9f48-53c6fba42b67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a88957b0-b1d0-41ce-9f48-53c6fba42b67
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a88957b0-b1d0-41ce-9f48-53c6fba42b67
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

## 83. POST /v1/auth/token

```text
#83 POST http://localhost:7070/v1/auth/token
correlation: qa-452fe40c-5485-4fe9-8ea7-cdd19e2c72ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-452fe40c-5485-4fe9-8ea7-cdd19e2c72ee
Content-Type: application/json

--- request body ---
{"handle":"qa-26bfe7a2c91b","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-452fe40c-5485-4fe9-8ea7-cdd19e2c72ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-452fe40c-5485-4fe9-8ea7-cdd19e2c72ee"}
```
