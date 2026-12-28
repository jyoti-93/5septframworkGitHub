# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\HooksBased\checkoutHooks.spec.js >> Checkout Module using Playwright hooks @regression @hooks >> TC_CHECKOUT_CONFIRM_TEXT: confirmation text is displayed
- Location: tests\CheckoutPageTest\HooksBased\checkoutHooks.spec.js:122:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=11212
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=11212
  - [pid=11212] <gracefully close start>
  - [pid=11212] <kill>
  - [pid=11212] <will force kill>
  - [pid=11212] <process did exit: exitCode=3236495362, signal=null>
  - [pid=11212] starting temporary directories cleanup
  - [pid=11212] finished temporary directories cleanup
  - [pid=11212] <gracefully close end>

```