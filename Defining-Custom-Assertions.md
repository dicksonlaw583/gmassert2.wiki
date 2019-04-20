# Defining Custom Assertions

Sometimes it is useful to define your own assertions to suit specific testing needs. To do this:

- Define a kernel script that takes 2 arguments (`got` and `expected`), and returns a Boolean value.
- (Optional) Define a debug-value script that turns received and/or expected values into a human-readable string.
- Create a developer-facing assertion script that calls `assert_operation()`.

## `assert_operation()`

`assert_operation()` takes up to 7 arguments, which can be adjusted to suit the display needs of your custom assertion:

- `got`: The value received by the assertion.
- `expected`: The reference value to check the `got` value against.
- `op`: The ID of a kernel script that takes `got` and `expected` as arguments.
- `invert`: `true` for failing when `op(got, expected)` returns `false`, `false` for failing when `op(got, expected)` returns `true`.
- `msg`: (Optional) The message to display when the assertion fails. Default: `"Assertion Failed!"`
- `debug_got`: (Optional) Can be `undefined` to display the `got` value in [debug format](Introduction#reading-debug-values), or the ID of a script that takes the `got` value and returns a human-readable string. Default: `undefined`
- `debug_expected`: (Optional) Can be `undefined` to display the `expected` value in [debug format](Introduction#reading-debug-values), a string explaining what is expected, or the ID of a script that takes the `expected` value and returns a human-readable string. Default: `undefined`

## `__gma_debug_value__()`

Sometimes it is useful to revert to the default debug format for received and/or expected values that are completely unexpected (e.g. `undefined` when a data structure ID is expected). For that, you can call the hidden function `__gma_debug_value__()` in the debug-value script(s).

## Example

You wish to create an assertion that verifies the existence of a key in a map. Start with the kernel script `__assert_map_exists__`:
```
///@function __assert_map_exists__(map, key)
///@param map The ID of the map to check
///@param key The key to check for in the map

return typeof(argument0) == "number" && ds_exists(argument0, ds_type_map) && ds_map_exists(argument0, argument1);
```
Since map IDs are virtually useless on their own, you can create a debug-value script that renders the map in JSON form. You should also handle cases where a completely unwanted value is received or the map ID does not exist:
```
///@function __debug_map_value__(val)
///@param val The value to derive a debug value from

// Can't possibly be a map ID?
if (typeof(argument0) != "number") {
  return __gma_debug_value__(argument0);
}
// Map doesn't exist?
if (!ds_exists(argument0, ds_type_map)) {
  return "(Map " + string(argument0) + ")\nDOES NOT EXIST";
}
// Show in JSON form
return "(Map " + string(argument0) + ")\n" + json_encode(argument0);
```
Now finish with the main developer-facing script:
```
///@function assert_map_has_key(got, expected_key, [msg])
///@param got The received value (should be a map ID).
///@param expected_key The key to expect in the map.
///@param [msg] (optional) The message to display if the assertion fails.

// Check number of arguments
if (argument_count != 2 && argument_count != 3) {
  show_error("Expected 2 or 3 arguments, got " + string(argument_count) + ".", true);
}
// Capture arguments
var got = argument[0],
    key = argument[1],
    message = "Map doesn't contain the expected key!";
if (argument_count == 3) {
  message = argument[2];
}
// Run assert_operation (debug_got overridden, debug_expected left as defaults)
assert_operation(got, key, __assert_map_exists__, false, message, __debug_map_value__);
```
