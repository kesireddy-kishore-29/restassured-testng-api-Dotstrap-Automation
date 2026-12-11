# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 214 | `qa-fd369e1c-cf99-49e4-b49b-995d84f1f42b` |
| 2 | `PATCH /booking/{id}` | 200 | 257 | `qa-c886c06a-8022-49c8-ac7f-43e09ff0c46c` |
| 3 | `DELETE /booking/{id}` | 201 | 217 | `qa-a71f26c4-18ff-45a1-b9f3-7291c971f068` |
| 4 | `GET /booking/{id}` | 404 | 256 | `qa-d2429be5-b945-4bfa-b16a-e9c15d7ec990` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-fd369e1c-cf99-49e4-b49b-995d84f1f42b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd369e1c-cf99-49e4-b49b-995d84f1f42b
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-bcd29553","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}

--- response: 200 in 214 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:52 GMT
Etag: W/"d0-2ePkPCjiTh0AxjdQHMxSmJbYiDc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468032"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468032"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1507,"booking":{"firstname":"Linus","lastname":"Guest-bcd29553","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/1507
correlation: qa-c886c06a-8022-49c8-ac7f-43e09ff0c46c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-c886c06a-8022-49c8-ac7f-43e09ff0c46c
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 257 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:52 GMT
Etag: W/"b3-SfoBry2Az4hFazCM52UDcJ2WsYA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468032"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=RWfucWDEaDquzm44J5VdikqmU1LRwzkuL6H0QE8G6X0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468032"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-bcd29553","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/1507
correlation: qa-a71f26c4-18ff-45a1-b9f3-7291c971f068

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-a71f26c4-18ff-45a1-b9f3-7291c971f068
Content-Type: application/json

--- response: 201 in 217 ms ---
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
#4 GET https://restful-booker.herokuapp.com/booking/1507
correlation: qa-d2429be5-b945-4bfa-b16a-e9c15d7ec990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2429be5-b945-4bfa-b16a-e9c15d7ec990
Content-Type: application/json

--- response: 404 in 256 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:53 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fEHTnSX9FFwT2e%2B97qdv%2FSNzULqKkXj3wU8sXy0iPB4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468033"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fEHTnSX9FFwT2e%2B97qdv%2FSNzULqKkXj3wU8sXy0iPB4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468033"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
