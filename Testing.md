## Unit Tests

- Run CMake with `-D BUILD_TESTS=ON`
- Run unit tests using `ctest -VV -C RelWithDebInfo`

## Functional Testing

- Use [scripts/extract.py](https://raw.githubusercontent.com/seedhartha/reone/master/scripts/extract.py) to extract game resources and convert them to human-readable format (only needs to be done once)
- Pick a module to test
- Play through the module in vanilla engine using saved games or cheat codes, and/or examine converted resources to determine expected behavior
- Launch reone in developer mode and warp to the module from the main menu
- ~~Use console commands, e.g. `info`, `exec`, `listglobals`, `listlocals`~~