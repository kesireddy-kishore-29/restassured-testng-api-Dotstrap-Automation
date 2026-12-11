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
| 1 | `GET /booking/{id}` | 404 | 941 | `qa-7e050935-ca78-4b63-aa0b-a7bcc922b2e4` |

## 1. GET /booking/{id}

```text
#1 GET https://restful-booker.herokuapp.com/booking/999999999
correlation: qa-7e050935-ca78-4b63-aa0b-a7bcc922b2e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e050935-ca78-4b63-aa0b-a7bcc922b2e4
Content-Type: application/json

--- response: 404 in 941 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:50 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZB0uAWJu34sF%2F%2BKly1I8eAWy%2FM3abQaYV89541w9fmM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258450"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZB0uAWJu34sF%2F%2BKly1I8eAWy%2FM3abQaYV89541w9fmM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258450"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
