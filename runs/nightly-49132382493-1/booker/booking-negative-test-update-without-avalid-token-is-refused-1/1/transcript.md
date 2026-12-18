# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 27 | `qa-312ecf36-fcd7-40fe-a77d-8ae4e72ffcca` |
| 2 | `PUT /booking/{id}` | 403 | 34 | `qa-5fd52c8c-4d58-4b94-860e-d822583094db` |
| 3 | `GET /booking/{id}` | 200 | 25 | `qa-7cc0930b-15ed-4811-920b-26bb2e16febf` |
| 4 | `DELETE /booking/{id}` | 201 | 24 | `qa-182020df-20df-4d72-a576-72ecec2fcbd2` |
| 5 | `GET /booking/{id}` | 404 | 26 | `qa-704db92a-eb74-49d7-96f9-bb6a904f9fd3` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-312ecf36-fcd7-40fe-a77d-8ae4e72ffcca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-312ecf36-fcd7-40fe-a77d-8ae4e72ffcca
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-20b5c32b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}

--- response: 200 in 27 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"ce-1ei0g6baQfYTabqhdAJHgXUu+z0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":399,"booking":{"firstname":"Keep","lastname":"Guest-20b5c32b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/399
correlation: qa-5fd52c8c-4d58-4b94-860e-d822583094db

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-5fd52c8c-4d58-4b94-860e-d822583094db
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-5f248581","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}

--- response: 403 in 34 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/399
correlation: qa-7cc0930b-15ed-4811-920b-26bb2e16febf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cc0930b-15ed-4811-920b-26bb2e16febf
Content-Type: application/json

--- response: 200 in 25 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:33 GMT
Etag: W/"b2-vvA6f8y7wvRHfhTFKDbnIxquZUQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178293"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GpwzBBisX8rp694xpi1iBDG95gnvAHznf0Lk1mf%2Bs94%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178293"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-20b5c32b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-12","checkout":"2027-01-15"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/399
correlation: qa-182020df-20df-4d72-a576-72ecec2fcbd2

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-182020df-20df-4d72-a576-72ecec2fcbd2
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/399
correlation: qa-704db92a-eb74-49d7-96f9-bb6a904f9fd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-704db92a-eb74-49d7-96f9-bb6a904f9fd3
Content-Type: application/json

--- response: 404 in 26 ms ---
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
