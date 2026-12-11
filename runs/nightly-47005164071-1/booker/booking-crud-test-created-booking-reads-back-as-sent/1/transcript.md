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
| 1 | `POST /booking` | 200 | 199 | `qa-293a10e5-0a3e-4faa-ab57-f4b5a47f6976` |
| 2 | `GET /booking/{id}` | 200 | 199 | `qa-f3b913ba-cc54-4aa8-96be-e9a1a09f2ccd` |
| 3 | `POST /auth` | 200 | 201 | `qa-56989f88-21be-411d-8f25-fecf85997346` |
| 4 | `DELETE /booking/{id}` | 201 | 204 | `qa-eefcf50b-193a-4b19-b28c-0f867b720f6a` |
| 5 | `GET /booking/{id}` | 404 | 5202 | `qa-63706afd-02eb-48d2-926d-dda8c0fc0833` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-293a10e5-0a3e-4faa-ab57-f4b5a47f6976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-293a10e5-0a3e-4faa-ab57-f4b5a47f6976
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-22e6513b","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Late check-in"}

--- response: 200 in 199 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"d2-3iGaxm/7W11beKN7VqbeqLoZpds"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5075,"booking":{"firstname":"Ada","lastname":"Guest-22e6513b","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/5075
correlation: qa-f3b913ba-cc54-4aa8-96be-e9a1a09f2ccd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3b913ba-cc54-4aa8-96be-e9a1a09f2ccd
Content-Type: application/json

--- response: 200 in 199 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"b5-/r2h7iRlVvwjH/uZnOyETt6ijrE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-22e6513b","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-56989f88-21be-411d-8f25-fecf85997346

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56989f88-21be-411d-8f25-fecf85997346
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 201 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"1b-xFuhEWrHhgFgy/Kp9QXI9Mq7fDg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/5075
correlation: qa-eefcf50b-193a-4b19-b28c-0f867b720f6a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-eefcf50b-193a-4b19-b28c-0f867b720f6a
Content-Type: application/json

--- response: 201 in 204 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/5075
correlation: qa-63706afd-02eb-48d2-926d-dda8c0fc0833

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63706afd-02eb-48d2-926d-dda8c0fc0833
Content-Type: application/json

--- response: 404 in 5202 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:57 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
