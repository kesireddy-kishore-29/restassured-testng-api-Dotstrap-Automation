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
| 1 | `POST /booking` | 200 | 254 | `qa-ac1bc407-4701-482e-8d92-7b6f3b503540` |
| 2 | `DELETE /booking/{id}` | 201 | 234 | `qa-d22ed24e-92c5-41ca-9176-c21f87cd6182` |
| 3 | `GET /booking/{id}` | 404 | 256 | `qa-801d4c6e-8f9e-420f-930e-4312d2cb1dd0` |
| 4 | `GET /booking/{id}` | 404 | 259 | `qa-90f73a92-0159-4045-9abe-edbfe3d28c02` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-ac1bc407-4701-482e-8d92-7b6f3b503540

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac1bc407-4701-482e-8d92-7b6f3b503540
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-9907bd21","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}

--- response: 200 in 254 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:51 GMT
Etag: W/"cd-4bbiTUD5dAJraqp7M/M/nz/KGXc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468031"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468031"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1500,"booking":{"firstname":"QA","lastname":"Guest-9907bd21","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/1500
correlation: qa-d22ed24e-92c5-41ca-9176-c21f87cd6182

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d22ed24e-92c5-41ca-9176-c21f87cd6182
Content-Type: application/json

--- response: 201 in 234 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:51 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468031"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468031"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1500
correlation: qa-801d4c6e-8f9e-420f-930e-4312d2cb1dd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-801d4c6e-8f9e-420f-930e-4312d2cb1dd0
Content-Type: application/json

--- response: 404 in 256 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:51 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468031"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468031"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1500
correlation: qa-90f73a92-0159-4045-9abe-edbfe3d28c02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90f73a92-0159-4045-9abe-edbfe3d28c02
Content-Type: application/json

--- response: 404 in 259 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:52 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468032"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468032"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
