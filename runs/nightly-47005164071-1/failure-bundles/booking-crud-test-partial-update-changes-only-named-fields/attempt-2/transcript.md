# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 2 |
| Status | retried |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 192 | `qa-37816392-22f0-4644-99c1-e8e2366a4b64` |
| 2 | `PATCH /booking/{id}` | 403 | 192 | `qa-aba74d1a-8f84-49d9-a23c-f16a1e61a0f5` |
| 3 | `DELETE /booking/{id}` | 403 | 190 | `qa-340a1b34-6420-427b-9d41-27ecddcacdee` |
| 4 | `DELETE /booking/{id}` | 403 | 190 | `qa-e0fb5f54-c9c6-4699-9c3f-0ab1efd87eac` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-37816392-22f0-4644-99c1-e8e2366a4b64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37816392-22f0-4644-99c1-e8e2366a4b64
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-a111194a","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 192 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:01 GMT
Etag: W/"ce-Dii0H77A8SbBRB4Z3+gMeByWrMI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258461"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258461"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":65,"booking":{"firstname":"Linus","lastname":"Guest-a111194a","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/65
correlation: qa-aba74d1a-8f84-49d9-a23c-f16a1e61a0f5

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-aba74d1a-8f84-49d9-a23c-f16a1e61a0f5
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 403 in 192 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:01 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258461"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258461"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/65
correlation: qa-340a1b34-6420-427b-9d41-27ecddcacdee

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-340a1b34-6420-427b-9d41-27ecddcacdee
Content-Type: application/json

--- response: 403 in 190 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:01 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258461"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GfmOXvZGqRktJF8y9WACWJ%2FHXwayWOUXJRHxT2G9iu0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258461"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/65
correlation: qa-e0fb5f54-c9c6-4699-9c3f-0ab1efd87eac

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e0fb5f54-c9c6-4699-9c3f-0ab1efd87eac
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
