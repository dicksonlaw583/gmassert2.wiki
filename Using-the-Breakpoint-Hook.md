# Using the Breakpoint Hook

GMAssert comes with a `__GMA_BREAKPOINT__` script that may be optionally exported from the extension. This is for when you wish to add a debugger breakpoint and/or additional reporting behaviours for when an assertion fails.

## Adding a Breakpoint

Open the `__GMA_BREAKPOINT__` script, select the `var __GMA_MY_BREAKPOINT__ = true;` line and press F9 to place a breakpoint on it. Whenever an assertion fails in debug mode (F6), it will stop here before showing the error message. This allows you to easily inspect runtime states that lead to errors, without relying on user reflexes.

## Adding Additional Behaviours

`__GMA_BREAKPOINT__` receives 3 arguments from the failed assertion:

- `message`: The error message that the failed assertion intends to display.
- `got`: The value received by the failed assertion.
- `expected`: The value expected by the failed assertion.

You can replace the `/* Additional reporting behaviours here */` line with additional reporting code. This allows you to log the assertion failures in a file or submit requests to an online API, for example.

## Preventing the Default Popup Message

To prevent the default error message from appearing, change the last line from `return false;` to `return true;`.
