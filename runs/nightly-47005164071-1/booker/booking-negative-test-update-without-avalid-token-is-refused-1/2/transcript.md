# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 2 |
| Status | retried |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 192 | `qa-90c0c455-bf01-463f-a135-7704f1a1cea0` |
| 2 | `PUT /booking/{id}` | 403 | 202 | `qa-29c1ae41-81ce-47f0-b568-a52637b7839b` |
| 3 | `GET /booking/{id}` | 200 | 192 | `qa-123b332a-e4ea-4663-a2f3-d76c71c8c161` |
| 4 | `DELETE /booking/{id}` | 403 | 191 | `qa-534ccf57-0681-41a1-a1ef-2d827541a459` |
| 5 | `DELETE /booking/{id}` | 403 | 191 | `qa-5e808448-5e76-44fe-b4ae-c99a693dd3f9` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-90c0c455-bf01-463f-a135-7704f1a1cea0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90c0c455-bf01-463f-a135-7704f1a1cea0
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-39644a0c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 192 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:58 GMT
Etag: W/"cd-GBIYhUeXtlJMEF4y/rJ6ucqZMJg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":23,"booking":{"firstname":"Keep","lastname":"Guest-39644a0c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/23
correlation: qa-29c1ae41-81ce-47f0-b568-a52637b7839b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-29c1ae41-81ce-47f0-b568-a52637b7839b
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-fe469ccc","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 403 in 202 ms ---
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

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/23
correlation: qa-123b332a-e4ea-4663-a2f3-d76c71c8c161

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-123b332a-e4ea-4663-a2f3-d76c71c8c161
Content-Type: application/json

--- response: 200 in 192 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:59 GMT
Etag: W/"b2-6RGBIPR+EFJ+IYU/oxFqRZiOqQE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-39644a0c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/23
correlation: qa-534ccf57-0681-41a1-a1ef-2d827541a459

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-534ccf57-0681-41a1-a1ef-2d827541a459
Content-Type: application/json

--- response: 403 in 191 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:59 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/23
correlation: qa-5e808448-5e76-44fe-b4ae-c99a693dd3f9

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-5e808448-5e76-44fe-b4ae-c99a693dd3f9
Content-Type: application/json

--- response: 403 in 191 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:59 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```
