# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 2 |
| Status | retried |
| Calls | 3 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 190 | `qa-25bcfdaf-f738-4d75-9b33-ebba2963b465` |
| 2 | `DELETE /booking/{id}` | 403 | 199 | `qa-7096dcdd-8008-41ef-9e03-b0fb0a03e459` |
| 3 | `DELETE /booking/{id}` | 403 | 192 | `qa-978fdb59-40a4-4acc-8200-b6114a1529fb` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-25bcfdaf-f738-4d75-9b33-ebba2963b465

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25bcfdaf-f738-4d75-9b33-ebba2963b465
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-70c4cd99","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 190 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:58 GMT
Etag: W/"cb-IhkZs26hvTSN4wpYJdCOhWZNkh0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W7CijpGlD7i8QObKydVLaLzIoBDAcjnh1qkhSVnVaO8%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":25,"booking":{"firstname":"QA","lastname":"Guest-70c4cd99","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/25
correlation: qa-7096dcdd-8008-41ef-9e03-b0fb0a03e459

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7096dcdd-8008-41ef-9e03-b0fb0a03e459
Content-Type: application/json

--- response: 403 in 199 ms ---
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
#3 DELETE https://restful-booker.herokuapp.com/booking/25
correlation: qa-978fdb59-40a4-4acc-8200-b6114a1529fb

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-978fdb59-40a4-4acc-8200-b6114a1529fb
Content-Type: application/json

--- response: 403 in 192 ms ---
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
