# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\checkout.spec.js >> Checkout Module @regression >> TC_CHECKOUT_RANDOM: complete order with randomly generated customer data 
- Location: tests\CheckoutPageTest\checkout.spec.js:110:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=2496
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=2496
  - [pid=2496] <gracefully close start>
  - [pid=2496] <kill>
  - [pid=2496] <will force kill>
  - [pid=2496] <process did exit: exitCode=3236495362, signal=null>
  - [pid=2496] starting temporary directories cleanup
  - [pid=2496] finished temporary directories cleanup
  - [pid=2496] <gracefully close end>

```