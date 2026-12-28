# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: LoginPageTest\negativeLogin.spec.js >> Login - Negative @regression >> TC_LOGIN_LOCKED: locked-out user sees lockout error @smoke
- Location: tests\LoginPageTest\negativeLogin.spec.js:16:3

# Error details

```
Error: browserType.launch: Target page, context or browser has been closed
Browser logs:

<launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
<launched> pid=4728
Call log:
  - <launching> C:\Users\Ranjan\AppData\Local\ms-playwright\webkit-2413\Playwright.exe --inspector-pipe --disable-accelerated-compositing --headless --no-startup-window
  - <launched> pid=4728
  - [pid=4728] <gracefully close start>
  - [pid=4728] <kill>
  - [pid=4728] <will force kill>
  - [pid=4728] <process did exit: exitCode=3236495362, signal=null>
  - [pid=4728] starting temporary directories cleanup
  - [pid=4728] finished temporary directories cleanup
  - [pid=4728] <gracefully close end>

```