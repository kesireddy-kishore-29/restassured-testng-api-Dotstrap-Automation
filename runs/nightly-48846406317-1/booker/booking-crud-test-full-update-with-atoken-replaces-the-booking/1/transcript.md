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
| 1 | `POST /booking` | 200 | 179 | `qa-35937d55-8ac6-42ff-ae32-7c662cd42278` |
| 2 | `PUT /booking/{id}` | 200 | 178 | `qa-7558c65b-69c0-4350-945a-3e1eae9c3dce` |
| 3 | `DELETE /booking/{id}` | 201 | 185 | `qa-69482a0e-435d-44b8-9a40-c803da7ca71a` |
| 4 | `GET /booking/{id}` | 404 | 183 | `qa-537ec8cd-39fa-41fd-8c4b-0411daf98b83` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-35937d55-8ac6-42ff-ae32-7c662cd42278

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35937d55-8ac6-42ff-ae32-7c662cd42278
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-143169b9","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}

--- response: 200 in 179 ms ---
Content-Length: 204
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"cc-D7UkFg/x9Ih+pk7xvYNQjZL/De8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":713,"booking":{"firstname":"QA","lastname":"Guest-143169b9","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/713
correlation: qa-7558c65b-69c0-4350-945a-3e1eae9c3dce

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7558c65b-69c0-4350-945a-3e1eae9c3dce
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-07b51aab","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}

--- response: 200 in 178 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"b3-GQa1tyTH+PJT36Eq9QZTzUELzYg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-07b51aab","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/713
correlation: qa-69482a0e-435d-44b8-9a40-c803da7ca71a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-69482a0e-435d-44b8-9a40-c803da7ca71a
Content-Type: application/json

--- response: 201 in 185 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:16 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013336"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013336"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/713
correlation: qa-537ec8cd-39fa-41fd-8c4b-0411daf98b83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-537ec8cd-39fa-41fd-8c4b-0411daf98b83
Content-Type: application/json

--- response: 404 in 183 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:16 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013336"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ITFPaBpNS7G6XyXgORmvf9Zq3TB8ga0huw6e6L%2FS8f4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013336"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
