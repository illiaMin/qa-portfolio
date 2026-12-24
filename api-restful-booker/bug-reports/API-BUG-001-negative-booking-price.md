# API-BUG-001 — Negative booking price is accepted and persisted

## Environment

- Application: Restful Booker
- Base URL: https://restful-booker.herokuapp.com
- OS: Windows 11
- Postman: 12.42.3
- Newman: 6.2.3
- Test Date: December 24, 2026

## Classification

- Severity: Major
- Priority: High
- Status: Open
- Type: Input Validation / Business Logic Defect

## Preconditions

- The API is available.
- No authentication is required to create a booking.

## Steps to Reproduce

1. Send a POST request to `/booking`.
2. Set the Content-Type header to `application/json`.
3. Provide the following request body:

```json
{
    "firstname": "Illia",
    "lastname": "QA",
    "totalprice": -100,
    "depositpaid": true,
    "bookingdates": {
        "checkin": "2027-01-10",
        "checkout": "2027-01-15"
    },
    "additionalneeds": "Breakfast"
}
```

4. Inspect the response status and body.
5. Retrieve the created booking using GET `/booking/{bookingid}`.
6. Verify the stored total price.

## Expected Result

The API rejects the negative booking price with an appropriate client error response, such as HTTP 400 or 422. No booking is created.

## Actual Result

The API returns HTTP 200 OK, generates a booking ID, and accepts a total price of -100.

A subsequent GET request confirms that a booking with a negative total price is stored on the server.

## Reproducibility

- Postman: Reproduced
- Newman: Reproduced

## Failed Assertions

- Negative booking price is rejected
- Booking ID is not returned

## Impact

The API allows bookings with negative prices, potentially causing incorrect financial calculations and inconsistent business data.

## Test Design Techniques

- Equivalence Partitioning
- Error Guessing

## Attachments

- [POST request and response](../screenshots/API-BUG-001-post.png)
- [GET request and response](../screenshots/API-BUG-001-get.png)
- [Newman execution report](../newman-report.html)

## Notes

The expected behavior is based on the assumed business rule that booking prices cannot be negative. A formal minimum price requirement is unavailable.

Severity and priority are provisional and reflect the potential impact on a production booking system.
