# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\HooksBased\checkoutHooks.spec.js >> Checkout Module using Playwright hooks @regression @hooks >> TC_CHECKOUT_03: complete order - Customer with special char in last name @smoke
- Location: tests\CheckoutPageTest\HooksBased\checkoutHooks.spec.js:33:5

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=30632
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=30632
  - [pid=30632] <gracefully close start>
  - [pid=30632] <kill>
  - [pid=30632] <will force kill>
  - [pid=30632] <process did exit: exitCode=3236495362, signal=null>
  - [pid=30632] starting temporary directories cleanup
  - [pid=30632] finished temporary directories cleanup
  - [pid=30632] <gracefully close end>

```