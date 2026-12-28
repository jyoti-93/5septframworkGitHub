# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: InventoryPageTest\Inventory.spec.js >> Inventory / Products Module @regression >> TC_INV_02: every product has a name, price and image
- Location: tests\InventoryPageTest\Inventory.spec.js:26:3

# Error details

```
Error: expect(received).toBe(expected) // Object.is equality

Expected: 0
Received: 6
```

# Page snapshot

```yaml
- generic [ref=e3]:
  - generic [ref=e4]:
    - banner [ref=e5]:
      - generic [ref=e6]:
        - generic:
          - generic:
            - generic [ref=e7]:
              - button "Open Menu" [ref=e8] [cursor=pointer]
              - img "Open Menu" [ref=e9]
            - generic [aria-hidden] [ref=e10]:
              - navigation [ref=e12]:
                - button [ref=e13] [cursor=pointer]: All Items
                - button [ref=e14] [cursor=pointer]: Dynamic Catalog
                - link [ref=e16] [cursor=pointer]:
                  - /url: https://saucelabs.com/
                  - text: About
                - button [ref=e17] [cursor=pointer]: Logout
                - button [ref=e18] [cursor=pointer]: Reset App State
              - generic [ref=e19]:
                - button [ref=e20] [cursor=pointer]: Close Menu
                - img [ref=e21]: Close Menu
        - generic [ref=e22]: Swag Labs
        - button "Cart, empty" [ref=e25]
      - generic [ref=e26]:
        - generic [ref=e27]: Products
        - generic [ref=e29] [cursor=pointer]:
          - generic [ref=e30]: Name (A to Z)
          - combobox "Sort products" [ref=e31]:
            - option "Name (A to Z)" [selected]
            - option "Name (Z to A)"
            - option "Price (low to high)"
            - option "Price (high to low)"
    - main [ref=e32]:
      - generic [ref=e35]:
        - generic [ref=e36]:
          - button "View details for Sauce Labs Backpack" [ref=e38] [cursor=pointer]:
            - img "Sauce Labs Backpack"
          - generic [ref=e39]:
            - generic [ref=e40]:
              - button "View details for Sauce Labs Backpack" [ref=e41] [cursor=pointer]:
                - generic [ref=e42]: Sauce Labs Backpack
              - generic [ref=e43]: carry.allTheThings() with the sleek, streamlined Sly Pack that melds uncompromising style with unequaled laptop and tablet protection.
            - generic [ref=e44]:
              - generic [ref=e45]: $29.99
              - button "Add to cart" [ref=e46] [cursor=pointer]
        - generic [ref=e47]:
          - button "View details for Sauce Labs Bike Light" [ref=e49] [cursor=pointer]:
            - img "Sauce Labs Bike Light"
          - generic [ref=e50]:
            - generic [ref=e51]:
              - button "View details for Sauce Labs Bike Light" [ref=e52] [cursor=pointer]:
                - generic [ref=e53]: Sauce Labs Bike Light
              - generic [ref=e54]: A red light isn't the desired state in testing but it sure helps when riding your bike at night. Water-resistant with 3 lighting modes, 1 AAA battery included.
            - generic [ref=e55]:
              - generic [ref=e56]: $9.99
              - button "Add to cart" [ref=e57] [cursor=pointer]
        - generic [ref=e58]:
          - button "View details for Sauce Labs Bolt T-Shirt" [ref=e60] [cursor=pointer]:
            - img "Sauce Labs Bolt T-Shirt"
          - generic [ref=e61]:
            - generic [ref=e62]:
              - button "View details for Sauce Labs Bolt T-Shirt" [ref=e63] [cursor=pointer]:
                - generic [ref=e64]: Sauce Labs Bolt T-Shirt
              - generic [ref=e65]: Get your testing superhero on with the Sauce Labs bolt T-shirt. From American Apparel, 100% ringspun combed cotton, heather gray with red bolt.
            - generic [ref=e66]:
              - generic [ref=e67]: $15.99
              - button "Add to cart" [ref=e68] [cursor=pointer]
        - generic [ref=e69]:
          - button "View details for Sauce Labs Fleece Jacket" [ref=e71] [cursor=pointer]:
            - img "Sauce Labs Fleece Jacket"
          - generic [ref=e72]:
            - generic [ref=e73]:
              - button "View details for Sauce Labs Fleece Jacket" [ref=e74] [cursor=pointer]:
                - generic [ref=e75]: Sauce Labs Fleece Jacket
              - generic [ref=e76]: It's not every day that you come across a midweight quarter-zip fleece jacket capable of handling everything from a relaxing day outdoors to a busy day at the office.
            - generic [ref=e77]:
              - generic [ref=e78]: $49.99
              - button "Add to cart" [ref=e79] [cursor=pointer]
        - generic [ref=e80]:
          - button "View details for Sauce Labs Onesie" [ref=e82] [cursor=pointer]:
            - img "Sauce Labs Onesie"
          - generic [ref=e83]:
            - generic [ref=e84]:
              - button "View details for Sauce Labs Onesie" [ref=e85] [cursor=pointer]:
                - generic [ref=e86]: Sauce Labs Onesie
              - generic [ref=e87]: Rib snap infant onesie for the junior automation engineer in development. Reinforced 3-snap bottom closure, two-needle hemmed sleeved and bottom won't unravel.
            - generic [ref=e88]:
              - generic [ref=e89]: $7.99
              - button "Add to cart" [ref=e90] [cursor=pointer]
        - generic [ref=e91]:
          - button "View details for Test.allTheThings() T-Shirt (Red)" [ref=e93] [cursor=pointer]:
            - img "Test.allTheThings() T-Shirt (Red)"
          - generic [ref=e94]:
            - generic [ref=e95]:
              - button "View details for Test.allTheThings() T-Shirt (Red)" [ref=e96] [cursor=pointer]:
                - generic [ref=e97]: Test.allTheThings() T-Shirt (Red)
              - generic [ref=e98]: This classic Sauce Labs t-shirt is perfect to wear when cozying up to your keyboard to automate a few tests. Super-soft and comfy ringspun combed cotton.
            - generic [ref=e99]:
              - generic [ref=e100]: $15.99
              - button "Add to cart" [ref=e101] [cursor=pointer]
  - contentinfo [ref=e102]:
    - list [ref=e103]:
      - listitem [ref=e104]:
        - link "X" [ref=e105] [cursor=pointer]:
          - /url: https://x.com/saucelabs
      - listitem [ref=e106]:
        - link "Facebook" [ref=e107] [cursor=pointer]:
          - /url: https://www.facebook.com/saucelabs
      - listitem [ref=e108]:
        - link "LinkedIn" [ref=e109] [cursor=pointer]:
          - /url: https://www.linkedin.com/company/sauce-labs/
    - generic [ref=e110]: © 2026 Sauce Labs. All Rights Reserved. Terms of Service | Privacy Policy
```

