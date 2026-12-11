# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 2 |
| Status | retried |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 196 | `qa-b44d2113-1848-4af9-ab65-96c532ec8798` |
| 2 | `PUT /booking/{id}` | 403 | 195 | `qa-13c5098e-bccf-4e08-b0d2-fa66f6098249` |
| 3 | `DELETE /booking/{id}` | 403 | 188 | `qa-79b0dd67-2b6a-4a76-b7a2-17a4f9a74623` |
| 4 | `DELETE /booking/{id}` | 403 | 189 | `qa-7a22c158-b725-4bbb-8c0f-052b76dc6980` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-b44d2113-1848-4af9-ab65-96c532ec8798

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b44d2113-1848-4af9-ab65-96c532ec8798
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-6f89a398","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 196 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"cb-fAZjmHD3Usw4Zh3TfK7eiZ9yrUA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":54,"booking":{"firstname":"QA","lastname":"Guest-6f89a398","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/54
correlation: qa-13c5098e-bccf-4e08-b0d2-fa66f6098249

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-13c5098e-bccf-4e08-b0d2-fa66f6098249
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-13e30d64","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 403 in 195 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:01 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258461"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258461"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/54
correlation: qa-79b0dd67-2b6a-4a76-b7a2-17a4f9a74623

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-79b0dd67-2b6a-4a76-b7a2-17a4f9a74623
Content-Type: application/json

--- response: 403 in 188 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:01 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258461"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258461"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/54
correlation: qa-7a22c158-b725-4bbb-8c0f-052b76dc6980

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7a22c158-b725-4bbb-8c0f-052b76dc6980
Content-Type: application/json

--- response: 403 in 189 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:01 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258461"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258461"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```
