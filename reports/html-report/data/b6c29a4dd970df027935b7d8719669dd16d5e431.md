# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: InventoryPageTest\Inventory.spec.js >> Inventory / Products Module @regression >> TC_INV_02: every product has a name, price and image
- Location: tests\InventoryPageTest\Inventory.spec.js:26:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=36804
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=36804
  - [pid=36804] <gracefully close start>
  - [pid=36804] <kill>
  - [pid=36804] <will force kill>
  - [pid=36804] <process did exit: exitCode=3236495362, signal=null>
  - [pid=36804] starting temporary directories cleanup
  - [pid=36804] finished temporary directories cleanup
  - [pid=36804] <gracefully close end>

```