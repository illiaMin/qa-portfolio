# BUG-001 — Checkout accepts whitespace-only values in required customer information fields

## Environment
- Application: SauceDemo
- URL: https://www.saucedemo.com/
- OS: Windows 11
- Chrome: 159.0.8154.113 (64-bit)
- Firefox: 162.0.2 (64-bit)

## Classification
- Severity: Major
- Priority: High
- Status: Open
- Type: Input Validation Defect

## Preconditions
- The user is logged in as `standard_user`.
- At least one product has been added to the cart.
- The Checkout: Your Information page is open.

## Steps to Reproduce
1. Enter three spaces in the First Name field.
2. Enter `Smith` in the Last Name field.
3. Enter `12345` in the Postal Code field.
4. Click Continue.

## Expected Result

The application rejects the whitespace-only value, displays a validation error, and prevents the user from proceeding to the Order Overview page.

## Actual Result

The application accepts the whitespace-only value and redirects the user to the Order Overview page without displaying a validation error.

## Additional Observations

The same behavior was observed when whitespace-only values were entered individually in the Last Name and Postal Code fields.

The issue was reproduced in Chrome and Firefox.

## Related Test Cases
- TC-017
- TC-021
- TC-022

## Attachments
- [Before submission](../screenshots/BUG-001-before.png)
- [After submission](../screenshots/BUG-001-after.png)

## Notes

The expected validation behavior is based on the assumption that mandatory customer information fields should contain meaningful, non-whitespace values. Formal validation requirements are unavailable.

Severity and priority are provisional and reflect the potential impact on order processing and delivery in a production e-commerce application.
