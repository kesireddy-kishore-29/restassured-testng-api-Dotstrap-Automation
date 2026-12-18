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
| 1 | `POST /booking` | 200 | 106 | `qa-b0e175c5-b375-4930-94ad-64eb7d3b8927` |
| 2 | `PATCH /booking/{id}` | 200 | 114 | `qa-4b699a2a-c703-491d-9d5f-b46939a392ff` |
| 3 | `DELETE /booking/{id}` | 201 | 115 | `qa-8a097926-81e1-455a-8feb-d67449579179` |
| 4 | `GET /booking/{id}` | 404 | 106 | `qa-21c9654a-9668-47f2-8052-218ddff8aafa` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-b0e175c5-b375-4930-94ad-64eb7d3b8927

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0e175c5-b375-4930-94ad-64eb7d3b8927
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-51368651","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}

--- response: 200 in 106 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:43 GMT
Etag: W/"d0-Gu9oxP7+2t+lRr/KprUrsEawFHk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496543"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496543"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2509,"booking":{"firstname":"Linus","lastname":"Guest-51368651","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/2509
correlation: qa-4b699a2a-c703-491d-9d5f-b46939a392ff

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-4b699a2a-c703-491d-9d5f-b46939a392ff
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 114 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:43 GMT
Etag: W/"b3-XAHH4YFcnfzBOLQzslUJNzKlAGA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496543"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496543"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-51368651","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2509
correlation: qa-8a097926-81e1-455a-8feb-d67449579179

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8a097926-81e1-455a-8feb-d67449579179
Content-Type: application/json

--- response: 201 in 115 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:43 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496543"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496543"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2509
correlation: qa-21c9654a-9668-47f2-8052-218ddff8aafa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21c9654a-9668-47f2-8052-218ddff8aafa
Content-Type: application/json

--- response: 404 in 106 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:43 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496543"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496543"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
