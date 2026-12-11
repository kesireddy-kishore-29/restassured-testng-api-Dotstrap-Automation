# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | retried |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 190 | `qa-bd0a9341-0323-4452-9f27-464eb1bc6703` |
| 2 | `PATCH /booking/{id}` | 403 | 200 | `qa-eb76a747-bdcc-40b0-8111-89d84e47a803` |
| 3 | `DELETE /booking/{id}` | 403 | 187 | `qa-9cb60c59-62ea-4224-88f9-531e44e2f733` |
| 4 | `DELETE /booking/{id}` | 403 | 195 | `qa-cae6c433-c48b-4327-b202-d7aa37e158fb` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-bd0a9341-0323-4452-9f27-464eb1bc6703

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd0a9341-0323-4452-9f27-464eb1bc6703
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-4c9443c5","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 190 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"ce-A+R3TMiFXb9Hyy2/B8ulodrFL+s"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":53,"booking":{"firstname":"Linus","lastname":"Guest-4c9443c5","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/53
correlation: qa-eb76a747-bdcc-40b0-8111-89d84e47a803

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-eb76a747-bdcc-40b0-8111-89d84e47a803
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 403 in 200 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:41:00 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258460"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0uyBC7eJrfV%2Btl6ncX3zD0EdRN0hBQ4h9CcCU3IsjaQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258460"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/53
correlation: qa-9cb60c59-62ea-4224-88f9-531e44e2f733

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9cb60c59-62ea-4224-88f9-531e44e2f733
Content-Type: application/json

--- response: 403 in 187 ms ---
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
#4 DELETE https://restful-booker.herokuapp.com/booking/53
correlation: qa-cae6c433-c48b-4327-b202-d7aa37e158fb

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-cae6c433-c48b-4327-b202-d7aa37e158fb
Content-Type: application/json

--- response: 403 in 195 ms ---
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
