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
| 1 | `POST /booking` | 200 | 31 | `qa-6e9b0c05-8d84-4d70-bf20-2d0dc8f6e01f` |
| 2 | `PUT /booking/{id}` | 200 | 34 | `qa-9a09b5a0-d3fc-43bd-a251-162d958feaa4` |
| 3 | `DELETE /booking/{id}` | 201 | 31 | `qa-2b238f4d-d96c-47e1-8fc8-a639b096e65d` |
| 4 | `GET /booking/{id}` | 404 | 35 | `qa-0cc6380b-2921-48ed-9f2d-dfb6e17ee428` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6e9b0c05-8d84-4d70-bf20-2d0dc8f6e01f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e9b0c05-8d84-4d70-bf20-2d0dc8f6e01f
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-42354629","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}

--- response: 200 in 31 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"cd-17e9gsNXce5Ix8xQiNQboCyP1Ao"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3730,"booking":{"firstname":"QA","lastname":"Guest-42354629","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3730
correlation: qa-9a09b5a0-d3fc-43bd-a251-162d958feaa4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9a09b5a0-d3fc-43bd-a251-162d958feaa4
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-5f0ef64f","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}

--- response: 200 in 34 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"b3-xgbBwlvQpFAcjM2Esr4q4HyNJQ8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-5f0ef64f","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/3730
correlation: qa-2b238f4d-d96c-47e1-8fc8-a639b096e65d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-2b238f4d-d96c-47e1-8fc8-a639b096e65d
Content-Type: application/json

--- response: 201 in 31 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3730
correlation: qa-0cc6380b-2921-48ed-9f2d-dfb6e17ee428

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cc6380b-2921-48ed-9f2d-dfb6e17ee428
Content-Type: application/json

--- response: 404 in 35 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