# Test source

```ts
  1   | import { test, expect } from "../../fixtures/baseFixture.js";
  2   | import productsData from "../../test-data/inventory/products.json" with { type: "json" };
  3   | import { SORT_OPTIONS, TITLES } from "../../utils/constants/constants.js";
  4   | import { logger } from "../../utils/logging/logger.js";
  5   | 
  6   | //JIRA
  7   | test.describe("Inventory / Products Module @regression", () => {
  8   |   // All tests here need an authenticated session
  9   |   test.beforeEach(async ({ loggedInPage }) => {
  10  |     // loggedInPage fixture already logs in and lands on inventory page
  11  |     void loggedInPage;
  12  |   });
  13  | 
  14  |   test("TC_INV_01: inventory page title and product count @smoke", async ({
  15  |     inventoryPage,
  16  |   }) => {
  17  |     const expectedProductCount = productsData.products.length;
  18  |     logger.info("Starting inventory page title and product count verification");
  19  |     await expect(inventoryPage.pageTitle).toHaveText(TITLES.PRODUCTS);
  20  |     expect(await inventoryPage.getProductCount()).toBe(expectedProductCount);
  21  |     logger.info(
  22  |       `Verified inventory title "${TITLES.PRODUCTS}" and product count ${expectedProductCount}`,
  23  |     );
  24  |   });
  25  | 
  26  |   test("TC_INV_02: every product has a name, price and image", async ({
  27  |     inventoryPage,
  28  |   }) => {
  29  |     logger.info("Starting inventory product elements verification");
  30  |     const count = await inventoryPage.getProductCount();
  31  |     expect(await inventoryPage.count(inventoryPage.itemNames)).toBe(count);
  32  |     expect(await inventoryPage.count(inventoryPage.itemPrices)).toBe(count);
> 33  |     expect(await inventoryPage.count(inventoryPage.itemImages)).toBe(count);
      |                                                                 ^ Error: expect(received).toBe(expected) // Object.is equality
  34  |     logger.info(`Verified names, prices, and images for ${count} products`);
  35  |   });
  36  | 
  37  |   // test("TC_INV_03: all expected product names are present", async ({
  38  |   //   inventoryPage,
  39  |   // }) => {
  40  |   //   logger.info("Starting expected inventory product names verification");
  41  |   //   const names = await inventoryPage.getProductNames();
  42  |   //   const expectedNames = productsData.products.map((p) => p.name);
  43  |   //   await expect(names.sort()).toEqual(expectedNames.sort());
  44  |   //   logger.info(`Verified ${names.length} expected product names`);
  45  |   // });
  46  | 
  47  |   // test("TC_INV_04: sort products Name A to Z @smoke", async ({
  48  |   //   inventoryPage,
  49  |   // }) => {
  50  |   //   logger.info("Starting name A to Z sorting verification");
  51  |   //   await inventoryPage.sortBy(SORT_OPTIONS.NAME_A_TO_Z);
  52  |   //   const names = await inventoryPage.getProductNames();
  53  |   //   const sorted = [...names].sort((a, b) => a.localeCompare(b));
  54  |   //   expect(names).toEqual(sorted);
  55  |   //   logger.info(`Verified name A to Z sorting: ${names.join(", ")}`);
  56  |   // });
  57  | 
  58  |   // test("TC_INV_05: sort products Name Z to A", async ({ inventoryPage }) => {
  59  |   //   logger.info("Starting name Z to A sorting verification");
  60  |   //   await inventoryPage.sortBy(SORT_OPTIONS.NAME_Z_TO_A);
  61  |   //   const names = await inventoryPage.getProductNames();
  62  |   //   const sorted = [...names].sort((a, b) => b.localeCompare(a));
  63  |   //   expect(names).toEqual(sorted);
  64  |   //   logger.info(`Verified name Z to A sorting: ${names.join(", ")}`);
  65  |   // });
  66  | 
  67  |   // test("TC_INV_06: sort products Price low to high", async ({
  68  |   //   inventoryPage,
  69  |   // }) => {
  70  |   //   logger.info("Starting price low to high sorting verification");
  71  |   //   await inventoryPage.sortBy(SORT_OPTIONS.PRICE_LOW_TO_HIGH);
  72  |   //   const prices = await inventoryPage.getProductPrices();
  73  |   //   const sorted = [...prices].sort((a, b) => a - b);
  74  |   //   expect(prices).toEqual(sorted);
  75  |   //   logger.info(`Verified low to high price sorting: ${prices.join(", ")}`);
  76  |   // });
  77  | 
  78  |   // test("TC_INV_07: sort products Price high to low", async ({
  79  |   //   inventoryPage,
  80  |   // }) => {
  81  |   //   logger.info("Starting price high to low sorting verification");
  82  |   //   await inventoryPage.sortBy(SORT_OPTIONS.PRICE_HIGH_TO_LOW);
  83  |   //   const prices = await inventoryPage.getProductPrices();
  84  |   //   const sorted = [...prices].sort((a, b) => b - a);
  85  |   //   expect(prices).toEqual(sorted);
  86  |   //   logger.info(`Verified high to low price sorting: ${prices.join(", ")}`);
  87  |   // });
  88  | 
  89  |   // test("TC_INV_08: add single product updates cart badge @smoke", async ({
  90  |   //   inventoryPage,
  91  |   // }) => {
  92  |   //   logger.info("Starting add single product to cart verification");
  93  |   //   const productName = productsData.singleProductName;
  94  |   //   await inventoryPage.addProductToCart(productName);
  95  |   //   expect(await inventoryPage.getCartCount()).toBe(1);
  96  |   //   logger.info(`Verified ${productName} increased cart badge count to 1`);
  97  |   // });
  98  | 
  99  |   // test("TC_INV_09: add multiple products updates cart badge", async ({
  100 |   //   inventoryPage,
  101 |   // }) => {
  102 |   //   const productNames = productsData.multipleTestProducts;
  103 |   //   logger.info(
  104 |   //     `Starting add multiple products verification: ${productNames.join(", ")}`,
  105 |   //   );
  106 |   //   await inventoryPage.addMultipleProducts(productNames);
  107 |   //   expect(await inventoryPage.getCartCount()).toBe(productNames.length);
  108 |   //   logger.info(
  109 |   //     `Verified cart badge count increased to ${productNames.length}`,
  110 |   //   );
  111 |   // });
  112 | 
  113 |   // test("TC_INV_10: remove product from inventory decreases badge", async ({
  114 |   //   inventoryPage,
  115 |   // }) => {
  116 |   //   const productName = productsData.singleProductName;
  117 |   //   logger.info("Starting remove product from inventory verification");
  118 |   //   await inventoryPage.addProductToCart(productName);
  119 |   //   expect(await inventoryPage.getCartCount()).toBe(1);
  120 |   //   await inventoryPage.removeProductFromCart(productName);
  121 |   //   expect(await inventoryPage.getCartCount()).toBe(0);
  122 |   //   logger.info(
  123 |   //     `Verified removing ${productName} returned cart badge from 1 to 0`,
  124 |   //   );
  125 |   // });
  126 | 
  127 |   // test("TC_INV_11: open product details page", async ({
  128 |   //   inventoryPage,
  129 |   //   page,
  130 |   // }) => {
  131 |   //   const productName = productsData.singleProductName;
  132 |   //   logger.info("Starting product details page verification");
  133 |   //   await inventoryPage.openProductDetails(productName);
```