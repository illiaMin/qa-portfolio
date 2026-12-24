# QA Portfolio — Illia Minhazau

A practical software testing portfolio demonstrating manual web testing, REST API testing, test design, defect reporting, and automated API checks. The projects use publicly available training applications.

## Projects

| Project | Scope | Results |
|---|---|---|
| [SauceDemo](web-saucedemo/) | Manual functional and cross-browser testing | 40 checklist items, 22 test cases, 44 executions, 6 defect reports |
| [Restful Booker](api-restful-booker/README.md) | REST API testing with Postman and Newman | 14 requests, 32 automated assertions, 1 defect report |

## Manual Web Testing — SauceDemo

Application: https://www.saucedemo.com/

Coverage includes authentication, product catalog, alternative catalog modes, shopping cart, checkout, and application state management. Positive and negative scenarios were executed in Chrome and Firefox on Windows 11.

| Metric | Result |
|---|---:|
| Test cases | 22 |
| Executions across two browsers | 44 |
| Passed | 38 |
| Failed | 6 |
| Execution pass rate | 86.36% |
| Defect reports | 6 |

**Deliverables:** [Test plan](web-saucedemo/test-plan.md) · [Checklist](web-saucedemo/checklist.md) · [Test cases](web-saucedemo/test-cases.xlsx) · [Bug reports](web-saucedemo/bug-reports/) · [Screenshots](web-saucedemo/screenshots/)

## API Testing — Restful Booker

Application: https://restful-booker.herokuapp.com/

The collection covers authentication, CRUD operations, response validation, unauthorized updates, invalid booking IDs, and negative price validation. Environment variables support request chaining and dynamic booking IDs and authentication tokens.

| Metric | Newman run |
|---|---:|
| HTTP requests executed | 14 |
| Request execution failures | 0 |
| Automated assertions | 32 |
| Passed assertions | 30 |
| Failed assertions | 2 |
| Assertion pass rate | 93.75% |
| Defect reports | 1 |

The two failed assertions relate to the same potential input-validation defect: acceptance of a negative booking price.

**Deliverables:** [API testing guide](api-restful-booker/README.md) · [Postman collection](api-restful-booker/restful-booker.postman_collection.json) · [Environment](api-restful-booker/restful-booker.postman_environment.json) · [Newman HTML report](api-restful-booker/newman-report.html) (download and open locally) · [API bug report](api-restful-booker/bug-reports/API-BUG-001-negative-booking-price.md)

### Run the API collection

Install Node.js and the required packages:

```bash
npm install -g newman newman-reporter-htmlextra
```

From the repository root:

```bash
newman run api-restful-booker/restful-booker.postman_collection.json -e api-restful-booker/restful-booker.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export api-restful-booker/newman-report.html --reporter-htmlextra-skipSensitiveData
```

On Windows PowerShell, use `npm.cmd` and `newman.cmd` if script execution is restricted. A non-zero exit code is expected if assertions fail. Results may vary because the API is a shared training environment.

## Skills and Tools Demonstrated

- Manual functional, exploratory, positive, negative, and cross-browser testing
- Equivalence Partitioning, Boundary Value Analysis, State Transition Testing, and Error Guessing
- Test planning, checklists, test cases, defect classification, and evidence collection
- REST API testing, HTTP methods and status codes, JSON, authentication, and authorization checks
- JavaScript assertions in Postman, environment variables, and request chaining
- Newman CLI, HTML reporting, Chrome DevTools (Console and Network), Git, GitHub, and Markdown

## Supporting Documentation

- [Test Summary Report](test-summary-report.md)
- [QA Glossary](glossary.md)

## Limitations

This is an educational portfolio, not a production release assessment. Some expected behaviors are based on assumed business rules rather than formal requirements. The negative-price scenario does not automatically clean up its created booking. Manual execution results and automated assertion results are reported separately because they measure different things. Seven defect reports document observed behavior; their classification is provisional where requirements are unavailable.
