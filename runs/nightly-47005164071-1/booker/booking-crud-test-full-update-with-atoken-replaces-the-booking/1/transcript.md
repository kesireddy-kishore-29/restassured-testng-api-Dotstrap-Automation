# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | retried |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 189 | `qa-30b8f075-c803-4380-959f-11fdb296b940` |
| 2 | `PUT /booking/{id}` | 403 | 191 | `qa-5f589887-311b-4da3-a62c-02096543eea8` |
| 3 | `DELETE /booking/{id}` | 403 | 192 | `qa-f42dfd11-1011-4f57-a42e-cef7352ee1fc` |
| 4 | `DELETE /booking/{id}` | 403 | 206 | `qa-a4d928be-e948-4da2-ac52-31b99d5e7c44` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-30b8f075-c803-4380-959f-11fdb296b940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30b8f075-c803-4380-959f-11fdb296b940
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-8a8d47a7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 189 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:59 GMT
Etag: W/"cb-Gf2s1xvqyQw1o5xSlu8AeJt9Qkc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258459"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=uyH2I5KWni2b0ye6lUYmIvN1LY3cmS4dH%2FTTenVE6zw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258459"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":41,"booking":{"firstname":"QA","lastname":"Guest-8a8d47a7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/41
correlation: qa-5f589887-311b-4da3-a62c-02096543eea8

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-5f589887-311b-4da3-a62c-02096543eea8
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-99c65d3b","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 403 in 191 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/41
correlation: qa-f42dfd11-1011-4f57-a42e-cef7352ee1fc

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-f42dfd11-1011-4f57-a42e-cef7352ee1fc
Content-Type: application/json

--- response: 403 in 192 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/41
correlation: qa-a4d928be-e948-4da2-ac52-31b99d5e7c44

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a4d928be-e948-4da2-ac52-31b99d5e7c44
Content-Type: application/json

--- response: 403 in 206 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```
