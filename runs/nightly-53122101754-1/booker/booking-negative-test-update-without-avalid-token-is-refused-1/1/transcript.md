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
| 1 | `POST /booking` | 200 | 100 | `qa-6e9a4cb4-3a1c-4f97-b4b6-97168f484dc2` |
| 2 | `PUT /booking/{id}` | 403 | 108 | `qa-7528f2bf-91df-41c2-b3d8-71f6865f337a` |
| 3 | `GET /booking/{id}` | 200 | 113 | `qa-fc6bb08b-6a64-4c3d-929b-17584b8c47fb` |
| 4 | `DELETE /booking/{id}` | 201 | 107 | `qa-74b5388d-f78b-4f7e-99a4-29b2c09df131` |
| 5 | `GET /booking/{id}` | 404 | 105 | `qa-9f883206-a848-464a-904e-4c9f32d4e8a1` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6e9a4cb4-3a1c-4f97-b4b6-97168f484dc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e9a4cb4-3a1c-4f97-b4b6-97168f484dc2
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-52f582f7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 100 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:06 GMT
Etag: W/"cf-FjGbX4e56dlS/W7wa4hpY1OxVFw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797306"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797306"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2157,"booking":{"firstname":"Keep","lastname":"Guest-52f582f7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2157
correlation: qa-7528f2bf-91df-41c2-b3d8-71f6865f337a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7528f2bf-91df-41c2-b3d8-71f6865f337a
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-b58d1eae","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}

--- response: 403 in 108 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:06 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797306"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797306"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2157
correlation: qa-fc6bb08b-6a64-4c3d-929b-17584b8c47fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc6bb08b-6a64-4c3d-929b-17584b8c47fb
Content-Type: application/json

--- response: 200 in 113 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:07 GMT
Etag: W/"b2-il6tdBqJmgES9/IFQU7t3KuswIM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DZGRt4UnTfhjy%2BwZn2H86FNY7UXtuVd3GsOuxkJdfZ4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797307"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DZGRt4UnTfhjy%2BwZn2H86FNY7UXtuVd3GsOuxkJdfZ4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797307"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-52f582f7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2157
correlation: qa-74b5388d-f78b-4f7e-99a4-29b2c09df131

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-74b5388d-f78b-4f7e-99a4-29b2c09df131
Content-Type: application/json

--- response: 201 in 107 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:07 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DZGRt4UnTfhjy%2BwZn2H86FNY7UXtuVd3GsOuxkJdfZ4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797307"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DZGRt4UnTfhjy%2BwZn2H86FNY7UXtuVd3GsOuxkJdfZ4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797307"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2157
correlation: qa-9f883206-a848-464a-904e-4c9f32d4e8a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f883206-a848-464a-904e-4c9f32d4e8a1
Content-Type: application/json

--- response: 404 in 105 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:07 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=DZGRt4UnTfhjy%2BwZn2H86FNY7UXtuVd3GsOuxkJdfZ4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797307"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=DZGRt4UnTfhjy%2BwZn2H86FNY7UXtuVd3GsOuxkJdfZ4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797307"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
