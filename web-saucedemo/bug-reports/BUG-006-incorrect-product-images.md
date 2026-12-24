# BUG-006 — All products display the same incorrect image

## Environment
- Application: SauceDemo
- URL: https://www.saucedemo.com/
- OS: Windows 11
- Chrome: 159.0.8154.113 (64-bit)
- Firefox: 162.0.2 (64-bit)
- Account: `problem_user`

## Classification
- Severity: Major
- Priority: High
- Status: Open
- Type: Functional / Content Defect

## Preconditions
- The user is logged in as `problem_user`.

## Steps to Reproduce
1. Open the All Products catalog.
2. Inspect the images displayed on all six product cards.
3. Open browser Developer Tools.
4. Inspect the network request associated with the displayed image.

## Expected Result
Each product displays an image corresponding to its name and description.

## Actual Result
All six products display the same incorrect image of a dog with a ball instead of their corresponding product images.

## Reproducibility
- Chrome: Reproduced
- Firefox: Reproduced

## Technical Observations
The displayed image URL was inspected, and a separate HTTP request was made to the resource.

- Resource URL: https://www.saucedemo.com/assets/sl-404-Cq1a9k9X.jpg
- HTTP Status: 200 OK
- Content-Type: image/jpeg
- Affected products: 6/6

The resource was successfully retrieved. The observed defect concerns incorrect image content rather than a failed HTTP request.

No console errors were observed during reproduction.

## Attachments
- [Incorrect catalog images](../screenshots/BUG-006-catalog.png)
- [Network request details](../screenshots/BUG-006-network.png)

## Impact
Users cannot visually identify products based on their images. This may negatively affect product selection and purchasing decisions.
