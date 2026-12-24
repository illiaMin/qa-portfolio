# Test Summary Report

**Project:** QA Portfolio — SauceDemo & Restful Booker  
**Report date:** December 24, 2026  
**Testing type:** Educational QA project

## 1. Executive Summary

Functional web testing and API testing were performed on two public demonstration applications. The project produced a 40-item checklist, 22 manual test cases, a Postman collection containing 14 HTTP requests and 32 automated assertions, a Newman HTML report, and seven defect reports, including findings based on assumed business requirements.

The manual test suite was executed in Chrome and Firefox. The API collection was executed in Postman and independently through Newman. Both API runs produced 30 passed and two failed assertions.

## 2. Testing Scope

| Application | In scope |
|---|---|
| SauceDemo | Login, logout, reset application state, About, product catalog, product details, sorting, alternative catalog modes (Lazy Load, Spinner, Slider), cart, checkout and PDF generation |
| Restful Booker | API availability, authentication, booking retrieval, creation, full and partial updates, deletion, authorization and negative input validation |

Performance/load testing, security testing beyond basic authorization checks, accessibility, mobile compatibility and visual/usability evaluation were outside the project scope.

## 3. Test Environment

| Component | Configuration |
|---|---|
| Operating system | Windows 11 |
| Web application | https://www.saucedemo.com |
| Browsers | Chrome 159.0.8154.113; Firefox 162.0.2 (64-bit) |
| API base URL | https://restful-booker.herokuapp.com |
| API client | Postman 12.42.3 |
| CLI runner | Newman 6.2.3 |
| Reporting | Newman HTML Extra Reporter |
| Runtime | Node.js 26.15.1 |
| Version control | Git / GitHub |

## 4. Testing Approach

- Manual functional, positive, negative, exploratory and cross-browser testing.
- Test design using Equivalence Partitioning (EP), Boundary Value Analysis (BVA), State Transition Testing (STT) and Error Guessing (EG).
- Defect investigation using Chrome DevTools Console and Network panels where applicable.
- API testing using GET, POST, PUT, PATCH and DELETE requests.
- Automated validation of HTTP status codes, response bodies, data types, authentication behavior and booking state changes.
- Request chaining using environment variables for authentication tokens and booking IDs.
- Independent collection execution and automated HTML reporting through Newman.

## 5. Web Testing Results

| Metric | Result |
|---|---:|
| Checklist items | 40 |
| Documented manual test cases | 22 |
| Browsers tested | 2 |
| Test executions | 44 |
| Passed | 38 |
| Failed | 6 |
| Pass rate | 86.36% |
| Defect reports | 6 |

| Browser | Executed | Passed | Failed | Pass rate |
|---|---:|---:|---:|---:|
| Chrome | 22 | 19 | 3 | 86.36% |
| Firefox | 22 | 19 | 3 | 86.36% |
| **Total** | **44** | **38** | **6** | **86.36%** |

Additional findings were identified during exploratory testing. Therefore, the number of failed test executions does not represent the number of unique defects.

Supporting materials: [SauceDemo testing documentation](web-saucedemo/) and [web defect reports](web-saucedemo/bug-reports/).

## 6. API Testing Results

| Metric | Newman execution |
|---|---:|
| Iterations | 1 |
| HTTP requests executed | 14 |
| Request execution failures | 0 |
| Assertions executed | 32 |
| Passed assertions | 30 |
| Failed assertions | 2 |
| Skipped assertions | 0 |
| Assertion pass rate | 93.75% |
| Total run duration | 3 s |
| Average response time | 153 ms |
| Minimum response time | 118 ms |
| Maximum response time | 465 ms |

Both failed assertions occurred in the negative-price booking scenario: the API returned HTTP 200 instead of the anticipated client error and returned a booking ID. These assertions describe one underlying finding rather than two independent defects.

The response times are observations from a single functional test run, not performance benchmarks. Postman and Newman results are reported separately from manual web test executions.

Supporting materials: [API testing files](api-restful-booker/), [Postman collection](api-restful-booker/restful-booker.postman_collection.json), [environment](api-restful-booker/restful-booker.postman_environment.json), [Newman HTML report](api-restful-booker/newman-report.html) and [API defect reports](api-restful-booker/bug-reports/).

## 7. Defect Summary

| ID | Application | Finding |
|---|---|---|
| BUG-001 | SauceDemo | Checkout accepts whitespace-only required fields |
| BUG-002 | SauceDemo | Products are non-interactive in alternative catalog modes |
| BUG-003 | SauceDemo | Three of six products cannot be added to the cart under the problem user account |
| BUG-004 | SauceDemo | Products cannot be removed through the catalog under the problem user account |
| BUG-005 | SauceDemo | Product links open incorrect product details under the problem user account |
| BUG-006 | SauceDemo | All six products display the same incorrect image under the problem user account |
| API-BUG-001 | Restful Booker | Negative booking price is accepted and persisted |

Seven distinct findings were documented. Severity and priority assessments reflect the potential impact of the observed behavior and are provisional where formal requirements are unavailable. No fixes or defect closure are claimed.

## 8. Risks and Limitations

- Both applications are public educational test environments; their behavior and data may change independently of this project.
- SauceDemo includes accounts designed to demonstrate problematic behavior. Findings describe observed behavior rather than newly discovered production incidents.
- Formal business requirements were unavailable for some scenarios, including whitespace validation, alternative catalog interaction and negative booking prices. These findings require requirement confirmation before being classified as confirmed requirement violations.
- The API collection depends on the availability and state of the shared demonstration server. The negative-price scenario does not include automated cleanup of the booking it creates.
- Testing was limited to the documented scope, selected browsers, accounts and input data. Successful tests do not establish the absence of other defects.
- No production release decision, performance certification or comprehensive security assessment is supported by these results.

## 9. Conclusion

The planned core web and API testing activities were completed, and their results were documented. The project demonstrates manual test design and execution, cross-browser testing, defect reporting, API request chaining, automated response assertions and command-line test reporting.

The observed failures and documented findings remain relevant for further investigation. The recommended next steps are to clarify the assumed business requirements, investigate the reported findings, and perform confirmation and regression testing after any fixes become available.
