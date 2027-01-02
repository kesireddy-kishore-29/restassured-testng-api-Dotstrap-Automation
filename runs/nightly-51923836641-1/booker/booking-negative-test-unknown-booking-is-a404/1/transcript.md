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
| 1 | `GET /booking/{id}` | 404 | 577 | `qa-decb4c14-a269-49ba-bc4c-903b56c98e47` |

## 1. GET /booking/{id}

```text
#1 GET https://restful-booker.herokuapp.com/booking/999999999
correlation: qa-decb4c14-a269-49ba-bc4c-903b56c98e47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-decb4c14-a269-49ba-bc4c-903b56c98e47
Content-Type: application/json

--- response: 404 in 577 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:34 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=6f09Zw0YVI3oYBOR3lO9TUqd5fi2sW1S7kjbiN7bDlA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274854"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=6f09Zw0YVI3oYBOR3lO9TUqd5fi2sW1S7kjbiN7bDlA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274854"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
