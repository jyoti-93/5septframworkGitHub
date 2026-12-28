# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: LoginPageTest\loginScenarios.spec.js >> standard user can log in successfully
- Location: tests\LoginPageTest\loginScenarios.spec.js:26:1

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=32820
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=32820
  - [pid=32820] <gracefully close start>
  - [pid=32820] <kill>
  - [pid=32820] <will force kill>
  - [pid=32820] <process did exit: exitCode=3236495362, signal=null>
  - [pid=32820] starting temporary directories cleanup
  - [pid=32820] finished temporary directories cleanup
  - [pid=32820] <gracefully close end>

```