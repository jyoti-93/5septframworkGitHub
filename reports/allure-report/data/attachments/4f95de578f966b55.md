# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CartPageTest\cart.spec.js >> Cart Module @regression >> TC_CART_06: continue shopping returns to inventory
- Location: tests\CartPageTest\cart.spec.js:66:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=20904
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=20904
  - [pid=20904] <gracefully close start>
  - [pid=20904] <kill>
  - [pid=20904] <will force kill>
  - [pid=20904] <process did exit: exitCode=3236495362, signal=null>
  - [pid=20904] starting temporary directories cleanup
  - [pid=20904] finished temporary directories cleanup
  - [pid=20904] <gracefully close end>

```