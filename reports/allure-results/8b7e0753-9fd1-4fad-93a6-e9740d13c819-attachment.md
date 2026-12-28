# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\checkout.spec.js >> Checkout Module @regression >> TC_CHECKOUT_05: validation - Missing last name
- Location: tests\CheckoutPageTest\checkout.spec.js:50:5

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=20504
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=20504
  - [pid=20504] <gracefully close start>
  - [pid=20504] <kill>
  - [pid=20504] <will force kill>
  - [pid=20504] <process did exit: exitCode=3236495362, signal=null>
  - [pid=20504] starting temporary directories cleanup
  - [pid=20504] finished temporary directories cleanup
  - [pid=20504] <gracefully close end>

```