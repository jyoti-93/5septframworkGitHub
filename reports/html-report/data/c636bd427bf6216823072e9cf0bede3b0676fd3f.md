# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: E2E\HooksBased\purchaseJourneyHooks.spec.js >> E2E purchase journey using hooks @e2e @hooks >> TC_E2E_HOOKS_01: complete a purchase from login through confirmation
- Location: tests\E2E\HooksBased\purchaseJourneyHooks.spec.js:30:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=7536
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=7536
  - [pid=7536] <gracefully close start>
  - [pid=7536] <kill>
  - [pid=7536] <will force kill>
  - [pid=7536] <process did exit: exitCode=3236495362, signal=null>
  - [pid=7536] starting temporary directories cleanup
  - [pid=7536] finished temporary directories cleanup
  - [pid=7536] <gracefully close end>

```