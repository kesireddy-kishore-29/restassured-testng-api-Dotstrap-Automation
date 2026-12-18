# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 907 | `qa-73d300c2-acf7-4da0-8824-c52688bdff0d` |
| 2 | `PUT /booking/{id}` | 403 | 199 | `qa-8eb229c8-c482-49c9-895a-055dd5324fba` |
| 3 | `GET /booking/{id}` | 200 | 218 | `qa-0b5d9dac-6536-4916-8d98-6ad73e418331` |
| 4 | `POST /auth` | 200 | 208 | `qa-2d123ab0-12d2-4588-b224-4468c00cfe3a` |
| 5 | `DELETE /booking/{id}` | 201 | 204 | `qa-6e4fd9c5-df73-4df9-9261-078c829c863d` |
| 6 | `GET /booking/{id}` | 404 | 195 | `qa-a14f5b3b-26d5-4ed6-8884-734319068a23` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-73d300c2-acf7-4da0-8824-c52688bdff0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73d300c2-acf7-4da0-8824-c52688bdff0d
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-7511a386","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}

--- response: 200 in 907 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:27 GMT
Etag: W/"cf-Kdwqn5xYG3YOeg2KBLXWBQEGsiE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ImzCwDLgnI%2Bg68pkqtvb5qiM8lH3bwrh%2Bjj2qk%2Fd4jM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371427"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ImzCwDLgnI%2Bg68pkqtvb5qiM8lH3bwrh%2Bjj2qk%2Fd4jM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371427"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4941,"booking":{"firstname":"Keep","lastname":"Guest-7511a386","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4941
correlation: qa-8eb229c8-c482-49c9-895a-055dd5324fba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eb229c8-c482-49c9-895a-055dd5324fba
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-de3ee436","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}

--- response: 403 in 199 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:28 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgoNsbpuDv3A7nlEdiWufEyYd%2Bt140mnK9tL5p4pNh0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371428"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgoNsbpuDv3A7nlEdiWufEyYd%2Bt140mnK9tL5p4pNh0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371428"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4941
correlation: qa-0b5d9dac-6536-4916-8d98-6ad73e418331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b5d9dac-6536-4916-8d98-6ad73e418331
Content-Type: application/json

--- response: 200 in 218 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:28 GMT
Etag: W/"b2-TxyWHsRk58xv82FXkgC51ov53A8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgoNsbpuDv3A7nlEdiWufEyYd%2Bt140mnK9tL5p4pNh0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371428"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgoNsbpuDv3A7nlEdiWufEyYd%2Bt140mnK9tL5p4pNh0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371428"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-7511a386","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-2d123ab0-12d2-4588-b224-4468c00cfe3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d123ab0-12d2-4588-b224-4468c00cfe3a
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 208 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:29 GMT
Etag: W/"1b-Q2iyvt25AVkIwgsqKEAVvwfYr0o"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371429"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371429"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/4941
correlation: qa-6e4fd9c5-df73-4df9-9261-078c829c863d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-6e4fd9c5-df73-4df9-9261-078c829c863d
Content-Type: application/json

--- response: 201 in 204 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:29 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371429"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371429"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/4941
correlation: qa-a14f5b3b-26d5-4ed6-8884-734319068a23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a14f5b3b-26d5-4ed6-8884-734319068a23
Content-Type: application/json

--- response: 404 in 195 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:29 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371429"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=hIrICRok6%2BYKW5B87eCpydTn2LasF5fgWclIuUsBdqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371429"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
