# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 146 | `qa-75f8bb20-966e-4b8d-b348-f8fe905c8747` |
| 2 | `PATCH /booking/{id}` | 200 | 151 | `qa-d3c3156c-98a2-4fb0-a33b-c98f514299d8` |
| 3 | `DELETE /booking/{id}` | 201 | 131 | `qa-7a320705-0f2e-4e73-bee4-1a6ec7a91dfa` |
| 4 | `GET /booking/{id}` | 404 | 259 | `qa-c06608a2-4e92-4bf7-899c-b1875f17cf6b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-75f8bb20-966e-4b8d-b348-f8fe905c8747

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75f8bb20-966e-4b8d-b348-f8fe905c8747
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-94c050a6","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 146 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"cf-cl/HTR1+Qx/ruMyqNYnOpg+EMAE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":304,"booking":{"firstname":"Linus","lastname":"Guest-94c050a6","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/304
correlation: qa-d3c3156c-98a2-4fb0-a33b-c98f514299d8

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d3c3156c-98a2-4fb0-a33b-c98f514299d8
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 151 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"b3-uP5yWZn+sBc2aJfV1LtV3LJ0WK4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-94c050a6","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/304
correlation: qa-7a320705-0f2e-4e73-bee4-1a6ec7a91dfa

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7a320705-0f2e-4e73-bee4-1a6ec7a91dfa
Content-Type: application/json

--- response: 201 in 131 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:41 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=qTCttpMh7KnpkR9RDvwisPuynfZ0AJSlC9us7Ld%2FxgM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153501"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=qTCttpMh7KnpkR9RDvwisPuynfZ0AJSlC9us7Ld%2FxgM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153501"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/304
correlation: qa-c06608a2-4e92-4bf7-899c-b1875f17cf6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c06608a2-4e92-4bf7-899c-b1875f17cf6b
Content-Type: application/json

--- response: 404 in 259 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:41 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=qTCttpMh7KnpkR9RDvwisPuynfZ0AJSlC9us7Ld%2FxgM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153501"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=qTCttpMh7KnpkR9RDvwisPuynfZ0AJSlC9us7Ld%2FxgM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153501"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
