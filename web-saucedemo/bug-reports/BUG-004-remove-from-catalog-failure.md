# BUG-004 — Products cannot be removed from the shopping cart through the catalog

## Environment
- Application: SauceDemo
- URL: https://www.saucedemo.com/
- OS: Windows 11
- Chrome: 159.0.8154.113 (64-bit)
- Firefox: 162.0.2 (64-bit)
- Account: `problem_user`

## Classification
- Severity: Major
- Priority: Medium
- Status: Open
- Type: Functional Defect

## Preconditions
- The user is logged in as `problem_user`.
- The All Products catalog is open.
- The shopping cart contains the following products:
  - Sauce Labs Backpack
  - Sauce Labs Bike Light
  - Sauce Labs Onesie
- The cart counter displays 3.

## Steps to Reproduce
1. Click Remove on the Sauce Labs Backpack product card.
2. Click Remove on the Sauce Labs Bike Light product card.
3. Click Remove on the Sauce Labs Onesie product card.
4. Check the cart counter.
5. Open the shopping cart and verify its contents.

## Expected Result
All three products are removed from the shopping cart, and the cart counter is hidden.

## Actual Result
None of the three products are removed through the product catalog. The cart counter remains at 3.

## Reproducibility
- Chrome: Reproduced
- Firefox: Reproduced

## Technical Observations
No console errors were observed during reproduction.

## Workaround
Open the shopping cart page and remove the products directly from it. All three products can be successfully removed using this method.

## Attachments
- [Catalog after removal attempts](../screenshots/BUG-004-catalog.png)
- [Shopping cart contents](../screenshots/BUG-004-cart.png)

## Impact
Users cannot modify their cart contents using the Remove buttons in the product catalog.
