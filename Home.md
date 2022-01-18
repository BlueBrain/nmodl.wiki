# FAQ

## Debug parser

Add `add_definitions("-DYYDBEUG=1")` in root CMakeLists.txt.

In `main.cpp` change line `NmodlDriver driver;` by `NModlDriver driver{true, true}`.