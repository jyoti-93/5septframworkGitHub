# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\HooksBased\checkoutHooks.spec.js >> Checkout Module using Playwright hooks @regression @hooks >> TC_CHECKOUT_CANCEL: cancel on info step returns to cart
- Location: tests\CheckoutPageTest\HooksBased\checkoutHooks.spec.js:95:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=19684
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=19684
  - [pid=19684] <gracefully close start>
  - [pid=19684] <kill>
  - [pid=19684] <will force kill>
  - [pid=19684] <process did exit: exitCode=3236495362, signal=null>
  - [pid=19684] starting temporary directories cleanup
  - [pid=19684] finished temporary directories cleanup
  - [pid=19684] <gracefully close end>

```