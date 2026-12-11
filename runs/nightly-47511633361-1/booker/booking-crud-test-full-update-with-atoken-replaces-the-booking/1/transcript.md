# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 254 | `qa-bcd546fe-bb19-4e80-b47f-8504d17b6055` |
| 2 | `PUT /booking/{id}` | 200 | 218 | `qa-45155120-1c8c-4084-a663-c58d07b94971` |
| 3 | `DELETE /booking/{id}` | 201 | 232 | `qa-e0e10ee2-7379-434d-9a7b-bece03719a0d` |
| 4 | `GET /booking/{id}` | 404 | 234 | `qa-6c48d1ef-d630-43be-a535-c3da2cbe6d29` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-bcd546fe-bb19-4e80-b47f-8504d17b6055

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcd546fe-bb19-4e80-b47f-8504d17b6055
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-f6223bd7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}

--- response: 200 in 254 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:52 GMT
Etag: W/"cd-Apnb9szVmqxpTBBZFr9mDIuCicg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468032"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468032"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1504,"booking":{"firstname":"QA","lastname":"Guest-f6223bd7","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1504
correlation: qa-45155120-1c8c-4084-a663-c58d07b94971

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-45155120-1c8c-4084-a663-c58d07b94971
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-dd21f09f","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}

--- response: 200 in 218 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:52 GMT
Etag: W/"b3-27YVl2c6TVZd9df6pj7IiEWnAsg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468032"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468032"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-dd21f09f","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/1504
correlation: qa-e0e10ee2-7379-434d-9a7b-bece03719a0d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e0e10ee2-7379-434d-9a7b-bece03719a0d
Content-Type: application/json

--- response: 201 in 232 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:52 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468032"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468032"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/1504
correlation: qa-6c48d1ef-d630-43be-a535-c3da2cbe6d29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c48d1ef-d630-43be-a535-c3da2cbe6d29
Content-Type: application/json

--- response: 404 in 234 ms ---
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
