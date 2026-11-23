- On AVR boards `double` is 32-bit, so `Calculator<double>` costs nothing extra there.
- On AVR boards the constant tables (built-in functions, units, constants,
  keywords and error texts) are in flash (`PROGMEM`). A lookup copies one entry
  into RAM at a time.
- On AVR, `errorText()` returns a flash pointer. Print it with
  `Serial.print(errorTextFlash(error))`, or copy it with `strcpy_P`.
- The Basic sketch fits an Uno with the limits `TINYCALC_MAX_OPS 32` and
  `TINYCALC_MAX_FUNCTIONS 2`: about 1.1 KB of the 2 KB RAM for globals and
  23.5 KB of the 32 KB flash. The defaults (64 operations, 4 functions) do not
  fit an Uno.
- `Math<T>` also exposes the numeric functions directly for use outside the parser.
- On the desktop, Arduino-Emulator's `Serial.available()` reports only input
  that is already buffered, so `tinycalc_basic` does not react to typed input.
  Use `tinycalc_repl` for interactive terminal use.
