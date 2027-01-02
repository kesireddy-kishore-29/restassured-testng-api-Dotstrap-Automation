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
| 1 | `POST /booking` | 200 | 656 | `qa-76b617de-81a9-4289-88f4-671c7ef8d95c` |
| 2 | `PUT /booking/{id}` | 403 | 260 | `qa-dc2e2a88-a23e-4ae0-bb7a-462e216ec5e0` |
| 3 | `GET /booking/{id}` | 200 | 246 | `qa-53a0e63b-ab6a-4804-8c94-3ce722e367d1` |
| 4 | `POST /auth` | 200 | 267 | `qa-1e28482e-26c6-4de8-ad3c-6b899e2a687d` |
| 5 | `DELETE /booking/{id}` | 201 | 265 | `qa-a82b4043-aa0e-44f1-8f86-b5496dbe3a17` |
| 6 | `GET /booking/{id}` | 404 | 225 | `qa-31a06ccf-8c20-4720-aa09-b4f016909063` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-76b617de-81a9-4289-88f4-671c7ef8d95c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76b617de-81a9-4289-88f4-671c7ef8d95c
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-73aa1107","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}

--- response: 200 in 656 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:10 GMT
Etag: W/"cd-BAEySJzEVHAUN57tURQHBBTzv4c"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=M4raUtUHOOR6wZD6XLzyzh6%2BdscmC5ASSYm9FMs0ego%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623070"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=M4raUtUHOOR6wZD6XLzyzh6%2BdscmC5ASSYm9FMs0ego%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623070"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":46,"booking":{"firstname":"Keep","lastname":"Guest-73aa1107","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/46
correlation: qa-dc2e2a88-a23e-4ae0-bb7a-462e216ec5e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc2e2a88-a23e-4ae0-bb7a-462e216ec5e0
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-340f98a5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}

--- response: 403 in 260 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:10 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=M4raUtUHOOR6wZD6XLzyzh6%2BdscmC5ASSYm9FMs0ego%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623070"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=M4raUtUHOOR6wZD6XLzyzh6%2BdscmC5ASSYm9FMs0ego%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623070"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/46
correlation: qa-53a0e63b-ab6a-4804-8c94-3ce722e367d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53a0e63b-ab6a-4804-8c94-3ce722e367d1
Content-Type: application/json

--- response: 200 in 246 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:11 GMT
Etag: W/"b2-c8YaD/LoKYDOH1INwlq6uCKKNto"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623071"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623071"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-73aa1107","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-1e28482e-26c6-4de8-ad3c-6b899e2a687d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e28482e-26c6-4de8-ad3c-6b899e2a687d
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 267 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:11 GMT
Etag: W/"1b-9+Sdc+S6+nBOann6xAoeGbM0Xkg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623071"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623071"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/46
correlation: qa-a82b4043-aa0e-44f1-8f86-b5496dbe3a17

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a82b4043-aa0e-44f1-8f86-b5496dbe3a17
Content-Type: application/json

--- response: 201 in 265 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:11 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623071"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=AwlwdhUHXyT0bv42AMaRazCeDFTYSdpNeEH5Ry1ng1M%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623071"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/46
correlation: qa-31a06ccf-8c20-4720-aa09-b4f016909063

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31a06ccf-8c20-4720-aa09-b4f016909063
Content-Type: application/json

--- response: 404 in 225 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:12 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623072"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=W0B43EZXAb5%2BKrY4WjXpl%2BQFm%2FZWarwd1aN8ndSGbXc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623072"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
