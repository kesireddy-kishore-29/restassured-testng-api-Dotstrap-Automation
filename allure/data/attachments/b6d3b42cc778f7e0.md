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
| 1 | `POST /booking` | 200 | 517 | `qa-3978f921-3598-475d-ab6d-27d81daa5973` |
| 2 | `PUT /booking/{id}` | 403 | 51 | `qa-b724b5fb-3975-4c57-b076-4eb859a87fba` |
| 3 | `GET /booking/{id}` | 200 | 51 | `qa-20d0ff1b-a56d-43fa-86d5-f4e639299017` |
| 4 | `POST /auth` | 200 | 39 | `qa-6934d786-5087-4682-bfcd-edd5cd6e4a27` |
| 5 | `DELETE /booking/{id}` | 201 | 35 | `qa-2c3b8af9-f391-496e-9026-54e686491c6c` |
| 6 | `GET /booking/{id}` | 404 | 40 | `qa-be2db74d-6071-4c00-950c-9feaf6dc4d11` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-3978f921-3598-475d-ab6d-27d81daa5973

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3978f921-3598-475d-ab6d-27d81daa5973
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-6e452ac1","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}

--- response: 200 in 517 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:56 GMT
Etag: W/"cf-2uGlO7JzKzyT0vBc38MRV//1c84"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=UaJTYH4KvDIyy6jwyvp7mKEhNK9SVNIN8YBhTwO2Mss%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582476"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=UaJTYH4KvDIyy6jwyvp7mKEhNK9SVNIN8YBhTwO2Mss%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582476"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3715,"booking":{"firstname":"Keep","lastname":"Guest-6e452ac1","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3715
correlation: qa-b724b5fb-3975-4c57-b076-4eb859a87fba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b724b5fb-3975-4c57-b076-4eb859a87fba
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-c244e401","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}

--- response: 403 in 51 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3715
correlation: qa-20d0ff1b-a56d-43fa-86d5-f4e639299017

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20d0ff1b-a56d-43fa-86d5-f4e639299017
Content-Type: application/json

--- response: 200 in 51 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"b2-yt0pgoHP49LeGe1A50H4686KHog"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-6e452ac1","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-6934d786-5087-4682-bfcd-edd5cd6e4a27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6934d786-5087-4682-bfcd-edd5cd6e4a27
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 39 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"1b-GrDXOnzC582LvCZyfR8I8cRQjN4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/3715
correlation: qa-2c3b8af9-f391-496e-9026-54e686491c6c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-2c3b8af9-f391-496e-9026-54e686491c6c
Content-Type: application/json

--- response: 201 in 35 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/3715
correlation: qa-be2db74d-6071-4c00-950c-9feaf6dc4d11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be2db74d-6071-4c00-950c-9feaf6dc4d11
Content-Type: application/json

--- response: 404 in 40 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
