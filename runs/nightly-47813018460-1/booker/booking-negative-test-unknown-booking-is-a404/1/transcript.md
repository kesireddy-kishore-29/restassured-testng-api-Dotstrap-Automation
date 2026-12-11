# Transcript: An unknown booking is a 404

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#unknownBookingIsA404` |
| Features | FEAT-NEG-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /booking/{id}` | 404 | 772 | `qa-d9f9a76d-4ff4-4c87-85a1-667f39dcdbd9` |

## 1. GET /booking/{id}

```text
#1 GET https://restful-booker.herokuapp.com/booking/999999999
correlation: qa-d9f9a76d-4ff4-4c87-85a1-667f39dcdbd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9f9a76d-4ff4-4c87-85a1-667f39dcdbd9
Content-Type: application/json

--- response: 404 in 772 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:43 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=NY8AlGaCF3wqkZDi%2BsO1GnakwUpOEwTHNdfJey49YpU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643883"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=NY8AlGaCF3wqkZDi%2BsO1GnakwUpOEwTHNdfJey49YpU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643883"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
