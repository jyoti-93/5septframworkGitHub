# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\checkoutScenarios.spec.js >> checkout validates required customer information
- Location: tests\CheckoutPageTest\checkoutScenarios.spec.js:14:1

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=30856
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=30856
  - [pid=30856] <gracefully close start>
  - [pid=30856] <kill>
  - [pid=30856] <will force kill>
  - [pid=30856] <process did exit: exitCode=3236495362, signal=null>
  - [pid=30856] starting temporary directories cleanup
  - [pid=30856] finished temporary directories cleanup
  - [pid=30856] <gracefully close end>

```