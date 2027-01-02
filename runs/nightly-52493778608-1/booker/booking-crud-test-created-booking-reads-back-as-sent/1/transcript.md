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
| 1 | `POST /booking` | 200 | 203 | `qa-ed8f8ef8-4689-499b-a36c-f5570d4db532` |
| 2 | `GET /booking/{id}` | 200 | 205 | `qa-bc306b20-e202-4d4b-8754-8c48809bb313` |
| 3 | `POST /auth` | 200 | 193 | `qa-3a996278-bdce-4b24-9bec-3ef68b7f28f8` |
| 4 | `DELETE /booking/{id}` | 201 | 201 | `qa-1c2dfa31-b3ae-47a9-a81f-ca63e5d55b49` |
| 5 | `GET /booking/{id}` | 404 | 194 | `qa-b13d328f-5e64-47dc-97a1-e9022cb2c503` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-ed8f8ef8-4689-499b-a36c-f5570d4db532

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed8f8ef8-4689-499b-a36c-f5570d4db532
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-a37bf28b","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Late check-in"}

--- response: 200 in 203 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:17 GMT
Etag: W/"d2-oCfMwNV6bCFz1U5ZkfPkeeN7GuA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537457"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537457"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1741,"booking":{"firstname":"Ada","lastname":"Guest-a37bf28b","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/1741
correlation: qa-bc306b20-e202-4d4b-8754-8c48809bb313

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc306b20-e202-4d4b-8754-8c48809bb313
Content-Type: application/json

--- response: 200 in 205 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:17 GMT
Etag: W/"b5-66R1hiv32Cnm96WuOXcil7sOlaI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537457"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Mtk%2Be3Ej0wfvgGP4edSCXAdgJkZI13jOcMEPMJYOdY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537457"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-a37bf28b","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-28","checkout":"2027-01-31"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-3a996278-bdce-4b24-9bec-3ef68b7f28f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a996278-bdce-4b24-9bec-3ef68b7f28f8
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 193 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"1b-SGTCaInB/2+FYX8m/U3pVQHpGbc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/1741
correlation: qa-1c2dfa31-b3ae-47a9-a81f-ca63e5d55b49

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1c2dfa31-b3ae-47a9-a81f-ca63e5d55b49
Content-Type: application/json

--- response: 201 in 201 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/1741
correlation: qa-b13d328f-5e64-47dc-97a1-e9022cb2c503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b13d328f-5e64-47dc-97a1-e9022cb2c503
Content-Type: application/json

--- response: 404 in 194 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 29 Dec 2026 09:44:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798537458"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=7iCDQrchOAOQhnn3vR8OifZaPdjW8%2BwHfU4%2FBVN9gYY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798537458"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
