# BUG-005 — Incorrect product details are displayed when selecting products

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
- Type: Functional Defect

## Preconditions
- The user is logged in as `problem_user`.
- The All Products catalog is open.

## Steps to Reproduce
1. Locate the Sauce Labs Backpack.
2. Click its product name.
3. Verify the product name displayed on the product details page.
4. Return to the product catalog.
5. Repeat the check by clicking the product image.
6. Repeat these checks for all remaining products.

## Expected Result
Clicking a product name or image opens the details page of the corresponding product.

## Actual Result
The application displays incorrect product details or an ITEM NOT FOUND message.

The same behavior occurs when clicking product names and product images.

| Selected Product | Actual Result |
|---|---|
| Sauce Labs Backpack | Sauce Labs Fleece Jacket |
| Sauce Labs Bike Light | Sauce Labs Bolt T-Shirt |
| Sauce Labs Bolt T-Shirt | Sauce Labs Onesie |
| Sauce Labs Fleece Jacket | ITEM NOT FOUND |
| Sauce Labs Onesie | Test.allTheThings() T-Shirt (Red) |
| Test.allTheThings() T-Shirt (Red) | Sauce Labs Backpack |

All six products are affected.

## Reproducibility
- Chrome: Reproduced
- Firefox: Reproduced

## Technical Observations
No console errors were observed during reproduction.

The root cause has not been established.

## Attachments
- [Selected product](../screenshots/BUG-005-selected-product.png)
- [Incorrect product details](../screenshots/BUG-005-incorrect-details.png)
- [Item not found](../screenshots/BUG-005-item-not-found.png)

## Impact
Users cannot reliably access the details of selected products, which may lead to incorrect purchasing decisions.
