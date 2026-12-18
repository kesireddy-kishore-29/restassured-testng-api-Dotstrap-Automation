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
| 1 | `POST /booking` | 200 | 39 | `qa-82b9dac2-b859-4c8f-9f81-59b7565b88f7` |
| 2 | `PATCH /booking/{id}` | 200 | 34 | `qa-52e48086-a606-4f93-a9b4-8dd0a55ecaef` |
| 3 | `DELETE /booking/{id}` | 201 | 35 | `qa-5f909965-0ce0-4ab6-be9d-928d694c3408` |
| 4 | `GET /booking/{id}` | 404 | 34 | `qa-2110ce84-e5f1-4cc3-a031-e77948a3d86f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-82b9dac2-b859-4c8f-9f81-59b7565b88f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82b9dac2-b859-4c8f-9f81-59b7565b88f7
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-551b78de","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}

--- response: 200 in 39 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:44 GMT
Etag: W/"d0-jhyeu+VvZ7bteJEBkgSbkbODcDk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428084"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428084"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2023,"booking":{"firstname":"Linus","lastname":"Guest-551b78de","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/2023
correlation: qa-52e48086-a606-4f93-a9b4-8dd0a55ecaef

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-52e48086-a606-4f93-a9b4-8dd0a55ecaef
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 34 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Wed, 16 Dec 2026 13:34:44 GMT
Etag: W/"b3-/N9DU4M9gTU8WSZJU73GBV6I8rI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797428084"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=nuBAATNgWtX%2BWaczX2BCdscGVY%2BoKDsxRWVQO9mDC5E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797428084"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-551b78de","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-15","checkout":"2027-01-18"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2023
correlation: qa-5f909965-0ce0-4ab6-be9d-928d694c3408

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-5f909965-0ce0-4ab6-be9d-928d694c3408
Content-Type: application/json

--- response: 201 in 35 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2023
correlation: qa-2110ce84-e5f1-4cc3-a031-e77948a3d86f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2110ce84-e5f1-4cc3-a031-e77948a3d86f
Content-Type: application/json

--- response: 404 in 34 ms ---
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
