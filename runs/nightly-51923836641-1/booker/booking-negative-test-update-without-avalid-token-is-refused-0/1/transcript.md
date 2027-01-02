# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 535 | `qa-bed0e597-5cb3-40e2-97d9-e48126a4a1a8` |
| 2 | `PUT /booking/{id}` | 403 | 72 | `qa-3b198826-1209-46a3-b25b-ba0e56f74b8c` |
| 3 | `GET /booking/{id}` | 200 | 76 | `qa-f2cd9d08-1fd1-4a5a-a933-593c6b4c0b98` |
| 4 | `POST /auth` | 200 | 72 | `qa-c1514300-9c22-407e-a144-dafd2959733d` |
| 5 | `DELETE /booking/{id}` | 201 | 68 | `qa-c1ef5e39-eaf0-4a58-98f2-64b22a308e05` |
| 6 | `GET /booking/{id}` | 404 | 73 | `qa-9dcb7fed-59bd-455e-bff4-8a38a75b79c5` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-bed0e597-5cb3-40e2-97d9-e48126a4a1a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bed0e597-5cb3-40e2-97d9-e48126a4a1a8
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-2c5f60a3","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}

--- response: 200 in 535 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:34 GMT
Etag: W/"cf-ZiYjWrItQrrt0GFA5uKQ3b4V+cw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=6f09Zw0YVI3oYBOR3lO9TUqd5fi2sW1S7kjbiN7bDlA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274854"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=6f09Zw0YVI3oYBOR3lO9TUqd5fi2sW1S7kjbiN7bDlA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274854"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3480,"booking":{"firstname":"Keep","lastname":"Guest-2c5f60a3","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3480
correlation: qa-3b198826-1209-46a3-b25b-ba0e56f74b8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b198826-1209-46a3-b25b-ba0e56f74b8c
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-4d1f6759","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}

--- response: 403 in 72 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:34 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=6f09Zw0YVI3oYBOR3lO9TUqd5fi2sW1S7kjbiN7bDlA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274854"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=6f09Zw0YVI3oYBOR3lO9TUqd5fi2sW1S7kjbiN7bDlA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274854"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3480
correlation: qa-f2cd9d08-1fd1-4a5a-a933-593c6b4c0b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2cd9d08-1fd1-4a5a-a933-593c6b4c0b98
Content-Type: application/json

--- response: 200 in 76 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"b2-Q+2ym1wG3a5RiX5xzuZhCy2rXw8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-2c5f60a3","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-c1514300-9c22-407e-a144-dafd2959733d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1514300-9c22-407e-a144-dafd2959733d
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 72 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"1b-In0zdHLApuqMk/pJEK25tVaWju8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/3480
correlation: qa-c1ef5e39-eaf0-4a58-98f2-64b22a308e05

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-c1ef5e39-eaf0-4a58-98f2-64b22a308e05
Content-Type: application/json

--- response: 201 in 68 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/3480
correlation: qa-9dcb7fed-59bd-455e-bff4-8a38a75b79c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dcb7fed-59bd-455e-bff4-8a38a75b79c5
Content-Type: application/json

--- response: 404 in 73 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
