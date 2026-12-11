# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 3 |
| Status | failed |
| Calls | 3 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 198 | `qa-df0ee56d-d457-4672-abaf-9fc2a72679d5` |
| 2 | `DELETE /booking/{id}` | 403 | 188 | `qa-96b277c6-308e-44c6-b74f-3accceb1e224` |
| 3 | `DELETE /booking/{id}` | 403 | 196 | `qa-239fc160-76d6-4c57-8b03-0302ad81e61b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-df0ee56d-d457-4672-abaf-9fc2a72679d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df0ee56d-d457-4672-abaf-9fc2a72679d5
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-52c20ba5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 198 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:59 GMT
Etag: W/"cb-EIcVGA/RLr18XPJzPKS8P4okBIg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":34,"booking":{"firstname":"QA","lastname":"Guest-52c20ba5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/34
correlation: qa-96b277c6-308e-44c6-b74f-3accceb1e224

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-96b277c6-308e-44c6-b74f-3accceb1e224
Content-Type: application/json

--- response: 403 in 188 ms ---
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

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/34
correlation: qa-239fc160-76d6-4c57-8b03-0302ad81e61b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-239fc160-76d6-4c57-8b03-0302ad81e61b
Content-Type: application/json

--- response: 403 in 196 ms ---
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
