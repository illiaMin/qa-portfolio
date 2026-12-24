# BUG-002 — Products are non-interactive in alternative catalog modes

## Environment

- Application: SauceDemo
- URL: [Swag Labs](https://www.saucedemo.com/)
- OS: Windows 11
- Chrome: 159.0.8154.113 (64-bit)
- Firefox: Version 162.0.2 (64-bit)

## Classification

- Severity: Major
- Priority: High
- Status: Open
- Type: Functional Defect

## Preconditions

- The user is logged in as `standard_user` or 'problem_user'.
- The All Products catalog is open.

## Steps to Reproduce

1. Open the navigation menu.
2. Select the Lazy Load catalog mode.
3. Wait for the products to load.
4. Click a product name.
5. Click a product image.
6. Check whether the Add to Cart button is available.
7. Repeat the checks in the Spinner and Slider catalog modes.

## Expected Result

Users can open product details by clicking product names or images and add products to the shopping cart in all catalog modes.

## Actual Result

Products are displayed, but their names and images are non-interactive. Add to Cart buttons are absent.

The issue occurs in all three alternative catalog modes: Lazy Load, Spinner, and Slider.

## Reproducibility

- Chrome: Reproduced
- Firefox: Reproduced

## Technical Observations

No console errors were observed during reproduction.

## Workaround

Return to the All Products catalog mode to restore product interaction and shopping cart functionality.

## Attachments

- [All Products](../screenshots/BUG-002-all-products.png)
- [Lazy Load](../screenshots/BUG-002-lazy-load.png)
- [Spinner](../screenshots/BUG-002-spinner.png)
- [Slider](../screenshots/BUG-002-slider.png)

## Notes

Formal requirements for alternative catalog modes are unavailable. Expected behavior is based on the functionality provided by the default catalog. Defect classification is provisional.
