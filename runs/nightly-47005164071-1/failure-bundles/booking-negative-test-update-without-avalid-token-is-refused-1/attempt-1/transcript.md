# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | retried |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 201 | `qa-a762772b-0b9d-4409-b359-ee257d8a451f` |
| 2 | `PUT /booking/{id}` | 403 | 197 | `qa-45779f32-515b-4872-a8ba-6b994ae1fca4` |
| 3 | `GET /booking/{id}` | 404 | 5194 | `qa-cbd03d11-e36f-4ecd-a6d9-a547721a20c6` |
| 4 | `DELETE /booking/{id}` | 403 | 192 | `qa-78a3f3c6-3b01-4e5f-a4d8-a832ad248644` |
| 5 | `DELETE /booking/{id}` | 403 | 190 | `qa-75f26e0e-cdbc-4537-9598-66e47481d8d6` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-a762772b-0b9d-4409-b359-ee257d8a451f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a762772b-0b9d-4409-b359-ee257d8a451f
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-fad8dc7d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 201 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"cf-cf9eCOAVe8uHgO9xZDA6CRUh5VA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5080,"booking":{"firstname":"Keep","lastname":"Guest-fad8dc7d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/5080
correlation: qa-45779f32-515b-4872-a8ba-6b994ae1fca4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-45779f32-515b-4872-a8ba-6b994ae1fca4
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-e58f857d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 403 in 197 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/5080
correlation: qa-cbd03d11-e36f-4ecd-a6d9-a547721a20c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbd03d11-e36f-4ecd-a6d9-a547721a20c6
Content-Type: application/json

--- response: 404 in 5194 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:58 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=BbZkONC%2FFjH%2FbDt%2F1AYJj7YQWJyiQHVaUt73m8cIFYU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258453"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=BbZkONC%2FFjH%2FbDt%2F1AYJj7YQWJyiQHVaUt73m8cIFYU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258453"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/5080
correlation: qa-78a3f3c6-3b01-4e5f-a4d8-a832ad248644

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-78a3f3c6-3b01-4e5f-a4d8-a832ad248644
Content-Type: application/json

--- response: 403 in 192 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:58 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/5080
correlation: qa-75f26e0e-cdbc-4537-9598-66e47481d8d6

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-75f26e0e-cdbc-4537-9598-66e47481d8d6
Content-Type: application/json

--- response: 403 in 190 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:58 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```
