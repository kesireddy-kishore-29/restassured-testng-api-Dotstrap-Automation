# Transcript: A created booking reads back exactly as sent

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#createdBookingReadsBackAsSent` |
| Features | FEAT-BOOK-01, FEAT-BOOK-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 197 | `qa-22fe74f1-4a33-4e12-881a-806683c2e9ff` |
| 2 | `GET /booking/{id}` | 200 | 195 | `qa-c29708dd-5a19-4bc7-9b3f-b0af032ff9db` |
| 3 | `POST /auth` | 200 | 193 | `qa-adacdb07-9d19-4480-8a15-aa65c43cc04b` |
| 4 | `DELETE /booking/{id}` | 201 | 203 | `qa-19d73909-9d90-47d3-b486-9d5d96b740b8` |
| 5 | `GET /booking/{id}` | 404 | 201 | `qa-8f9375af-aacc-4da7-ae46-c4e79dea62ec` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-22fe74f1-4a33-4e12-881a-806683c2e9ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22fe74f1-4a33-4e12-881a-806683c2e9ff
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-957c3f47","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Late check-in"}

--- response: 200 in 197 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:35 GMT
Etag: W/"d2-veLXXmCHzbibKk5TkyEIrpTTCdc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270035"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270035"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5114,"booking":{"firstname":"Ada","lastname":"Guest-957c3f47","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/5114
correlation: qa-c29708dd-5a19-4bc7-9b3f-b0af032ff9db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c29708dd-5a19-4bc7-9b3f-b0af032ff9db
Content-Type: application/json

--- response: 200 in 195 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:35 GMT
Etag: W/"b5-3jxI+oR5GaJi4M3enhDNSaRujqA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270035"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270035"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-957c3f47","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-adacdb07-9d19-4480-8a15-aa65c43cc04b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adacdb07-9d19-4480-8a15-aa65c43cc04b
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 193 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:35 GMT
Etag: W/"1b-q6cE8/iCDayJfIpY1z/yO54QH24"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270035"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270035"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/5114
correlation: qa-19d73909-9d90-47d3-b486-9d5d96b740b8

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-19d73909-9d90-47d3-b486-9d5d96b740b8
Content-Type: application/json

--- response: 201 in 203 ms ---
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
#5 GET https://restful-booker.herokuapp.com/booking/5114
correlation: qa-8f9375af-aacc-4da7-ae46-c4e79dea62ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f9375af-aacc-4da7-ae46-c4e79dea62ec
Content-Type: application/json

--- response: 404 in 201 ms ---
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
