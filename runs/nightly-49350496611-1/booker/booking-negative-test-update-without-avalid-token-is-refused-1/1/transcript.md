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
| 1 | `POST /booking` | 200 | 194 | `qa-6010d49d-b2fb-4870-ad4b-86f41de23908` |
| 2 | `PUT /booking/{id}` | 403 | 202 | `qa-b56d0378-bb4f-48c4-8de2-52bee1b38f23` |
| 3 | `GET /booking/{id}` | 200 | 191 | `qa-43629460-67bd-499e-91cf-36ea829e1aa0` |
| 4 | `DELETE /booking/{id}` | 201 | 197 | `qa-f40808d1-76c8-40a3-a49e-a0bd51e8495e` |
| 5 | `GET /booking/{id}` | 404 | 198 | `qa-cdf72d31-7bc6-42aa-8d99-261ffc88a7d4` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6010d49d-b2fb-4870-ad4b-86f41de23908

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6010d49d-b2fb-4870-ad4b-86f41de23908
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-443a6ff4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}

--- response: 200 in 194 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:36 GMT
Etag: W/"cf-VXtwRmWHFdwRw90ztgvCmPpE97M"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270036"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270036"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5121,"booking":{"firstname":"Keep","lastname":"Guest-443a6ff4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/5121
correlation: qa-b56d0378-bb4f-48c4-8de2-52bee1b38f23

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b56d0378-bb4f-48c4-8de2-52bee1b38f23
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-0cff7cfa","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}

--- response: 403 in 202 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:36 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270036"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270036"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/5121
correlation: qa-43629460-67bd-499e-91cf-36ea829e1aa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43629460-67bd-499e-91cf-36ea829e1aa0
Content-Type: application/json

--- response: 200 in 191 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:36 GMT
Etag: W/"b2-0wmrG7N2xmBqxp99fRlcmh3uITc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270036"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270036"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-443a6ff4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/5121
correlation: qa-f40808d1-76c8-40a3-a49e-a0bd51e8495e

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-f40808d1-76c8-40a3-a49e-a0bd51e8495e
Content-Type: application/json

--- response: 201 in 197 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:36 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270036"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270036"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/5121
correlation: qa-cdf72d31-7bc6-42aa-8d99-261ffc88a7d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdf72d31-7bc6-42aa-8d99-261ffc88a7d4
Content-Type: application/json

--- response: 404 in 198 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:36 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270036"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=cNC8CLs%2BiIjMiUNFpy9obCnYSXFYLKD0rYinyfmrvuw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270036"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
