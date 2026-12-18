# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 38 | `qa-87644b2c-e801-4974-ab07-b4510ed15280` |
| 2 | `DELETE /booking/{id}` | 201 | 41 | `qa-fe556df9-aaf9-44ab-9cf6-a26469bbb7fb` |
| 3 | `GET /booking/{id}` | 404 | 35 | `qa-db0f8416-b0da-4a4e-980d-cf42edac0825` |
| 4 | `GET /booking/{id}` | 404 | 40 | `qa-9b86150b-277f-4f5b-853b-b16ec3f392eb` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-87644b2c-e801-4974-ab07-b4510ed15280

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87644b2c-e801-4974-ab07-b4510ed15280
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-02da5581","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}

--- response: 200 in 38 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:43 GMT
Etag: W/"cd-YoLUVcCo+e+VNJQ1bzz+/1+89Q8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428083"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=n2zkLO%2F1yPFGsoL3WcBvbIRlcPatFOZxobAeqf7ruDU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428083"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2019,"booking":{"firstname":"QA","lastname":"Guest-02da5581","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/2019
correlation: qa-fe556df9-aaf9-44ab-9cf6-a26469bbb7fb

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-fe556df9-aaf9-44ab-9cf6-a26469bbb7fb
Content-Type: application/json

--- response: 201 in 41 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:44 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428084"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428084"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2019
correlation: qa-db0f8416-b0da-4a4e-980d-cf42edac0825

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db0f8416-b0da-4a4e-980d-cf42edac0825
Content-Type: application/json

--- response: 404 in 35 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:44 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428084"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428084"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2019
correlation: qa-9b86150b-277f-4f5b-853b-b16ec3f392eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b86150b-277f-4f5b-853b-b16ec3f392eb
Content-Type: application/json

--- response: 404 in 40 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:44 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428084"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428084"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
