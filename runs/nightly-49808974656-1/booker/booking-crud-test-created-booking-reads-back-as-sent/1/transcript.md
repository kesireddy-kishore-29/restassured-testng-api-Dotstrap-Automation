# Transcript: A created booking reads back exactly as sent

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#createdBookingReadsBackAsSent` |
| Features | FEAT-BOOK-01, FEAT-BOOK-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 50 | `qa-82ee978d-bd38-445a-88e4-44bdc563b7da` |
| 2 | `GET /booking/{id}` | 200 | 46 | `qa-dc307bcc-1c8a-4eb4-9680-51b7e008752f` |
| 3 | `POST /auth` | 200 | 38 | `qa-11ee1de9-f887-4b14-9684-2b8d96227cc4` |
| 4 | `DELETE /booking/{id}` | 201 | 41 | `qa-346ac248-36ab-4768-8c1c-52da404f39d0` |
| 5 | `GET /booking/{id}` | 404 | 41 | `qa-2921ae0d-cd73-4a01-81a3-382a76f59ffe` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-82ee978d-bd38-445a-88e4-44bdc563b7da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82ee978d-bd38-445a-88e4-44bdc563b7da
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-b80c9559","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Late check-in"}

--- response: 200 in 50 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"d2-f2wW8A+1bfjX9dZyoeSfklTuAjU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2013,"booking":{"firstname":"Ada","lastname":"Guest-b80c9559","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/2013
correlation: qa-dc307bcc-1c8a-4eb4-9680-51b7e008752f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc307bcc-1c8a-4eb4-9680-51b7e008752f
Content-Type: application/json

--- response: 200 in 46 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"b5-JpfFN2l2GJ9FDEGz5bop0Ij3qGM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-b80c9559","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-11ee1de9-f887-4b14-9684-2b8d96227cc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11ee1de9-f887-4b14-9684-2b8d96227cc4
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 38 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"1b-BG/pfvJGgM4VmDJ3UcLb+oArNE8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2013
correlation: qa-346ac248-36ab-4768-8c1c-52da404f39d0

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-346ac248-36ab-4768-8c1c-52da404f39d0
Content-Type: application/json

--- response: 201 in 41 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2013
correlation: qa-2921ae0d-cd73-4a01-81a3-382a76f59ffe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2921ae0d-cd73-4a01-81a3-382a76f59ffe
Content-Type: application/json

--- response: 404 in 41 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
