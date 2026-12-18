# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 25 | `qa-c1d93f37-3aca-43dc-b059-968f509d82a9` |
| 2 | `PUT /booking/{id}` | 200 | 33 | `qa-13227e18-b30e-4bae-b67b-b5fb38807325` |
| 3 | `DELETE /booking/{id}` | 201 | 24 | `qa-820c0376-58c7-45b1-81f9-10aeed114d5c` |
| 4 | `GET /booking/{id}` | 404 | 29 | `qa-df931f0d-4d77-44eb-b2ac-85c742b53f98` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-c1d93f37-3aca-43dc-b059-968f509d82a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1d93f37-3aca-43dc-b059-968f509d82a9
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-a14b2439","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}

--- response: 200 in 25 ms ---
Content-Length: 204
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"cc-fJboGH3y5Kw4n5blIkRnXZtfROo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":402,"booking":{"firstname":"QA","lastname":"Guest-a14b2439","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/402
correlation: qa-13227e18-b30e-4bae-b67b-b5fb38807325

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-13227e18-b30e-4bae-b67b-b5fb38807325
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-5f773419","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}

--- response: 200 in 33 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"b3-5JHvLtUiuNqhCLhayruy5hSkaSw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-5f773419","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/402
correlation: qa-820c0376-58c7-45b1-81f9-10aeed114d5c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-820c0376-58c7-45b1-81f9-10aeed114d5c
Content-Type: application/json

--- response: 201 in 24 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/402
correlation: qa-df931f0d-4d77-44eb-b2ac-85c742b53f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df931f0d-4d77-44eb-b2ac-85c742b53f98
Content-Type: application/json

--- response: 404 in 29 ms ---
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
