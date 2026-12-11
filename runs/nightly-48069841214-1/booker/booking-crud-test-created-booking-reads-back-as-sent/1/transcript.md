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
| 1 | `POST /booking` | 200 | 179 | `qa-6a873fdf-26ef-4ee8-97ef-d7454cc5b27c` |
| 2 | `GET /booking/{id}` | 200 | 180 | `qa-0246fab3-d80a-48ee-9e40-bba70109757d` |
| 3 | `POST /auth` | 200 | 180 | `qa-b5d1d8a0-bb6b-4877-a0ac-9d9e8a64834c` |
| 4 | `DELETE /booking/{id}` | 201 | 181 | `qa-7f0440e9-4f3e-4a7a-9c94-aac5be13f5db` |
| 5 | `GET /booking/{id}` | 404 | 207 | `qa-0fdbf0a3-c1a1-4fd0-a457-6c3c2ae137b8` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6a873fdf-26ef-4ee8-97ef-d7454cc5b27c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a873fdf-26ef-4ee8-97ef-d7454cc5b27c
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-d9d0da26","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Late check-in"}

--- response: 200 in 179 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"d2-9Nb4ZotdTdh8579ryDoqDSpUsd8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2256,"booking":{"firstname":"Ada","lastname":"Guest-d9d0da26","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/2256
correlation: qa-0246fab3-d80a-48ee-9e40-bba70109757d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0246fab3-d80a-48ee-9e40-bba70109757d
Content-Type: application/json

--- response: 200 in 180 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"b5-K6QaxFkvn6XtZJG9ucd6QOsNP60"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-d9d0da26","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-07","checkout":"2027-01-10"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-b5d1d8a0-bb6b-4877-a0ac-9d9e8a64834c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5d1d8a0-bb6b-4877-a0ac-9d9e8a64834c
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 180 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"1b-K8bzn166ICACzxQ7WR2bYP5vXUs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2256
correlation: qa-7f0440e9-4f3e-4a7a-9c94-aac5be13f5db

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7f0440e9-4f3e-4a7a-9c94-aac5be13f5db
Content-Type: application/json

--- response: 201 in 181 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2256
correlation: qa-0fdbf0a3-c1a1-4fd0-a457-6c3c2ae137b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fdbf0a3-c1a1-4fd0-a457-6c3c2ae137b8
Content-Type: application/json

--- response: 404 in 207 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 08 Dec 2026 13:25:17 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796736317"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=P1iVdtPMDa9emJ37mOPxum%2FLq3yHNNykubxWxSAzMc0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796736317"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
