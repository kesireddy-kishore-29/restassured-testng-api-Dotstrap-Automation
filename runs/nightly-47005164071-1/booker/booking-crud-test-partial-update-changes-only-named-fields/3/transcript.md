# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 3 |
| Status | failed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 198 | `qa-fbd6a273-b54b-4b1e-8f41-0186913cff14` |
| 2 | `PATCH /booking/{id}` | 403 | 196 | `qa-5ccb36c0-d047-4764-89ab-a491221eb3e9` |
| 3 | `DELETE /booking/{id}` | 403 | 190 | `qa-7cac2728-ed46-4aed-9691-4b33d422e4b1` |
| 4 | `DELETE /booking/{id}` | 403 | 194 | `qa-b2e0b7b7-1248-475d-9589-fbdfbd14fe88` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-fbd6a273-b54b-4b1e-8f41-0186913cff14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbd6a273-b54b-4b1e-8f41-0186913cff14
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-e327cd1f","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 198 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:02 GMT
Etag: W/"ce-J2jBxkHW6FXu+nkaSA2nN8Z4Pqo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258462"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258462"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":77,"booking":{"firstname":"Linus","lastname":"Guest-e327cd1f","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/77
correlation: qa-5ccb36c0-d047-4764-89ab-a491221eb3e9

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-5ccb36c0-d047-4764-89ab-a491221eb3e9
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 403 in 196 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:02 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258462"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258462"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/77
correlation: qa-7cac2728-ed46-4aed-9691-4b33d422e4b1

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-7cac2728-ed46-4aed-9691-4b33d422e4b1
Content-Type: application/json

--- response: 403 in 190 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:02 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258462"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258462"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/77
correlation: qa-b2e0b7b7-1248-475d-9589-fbdfbd14fe88

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-b2e0b7b7-1248-475d-9589-fbdfbd14fe88
Content-Type: application/json

--- response: 403 in 194 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:02 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258462"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bDafV%2BO%2Bu61e2aR3%2FzMHZcQbK5U0i4FbYmFXqJ4vKHI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258462"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```
