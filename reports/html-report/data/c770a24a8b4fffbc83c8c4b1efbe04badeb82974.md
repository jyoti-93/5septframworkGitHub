# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CartPageTest\cart.spec.js >> Cart Module @regression >> TC_CART_05: product price is correct in cart
- Location: tests\CartPageTest\cart.spec.js:56:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=6888
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=6888
  - [pid=6888] <gracefully close start>
  - [pid=6888] <kill>
  - [pid=6888] <will force kill>
  - [pid=6888] <process did exit: exitCode=3236495362, signal=null>
  - [pid=6888] starting temporary directories cleanup
  - [pid=6888] finished temporary directories cleanup
  - [pid=6888] <gracefully close end>

```