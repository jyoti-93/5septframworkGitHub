# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\checkout.spec.js >> Checkout Module @regression >> TC_CHECKOUT_CONFIRM_TEXT: confirmation text is displayed
- Location: tests\CheckoutPageTest\checkout.spec.js:98:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=10528
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=10528
  - [pid=10528] <gracefully close start>
  - [pid=10528] <kill>
  - [pid=10528] <will force kill>
  - [pid=10528] <process did exit: exitCode=3236495362, signal=null>
  - [pid=10528] starting temporary directories cleanup
  - [pid=10528] finished temporary directories cleanup
  - [pid=10528] <gracefully close end>

```