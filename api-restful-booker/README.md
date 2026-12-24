# Restful Booker — API Testing

## Overview

This educational QA project demonstrates functional API testing of [Restful Booker](https://restful-booker.herokuapp.com/) using Postman and Newman. It covers positive and negative scenarios, authentication, authorization, CRUD operations, response validation, and request chaining.

## Tools and Environment

- Windows 11
- Postman 12.42.3
- Newman 6.2.3
- Node.js 26.15.1 and npm 11.21.3
- Newman HTML Extra Reporter
- [API documentation](https://restful-booker.herokuapp.com/apidoc/index.html)

## Test Coverage

| Method | Scenarios |
|---|---|
| GET | Health check, booking IDs, booking retrieval, unchanged data after unauthorized update, deletion verification, invalid ID |
| POST | Valid and invalid authentication, booking creation, negative booking price |
| PUT | Authorized and unauthorized full booking updates |
| PATCH | Partial booking update and verification of unchanged fields |
| DELETE | Booking deletion |

The collection contains 14 requests and 32 automated assertions. Authentication tokens and booking IDs are captured dynamically using environment variables.

## Project Files

| File | Description |
|---|---|
| [Postman collection](restful-booker.postman_collection.json) | Requests and automated assertions |
| [Postman environment](restful-booker.postman_environment.json) | Base URL and runtime variables |
| [Newman HTML report](newman-report.html) | Recorded execution results |
| [API-BUG-001](bug-reports/API-BUG-001-negative-booking-price.md) | Negative booking price defect report |
| [POST evidence](screenshots/API-BUG-001-post.png) | Booking creation with a negative price |
| [GET evidence](screenshots/API-BUG-001-get.png) | Retrieval of the created booking |
| [Test summary report](../test-summary-report.md) | Overall project results |

## Run with Postman

1. Import the collection and environment JSON files into Postman.
2. Select the **Restful Booker** environment.
3. Verify that `base_url` is set to `https://restful-booker.herokuapp.com`.
4. Leave `token` and `booking_id` empty initially; the collection populates them during execution.
5. Open the collection runner and run all requests in their original order with one iteration.
6. Review the test results.

## Run with Newman

Install Node.js and npm if necessary. From a terminal, install the required packages:

```bash
npm install -g newman newman-reporter-htmlextra
```

Navigate to the `api-restful-booker` directory and run:

```bash
newman run restful-booker.postman_collection.json -e restful-booker.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export newman-report.html --reporter-htmlextra-skipSensitiveData
```

On Windows PowerShell, use `npm.cmd` and `newman.cmd` if script execution restrictions prevent the commands above from running.

Open `newman-report.html` in a browser to view the generated report. The command overwrites the existing report; use a different export filename to preserve the recorded baseline. Internet access may be required for the report's external assets.

## Recorded Results

Newman execution on December 24, 2026:

| Metric | Result |
|---|---:|
| Iterations | 1 |
| Requests executed | 14 |
| Request execution failures | 0 |
| Assertions executed | 32 |
| Passed assertions | 30 |
| Failed assertions | 2 |
| Skipped assertions | 0 |
| Assertion pass rate | 93.75% |
| Total run duration | 3 s |
| Average response time | 153 ms |

Both failed assertions occurred in **Create Booking — Invalid Price**. The API returned HTTP 200 and a booking ID instead of rejecting the negative price. This behavior is documented in API-BUG-001. Newman may return a non-zero exit code because of these failed assertions even when all requests execute successfully.

## Limitations

- The API is a shared educational environment; server resets and concurrent activity may affect reproducibility.
- Rejection of negative prices is an assumed business rule rather than a documented minimum-price requirement.
- The standard CRUD scenario deletes its test booking. The negative-price scenario does not currently include automated cleanup.
- Response timings are observations from one execution, not performance test results.
- The collection uses publicly documented demo credentials. Runtime tokens are not stored in the exported environment.
- Load, comprehensive security, and performance testing are outside the scope of this project.
