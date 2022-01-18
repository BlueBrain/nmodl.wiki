# FAQ

## Debug parser for mod files

Add `add_definitions("-DYYDEBUG=1")` in root CMakeLists.txt.

In `main.cpp` change line `NmodlDriver driver;` by `NModlDriver driver{true, true}`.