# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: E2E\purchaseScenarios.spec.js >> Purchase scenarios @e2e @regression >> TC_E2E_02: remove one cart item and purchase the remaining products
- Location: tests\E2E\purchaseScenarios.spec.js:20:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=37696
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=37696
  - [pid=37696] <gracefully close start>
  - [pid=37696] <kill>
  - [pid=37696] <will force kill>
  - [pid=37696] <process did exit: exitCode=3236495362, signal=null>
  - [pid=37696] starting temporary directories cleanup
  - [pid=37696] finished temporary directories cleanup
  - [pid=37696] <gracefully close end>

```