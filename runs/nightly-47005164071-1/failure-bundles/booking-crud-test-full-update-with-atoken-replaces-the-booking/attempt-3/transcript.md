# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 3 |
| Status | failed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 190 | `qa-0a6e8dea-e976-406f-bcd4-4300e2a9f6bf` |
| 2 | `PUT /booking/{id}` | 403 | 192 | `qa-be2ef99e-3b71-4d52-8204-44928b0e9818` |
| 3 | `DELETE /booking/{id}` | 403 | 190 | `qa-663c5d96-f64a-4edd-b4a6-dfae828b76c0` |
| 4 | `DELETE /booking/{id}` | 403 | 191 | `qa-7b947699-52dd-4c4c-ac99-5abd153fa16c` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-0a6e8dea-e976-406f-bcd4-4300e2a9f6bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a6e8dea-e976-406f-bcd4-4300e2a9f6bf
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-5a4af0be","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 190 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:01 GMT
Etag: W/"cb-hQcCS547XQaUfGxJ6Zs1w4hT+Ps"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258461"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258461"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":64,"booking":{"firstname":"QA","lastname":"Guest-5a4af0be","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/64
correlation: qa-be2ef99e-3b71-4d52-8204-44928b0e9818

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-be2ef99e-3b71-4d52-8204-44928b0e9818
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-11a205f9","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 403 in 192 ms ---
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
#3 DELETE https://restful-booker.herokuapp.com/booking/64
correlation: qa-663c5d96-f64a-4edd-b4a6-dfae828b76c0

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-663c5d96-f64a-4edd-b4a6-dfae828b76c0
Content-Type: application/json

--- response: 403 in 190 ms ---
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
#4 DELETE https://restful-booker.herokuapp.com/booking/64
correlation: qa-7b947699-52dd-4c4c-ac99-5abd153fa16c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7b947699-52dd-4c4c-ac99-5abd153fa16c
Content-Type: application/json

--- response: 403 in 191 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:02 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258462"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258462"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```
