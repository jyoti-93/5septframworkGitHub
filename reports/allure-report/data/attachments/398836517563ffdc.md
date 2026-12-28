# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: LoginPageTest\loginDataDriver.spec.js >> Data driven test for performance
- Location: tests\LoginPageTest\loginDataDriver.spec.js:6:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=4620
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=4620
  - [pid=4620] <gracefully close start>
  - [pid=4620] <kill>
  - [pid=4620] <will force kill>
  - [pid=4620] <process did exit: exitCode=3236495362, signal=null>
  - [pid=4620] starting temporary directories cleanup
  - [pid=4620] finished temporary directories cleanup
  - [pid=4620] <gracefully close end>

```