# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: E2E\purchaseScenarios.spec.js >> Purchase scenarios @e2e @regression >> TC_E2E_03: reset the cart and complete a fresh purchase
- Location: tests\E2E\purchaseScenarios.spec.js:43:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=39152
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=39152
  - [pid=39152] <gracefully close start>
  - [pid=39152] <kill>
  - [pid=39152] <will force kill>
  - [pid=39152] <process did exit: exitCode=3236495362, signal=null>
  - [pid=39152] starting temporary directories cleanup
  - [pid=39152] finished temporary directories cleanup
  - [pid=39152] <gracefully close end>

```