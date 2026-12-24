# QA Glossary

## Day 1 — Software Testing Fundamentals

| Term | Definition |
|---|---|
| Quality Assurance (QA) | Activities aimed at ensuring quality, improving processes, and preventing defects. |
| Software Testing | Activities aimed at evaluating software quality and identifying defects. |
| Requirement | A specified condition or capability that a system must satisfy. |
| Expected Result | The anticipated outcome of a test. |
| Actual Result | The observed outcome of a test. |
| Defect / Bug | A flaw in a software product that may cause incorrect behavior. |
| Test Plan | A document describing testing objectives, scope, approach, resources, and criteria. |
| In Scope | Features and aspects included in testing. |
| Out of Scope | Features and aspects excluded from testing. |
| Test Environment | The conditions and configuration under which testing is performed. |
| Manual Testing | Testing performed manually without automated test execution. |
| Functional Testing | Testing that evaluates whether system functions work as expected. |
| Positive Testing | Testing with valid inputs and permitted actions. |
| Negative Testing | Testing with invalid inputs or unsupported actions. |
| Cross-browser Testing | Testing application behavior across different browsers. |
| Exploratory Testing | An approach combining learning, test design, and test execution. |
| Entry Criteria | Conditions required before a testing activity begins. |
| Exit Criteria | Conditions required to complete a testing activity. |
| Deliverables | Materials produced as a result of testing activities. |
| Passed | The actual result matches the expected result. |
| Failed | The actual result does not match the expected result. |
| Blocked | A test cannot be executed due to an obstacle or unmet prerequisite. |
| Review | Evaluation of a work product to identify defects and inconsistencies. |
| Test Summary Report | A document summarizing testing activities, results, and remaining risks. |

## Fundamental Testing Principles

- Testing shows the presence, not the absence of defects.
- Exhaustive testing is impossible for most non-trivial systems.

## Day 2 — Test Checklist

| Term | Definition |
|---|---|
| Checklist | A list of checks used to verify specific aspects of a software product. |
| Test Case | A documented set of preconditions, inputs, actions, and expected results for a specific test. |
| Test Coverage | The degree to which specified elements of a system are covered by testing. |
| Not Run | A status indicating that a test has not yet been executed. |
| Combinatorial Testing | A testing approach based on combinations of input parameters or conditions. |

## Day 3 — Test Design Techniques

| Term | Definition |
|---|---|
| Black-box Testing | Testing based on specified external behavior without relying on internal implementation. |
| White-box Testing | Testing based on the internal structure or implementation of a system. |
| Experience-based Testing | Testing based on knowledge, experience, and likely defects. |
| Equivalence Partitioning (EP) | Dividing data into partitions expected to behave similarly and selecting representatives. |
| Boundary Value Analysis (BVA) | Testing boundary values of ordered equivalence partitions and relevant neighboring values. |
| Decision Table Testing (DTT) | Deriving tests from combinations of conditions and their corresponding actions. |
| State Transition Testing (STT) | Testing states and valid or invalid transitions triggered by events. |
| Statement Testing | Designing tests to execute executable statements in code. |
| Statement Coverage | The percentage of executable statements exercised by tests. |
| Branch Testing | Designing tests to exercise branches in the control flow. |
| Branch Coverage | The percentage of branches exercised by tests. |
| Error Guessing | Designing tests based on anticipated errors and defects. |
| Checklist-based Testing | Designing and executing tests using a checklist of conditions. |
| Pairwise Testing | Selecting combinations so every pair of values from different parameters is covered. |
| Use Case Testing | Deriving tests from scenarios describing how actors interact with a system to achieve a goal. |

## Day 4 — Test Execution and Defect Reporting

