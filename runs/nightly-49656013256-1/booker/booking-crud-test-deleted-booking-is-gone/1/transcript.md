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
| 1 | `POST /booking` | 200 | 190 | `qa-c22f1afb-cf62-460f-a2ea-13b8c5f76d57` |
| 2 | `DELETE /booking/{id}` | 201 | 204 | `qa-a1e44348-7d9c-4b62-8b6c-e8480a23b7b5` |
| 3 | `GET /booking/{id}` | 404 | 196 | `qa-0650e59f-ada4-402c-a2e6-483a9898df45` |
| 4 | `GET /booking/{id}` | 404 | 193 | `qa-08e436c1-0a1b-4536-a281-c9b4333929b5` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-c22f1afb-cf62-460f-a2ea-13b8c5f76d57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c22f1afb-cf62-460f-a2ea-13b8c5f76d57
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-de369dd1","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}

--- response: 200 in 190 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"cd-4Kupx6PnmFPQFBkg45srC87bkfg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4976,"booking":{"firstname":"QA","lastname":"Guest-de369dd1","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-14","checkout":"2027-01-17"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/4976
correlation: qa-a1e44348-7d9c-4b62-8b6c-e8480a23b7b5

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a1e44348-7d9c-4b62-8b6c-e8480a23b7b5
Content-Type: application/json

--- response: 201 in 204 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4976
correlation: qa-0650e59f-ada4-402c-a2e6-483a9898df45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0650e59f-ada4-402c-a2e6-483a9898df45
Content-Type: application/json

--- response: 404 in 196 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4976
correlation: qa-08e436c1-0a1b-4536-a281-c9b4333929b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08e436c1-0a1b-4536-a281-c9b4333929b5
Content-Type: application/json

--- response: 404 in 193 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 15 Dec 2026 21:50:30 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797371430"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=F1CRx7JoTzYh%2BHzOysdn5Tv56zsHFCiap3DY96iLaqk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797371430"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
