# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 105 | `qa-7f669ebd-ea0f-4b03-b550-d187b22a24dd` |
| 2 | `PUT /booking/{id}` | 403 | 106 | `qa-edcda762-b627-4ed6-9fbb-d74491701197` |
| 3 | `GET /booking/{id}` | 200 | 113 | `qa-9838f232-3e78-4c66-a2b8-7685f37958e1` |
| 4 | `DELETE /booking/{id}` | 201 | 101 | `qa-7ed13685-f851-4f12-84c2-5f59b35336d9` |
| 5 | `GET /booking/{id}` | 404 | 97 | `qa-caf49da7-ee02-490d-829b-282bcd63f166` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-7f669ebd-ea0f-4b03-b550-d187b22a24dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f669ebd-ea0f-4b03-b550-d187b22a24dd
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-e7e5aeeb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 105 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"cf-/dX0FuXvSUe+wdjmhlcB7IkvkaA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2147,"booking":{"firstname":"Keep","lastname":"Guest-e7e5aeeb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2147
correlation: qa-edcda762-b627-4ed6-9fbb-d74491701197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edcda762-b627-4ed6-9fbb-d74491701197
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-0a2c8797","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}

--- response: 403 in 106 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:05 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797305"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=52CNBHuqltiYjkiQ6gvSy2UKVnr94uSdx6E4TkvSGeI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797305"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2147
correlation: qa-9838f232-3e78-4c66-a2b8-7685f37958e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9838f232-3e78-4c66-a2b8-7685f37958e1
Content-Type: application/json

--- response: 200 in 113 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:06 GMT
Etag: W/"b2-YBlxGBUrkx6OEEH10BCV3wHCS30"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797306"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797306"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-e7e5aeeb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-31","checkout":"2027-02-03"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2147
correlation: qa-7ed13685-f851-4f12-84c2-5f59b35336d9

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7ed13685-f851-4f12-84c2-5f59b35336d9
Content-Type: application/json

--- response: 201 in 101 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:06 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797306"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797306"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2147
correlation: qa-caf49da7-ee02-490d-829b-282bcd63f166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caf49da7-ee02-490d-829b-282bcd63f166
Content-Type: application/json

--- response: 404 in 97 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 01 Jan 2027 09:55:06 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798797306"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=b5fthFqyoQQ10LcCvOGetPhm0jSMlwDhwcqVKLt5cQA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798797306"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
