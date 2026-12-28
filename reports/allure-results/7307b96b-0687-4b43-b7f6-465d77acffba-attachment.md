# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: E2E\purchaseJourney.spec.js >> E2E - Purchase Journey @e2e >> TC_E2E_01: student can follow the full purchase flow from login to confirmation @smoke
- Location: tests\E2E\purchaseJourney.spec.js:15:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=28532
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=28532
  - [pid=28532] <gracefully close start>
  - [pid=28532] <kill>
  - [pid=28532] <will force kill>
  - [pid=28532] <process did exit: exitCode=3236495362, signal=null>
  - [pid=28532] starting temporary directories cleanup
  - [pid=28532] finished temporary directories cleanup
  - [pid=28532] <gracefully close end>

```