| Term | Definition |
|---|---|
| Test Execution | Performing tests and recording their actual results and statuses. |
| Test Preconditions | Conditions that must be satisfied before executing a test. |
| Test Data | Input values and other data required to execute a test. |
| Test Independence | Designing tests to avoid unintended dependence on the results of other tests. |
| Bug Report | A document describing a defect, its reproduction steps, expected and actual results, and supporting evidence. |
| Severity | The degree of impact of a defect on the system or its operation. |
| Priority | The relative urgency of addressing a defect. |
| Reproducibility | The ability to reproduce observed behavior under specified conditions. |
| Defect Isolation | Identifying the conditions and affected components associated with a defect. |
| Workaround | An alternative way to accomplish a task despite a defect. |
| Input Validation | Checking whether supplied data satisfies applicable rules. |
| Browser-specific Defect | A defect that occurs in a particular browser or browser configuration. |
| Browser Engine | Software responsible for interpreting and rendering web content. |
| DevTools | Browser tools for inspecting pages, console messages, and network activity. |
| Console | A developer tool that displays messages, warnings, and runtime errors. |
| Network Panel | A developer tool for inspecting network requests, responses, and timing. |
| Test Evidence | Supporting material such as screenshots, logs, or recordings documenting test results. |

## Day 5 — API Testing and Postman

| Term | Definition |
|---|---|
| API (Application Programming Interface) | An interface through which software components communicate. |
| REST (Representational State Transfer) | An architectural style for distributed systems based on constraints such as statelessness and a uniform interface. |
| HTTP | A protocol for exchanging requests and responses between clients and servers. |
| Endpoint | An addressable API operation or resource, typically identified by an HTTP method and URL. |
| GET | An HTTP method used to retrieve a representation of a resource. |
| POST | An HTTP method used to submit data for processing, often to create a resource. |
| PUT | An HTTP method used to create or replace the state of a target resource. |
| PATCH | An HTTP method used to apply partial modifications to a resource. |
| DELETE | An HTTP method used to remove the association with a target resource. |
| CRUD | Create, Read, Update, and Delete: fundamental data operations. |
| HTTP Status Code | A numeric code describing the outcome of an HTTP request. |
| Request Header | Metadata sent with an HTTP request, such as content type or credentials. |
| Query Parameter | A parameter included in the query component of a URL. |
| Request Body | Data sent in the body of an HTTP request. |
| Response Body | Data returned in the body of an HTTP response. |
| JSON | A text format for exchanging structured data. |
| Content-Type | An HTTP header identifying the media type of the associated content. |
| Accept | An HTTP request header indicating preferred response media types. |
| Cookie | Data sent using HTTP cookie mechanisms, which may carry session or authentication information. |
| Authentication | Verifying the identity of a user or client. |
| Authorization | Determining whether a user or client is permitted to perform an operation. |
| Authentication Token | A value issued or accepted by a system as evidence of authentication. |
| Authorization Testing | Verifying that permitted operations succeed and unauthorized operations are rejected. |
| Health Check | A check used to assess service availability or health. |
| Postman Collection | An organized set of API requests and associated scripts. |
| Environment | A named set of variables used to configure requests and test execution. |
| Assertion | A programmatic check that an observed result satisfies an expected condition. |
| Response Validation | Checking response status, content, structure, and data types against expectations. |
| Request Chaining | Passing data obtained from one request into subsequent requests. |
| Collection Runner | A Postman tool for executing collection requests and their scripts in sequence. |
| Response Time | The measured time required to receive a response to a request. |
| Test Cleanup | Removing or restoring data created or modified during testing. |

## Day 6 — Newman and Automated Reporting

| Term | Definition |
|---|---|
| CLI (Command-Line Interface) | An interface for interacting with software through text commands. |
| Node.js | A runtime for executing JavaScript outside a browser. |
| npm | A package manager used to install and manage JavaScript packages. |
| LTS (Long-Term Support) | A release designation indicating an extended support period. |
| Newman | A command-line tool for executing compatible Postman collections. |
| HTML Extra Reporter | A Newman reporter that generates detailed HTML execution reports. |
| Assertion Failure | A result indicating that an automated assertion did not meet its expected condition. |
| Execution Error | An error encountered while executing a request or script, distinct from an assertion failure. |
| Pass Rate | The percentage of evaluated tests or assertions that passed, using a stated denominator. |
| Business Logic Defect | A defect in the implementation of applicable business rules. |
| Sensitive Data | Information such as credentials or authentication tokens that should be protected from unauthorized disclosure. |
