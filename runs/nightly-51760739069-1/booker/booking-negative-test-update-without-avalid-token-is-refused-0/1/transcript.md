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
| 1 | `POST /booking` | 200 | 631 | `qa-bb5dab85-94e7-4ada-8e26-32539c9151e4` |
| 2 | `PUT /booking/{id}` | 403 | 114 | `qa-2f7b7252-3645-482f-8df4-1e592b218f90` |
| 3 | `GET /booking/{id}` | 200 | 116 | `qa-5e3e8907-95f4-4351-bc0f-2bc98b3f2aa5` |
| 4 | `POST /auth` | 200 | 98 | `qa-c2d59841-e85c-4cc2-9c1f-e0e65e81fabc` |
| 5 | `DELETE /booking/{id}` | 201 | 110 | `qa-251987f7-8117-49b9-b201-d81b06361584` |
| 6 | `GET /booking/{id}` | 404 | 109 | `qa-7227b9b9-acc3-459f-9cd4-5ae2a0b31d4f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-bb5dab85-94e7-4ada-8e26-32539c9151e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb5dab85-94e7-4ada-8e26-32539c9151e4
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-f3d379f0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}

--- response: 200 in 631 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:06 GMT
Etag: W/"cd-pO9nBGHnrjAaj+LPvaU/mIasr8Y"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zAqUlpiS715a2j0czCLX0dhY91EeiHePBXcQa8xWKqg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189866"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zAqUlpiS715a2j0czCLX0dhY91EeiHePBXcQa8xWKqg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189866"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":81,"booking":{"firstname":"Keep","lastname":"Guest-f3d379f0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/81
correlation: qa-2f7b7252-3645-482f-8df4-1e592b218f90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f7b7252-3645-482f-8df4-1e592b218f90
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-73ad48f4","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}

--- response: 403 in 114 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:06 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zAqUlpiS715a2j0czCLX0dhY91EeiHePBXcQa8xWKqg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189866"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zAqUlpiS715a2j0czCLX0dhY91EeiHePBXcQa8xWKqg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189866"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/81
correlation: qa-5e3e8907-95f4-4351-bc0f-2bc98b3f2aa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e3e8907-95f4-4351-bc0f-2bc98b3f2aa5
Content-Type: application/json

--- response: 200 in 116 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:06 GMT
Etag: W/"b2-+J5pLFo1vNfiaOibJX9lozkX+u0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=zAqUlpiS715a2j0czCLX0dhY91EeiHePBXcQa8xWKqg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189866"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=zAqUlpiS715a2j0czCLX0dhY91EeiHePBXcQa8xWKqg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189866"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-f3d379f0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-c2d59841-e85c-4cc2-9c1f-e0e65e81fabc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2d59841-e85c-4cc2-9c1f-e0e65e81fabc
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 98 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"1b-HzgB8dj6x4GkmR+CV8/wADJAgw0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/81
correlation: qa-251987f7-8117-49b9-b201-d81b06361584

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-251987f7-8117-49b9-b201-d81b06361584
Content-Type: application/json

--- response: 201 in 110 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/81
correlation: qa-7227b9b9-acc3-459f-9cd4-5ae2a0b31d4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7227b9b9-acc3-459f-9cd4-5ae2a0b31d4f
Content-Type: application/json

--- response: 404 in 109 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
