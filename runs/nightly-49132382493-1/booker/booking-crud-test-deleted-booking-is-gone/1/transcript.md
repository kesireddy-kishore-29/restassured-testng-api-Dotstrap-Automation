# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 26 | `qa-3d7db544-bbd6-403e-afa1-5242be6e509a` |
| 2 | `DELETE /booking/{id}` | 201 | 25 | `qa-7f3a0e5e-5008-4960-a7c4-bd910978b5ad` |
| 3 | `GET /booking/{id}` | 404 | 27 | `qa-8b18d911-2c7f-4802-b79b-0eda51645ec7` |
| 4 | `GET /booking/{id}` | 404 | 23 | `qa-46990825-92de-45ce-89f9-8618b81e423e` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-3d7db544-bbd6-403e-afa1-5242be6e509a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d7db544-bbd6-403e-afa1-5242be6e509a
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-ba0a2023","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}

--- response: 200 in 26 ms ---
Content-Length: 204
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"cc-E4ksOUPVtqvYLuuFBShZxG4v9xk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":401,"booking":{"firstname":"QA","lastname":"Guest-ba0a2023","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/401
correlation: qa-7f3a0e5e-5008-4960-a7c4-bd910978b5ad

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7f3a0e5e-5008-4960-a7c4-bd910978b5ad
Content-Type: application/json

--- response: 201 in 25 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/401
correlation: qa-8b18d911-2c7f-4802-b79b-0eda51645ec7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b18d911-2c7f-4802-b79b-0eda51645ec7
Content-Type: application/json

--- response: 404 in 27 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/401
correlation: qa-46990825-92de-45ce-89f9-8618b81e423e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46990825-92de-45ce-89f9-8618b81e423e
Content-Type: application/json

--- response: 404 in 23 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
