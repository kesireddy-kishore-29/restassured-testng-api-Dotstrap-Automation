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
| 1 | `POST /booking` | 200 | 199 | `qa-f416be04-e5db-4ed4-bab6-c1f68f13ae1d` |
| 2 | `PATCH /booking/{id}` | 200 | 190 | `qa-e8ae3fa8-1722-4c8e-9ae5-baec64deb5fa` |
| 3 | `DELETE /booking/{id}` | 201 | 195 | `qa-e9403e09-6430-4c27-aa30-f0b8ec861fab` |
| 4 | `GET /booking/{id}` | 404 | 189 | `qa-4082dde9-e350-4aff-86bf-885ff5ab964b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-f416be04-e5db-4ed4-bab6-c1f68f13ae1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f416be04-e5db-4ed4-bab6-c1f68f13ae1d
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-1ff3a808","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}

--- response: 200 in 199 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:31 GMT
Etag: W/"d0-r3nryg9kqOhIXVtp3sqfJ/AM+KY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371431"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371431"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4984,"booking":{"firstname":"Linus","lastname":"Guest-1ff3a808","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/4984
correlation: qa-e8ae3fa8-1722-4c8e-9ae5-baec64deb5fa

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e8ae3fa8-1722-4c8e-9ae5-baec64deb5fa
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 190 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:31 GMT
Etag: W/"b3-q9ZT2PzMoXQzSZj8TkmmlN7j1pc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371431"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371431"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-1ff3a808","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4984
correlation: qa-e9403e09-6430-4c27-aa30-f0b8ec861fab

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e9403e09-6430-4c27-aa30-f0b8ec861fab
Content-Type: application/json

--- response: 201 in 195 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:31 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371431"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371431"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4984
correlation: qa-4082dde9-e350-4aff-86bf-885ff5ab964b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4082dde9-e350-4aff-86bf-885ff5ab964b
Content-Type: application/json

--- response: 404 in 189 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:31 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371431"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=%2FVYX8W81pwcsOgqm7RUEnHHsUpBKV0CB96NSL8jEqhk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371431"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
