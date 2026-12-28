# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\checkout.spec.js >> Checkout Module @regression >> TC_CHECKOUT_01: complete order - Standard US customer @smoke
- Location: tests\CheckoutPageTest\checkout.spec.js:17:5

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=37940
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=37940
  - [pid=37940] <gracefully close start>
  - [pid=37940] <kill>
  - [pid=37940] <will force kill>
  - [pid=37940] <process did exit: exitCode=3236495362, signal=null>
  - [pid=37940] starting temporary directories cleanup
  - [pid=37940] finished temporary directories cleanup
  - [pid=37940] <gracefully close end>

```