# BUG-003 — Three products cannot be added to the shopping cart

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
- The shopping cart is empty.

## Steps to Reproduce
1. Locate the Sauce Labs Bolt T-Shirt.
2. Click Add to Cart.
3. Open the shopping cart and verify its contents.
4. Return to the product catalog.
5. Repeat the check for the Sauce Labs Fleece Jacket and Test.allTheThings() T-Shirt (Red).

## Expected Result
Each selected product is successfully added to the shopping cart.

## Actual Result
Three out of six products cannot be added to the shopping cart.

| Product | Result |
|---|---|
| Sauce Labs Backpack | Passed |
| Sauce Labs Bike Light | Passed |
| Sauce Labs Bolt T-Shirt | Failed |
| Sauce Labs Fleece Jacket | Failed |
| Sauce Labs Onesie | Passed |
| Test.allTheThings() T-Shirt (Red) | Failed |

## Reproducibility
- Chrome: Reproduced
- Firefox: Reproduced

## Technical Observations
No console errors were observed during reproduction.

## Attachments
- [Product catalog](../screenshots/BUG-003-catalog.png)
- [Shopping cart contents](../screenshots/BUG-003-cart.png)

## Impact
Half of the available products cannot be added to the shopping cart through the product catalog.
