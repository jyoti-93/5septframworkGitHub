# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\checkout.spec.js >> Checkout Module @regression >> TC_CHECKOUT_02: complete order - Indian customer @smoke
- Location: tests\CheckoutPageTest\checkout.spec.js:17:5

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=31828
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=31828
  - [pid=31828] <gracefully close start>
  - [pid=31828] <kill>
  - [pid=31828] <will force kill>
  - [pid=31828] <process did exit: exitCode=3236495362, signal=null>
  - [pid=31828] starting temporary directories cleanup
  - [pid=31828] finished temporary directories cleanup
  - [pid=31828] <gracefully close end>

```