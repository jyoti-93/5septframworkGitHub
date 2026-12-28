# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: E2E\purchaseScenarios.spec.js >> Purchase scenarios @e2e @regression >> TC_E2E_04: complete two separate purchases in one session
- Location: tests\E2E\purchaseScenarios.spec.js:68:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=10540
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=10540
  - [pid=10540] <gracefully close start>
  - [pid=10540] <kill>
  - [pid=10540] <will force kill>
  - [pid=10540] <process did exit: exitCode=3236495362, signal=null>
  - [pid=10540] starting temporary directories cleanup
  - [pid=10540] finished temporary directories cleanup
  - [pid=10540] <gracefully close end>

```