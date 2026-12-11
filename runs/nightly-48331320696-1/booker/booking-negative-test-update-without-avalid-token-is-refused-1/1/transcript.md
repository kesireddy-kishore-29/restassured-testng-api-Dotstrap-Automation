# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 46 | `qa-28a40c7e-46e0-4584-bbc3-b082c28d8107` |
| 2 | `PUT /booking/{id}` | 403 | 39 | `qa-25273607-bece-413b-b27c-4f024ce2d038` |
| 3 | `GET /booking/{id}` | 200 | 43 | `qa-bd4962a5-b048-4819-bf1e-02390b78c0a1` |
| 4 | `DELETE /booking/{id}` | 201 | 35 | `qa-0f0cbee6-066d-4247-90dd-69c8b9f18841` |
| 5 | `GET /booking/{id}` | 404 | 35 | `qa-59ed9034-0b29-4a3f-83fa-26cfc37a00b8` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-28a40c7e-46e0-4584-bbc3-b082c28d8107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28a40c7e-46e0-4584-bbc3-b082c28d8107
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-e1ca112e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}

--- response: 200 in 46 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"cf-Dw57VUDS5O6Oork0C6F859n4haU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1135,"booking":{"firstname":"Keep","lastname":"Guest-e1ca112e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1135
correlation: qa-25273607-bece-413b-b27c-4f024ce2d038

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-25273607-bece-413b-b27c-4f024ce2d038
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-a74b39a1","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}

--- response: 403 in 39 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1135
correlation: qa-bd4962a5-b048-4819-bf1e-02390b78c0a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd4962a5-b048-4819-bf1e-02390b78c0a1
Content-Type: application/json

--- response: 200 in 43 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"b2-zpFPaNeYeAgbqscc0SsZyKm4/fY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-e1ca112e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/1135
correlation: qa-0f0cbee6-066d-4247-90dd-69c8b9f18841

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-0f0cbee6-066d-4247-90dd-69c8b9f18841
Content-Type: application/json

--- response: 201 in 35 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/1135
correlation: qa-59ed9034-0b29-4a3f-83fa-26cfc37a00b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59ed9034-0b29-4a3f-83fa-26cfc37a00b8
Content-Type: application/json

--- response: 404 in 35 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
