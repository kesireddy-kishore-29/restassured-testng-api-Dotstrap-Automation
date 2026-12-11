# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | retried |
| Calls | 3 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 202 | `qa-b8fefc65-0fde-4507-b261-08352d9c2f97` |
| 2 | `DELETE /booking/{id}` | 403 | 193 | `qa-600c8bd0-53f1-467b-8854-f2cbc7095d7c` |
| 3 | `DELETE /booking/{id}` | 403 | 198 | `qa-ac786df2-486f-485b-b879-f5199a596046` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-b8fefc65-0fde-4507-b261-08352d9c2f97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8fefc65-0fde-4507-b261-08352d9c2f97
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-31b74e3c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 202 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:58 GMT
Etag: W/"cb-wRQdQsRE1MI17f5IEZ/y1SZVOUM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":14,"booking":{"firstname":"QA","lastname":"Guest-31b74e3c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/14
correlation: qa-600c8bd0-53f1-467b-8854-f2cbc7095d7c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-600c8bd0-53f1-467b-8854-f2cbc7095d7c
Content-Type: application/json

--- response: 403 in 193 ms ---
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

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/14
correlation: qa-ac786df2-486f-485b-b879-f5199a596046

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ac786df2-486f-485b-b879-f5199a596046
Content-Type: application/json

--- response: 403 in 198 ms ---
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
