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
| 1 | `POST /booking` | 200 | 900 | `qa-3a870954-d4db-41e8-9f26-4dc7742b04ec` |
| 2 | `PUT /booking/{id}` | 403 | 217 | `qa-40752b03-9bfe-43d0-b695-8de5b3f1bfb3` |
| 3 | `GET /booking/{id}` | 200 | 209 | `qa-a8252c1d-abf2-4dd3-954c-a92aa9b94e36` |
| 4 | `POST /auth` | 200 | 205 | `qa-17815eef-f6e6-4c41-b60e-2e9e2855dca6` |
| 5 | `DELETE /booking/{id}` | 201 | 198 | `qa-52693df2-0aba-4325-91a3-95a5baf50c28` |
| 6 | `GET /booking/{id}` | 404 | 197 | `qa-9f5639ef-ec65-4a2e-a395-a327f12c9230` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-3a870954-d4db-41e8-9f26-4dc7742b04ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a870954-d4db-41e8-9f26-4dc7742b04ec
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-74ad2877","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}

--- response: 200 in 900 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:33 GMT
Etag: W/"cf-6sKRbIKYl5w+A/jkc1yT1Jxek8s"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=lH%2Bo3U0yVcHruAnL8C9j5vH%2FSuG%2BQJrSu8FTaVWvfN4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270033"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=lH%2Bo3U0yVcHruAnL8C9j5vH%2FSuG%2BQJrSu8FTaVWvfN4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270033"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5100,"booking":{"firstname":"Keep","lastname":"Guest-74ad2877","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/5100
correlation: qa-40752b03-9bfe-43d0-b695-8de5b3f1bfb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40752b03-9bfe-43d0-b695-8de5b3f1bfb3
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-48ee9762","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}

--- response: 403 in 217 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:34 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rWn%2BDBYYD%2BCnOP%2FNsHIMOy4lOcIXYYj2%2FKbUNtTn7wA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270034"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rWn%2BDBYYD%2BCnOP%2FNsHIMOy4lOcIXYYj2%2FKbUNtTn7wA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270034"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/5100
correlation: qa-a8252c1d-abf2-4dd3-954c-a92aa9b94e36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8252c1d-abf2-4dd3-954c-a92aa9b94e36
Content-Type: application/json

--- response: 200 in 209 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:34 GMT
Etag: W/"b2-ps7CtkAWcTkERSqbyHRcpPnn6uY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rWn%2BDBYYD%2BCnOP%2FNsHIMOy4lOcIXYYj2%2FKbUNtTn7wA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270034"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rWn%2BDBYYD%2BCnOP%2FNsHIMOy4lOcIXYYj2%2FKbUNtTn7wA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270034"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-74ad2877","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-17815eef-f6e6-4c41-b60e-2e9e2855dca6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17815eef-f6e6-4c41-b60e-2e9e2855dca6
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 205 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:35 GMT
Etag: W/"1b-9KfQmexBn28P0OVfq5GimCUgNHk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270035"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270035"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/5100
correlation: qa-52693df2-0aba-4325-91a3-95a5baf50c28

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-52693df2-0aba-4325-91a3-95a5baf50c28
Content-Type: application/json

--- response: 201 in 198 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:35 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270035"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270035"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/5100
correlation: qa-9f5639ef-ec65-4a2e-a395-a327f12c9230

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f5639ef-ec65-4a2e-a395-a327f12c9230
Content-Type: application/json

--- response: 404 in 197 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:35 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270035"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Oj8iGiQAc%2FxNujY88K3HVc9bVg7MqyBYMy2lezK2bRY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270035"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
