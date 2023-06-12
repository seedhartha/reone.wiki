## Unit Tests

- Configure CMake project with `-D BUILD_TESTS=ON`
- Run unit tests: `ctest -VV -C RelWithDebInfo`

## Functional Testing

- Pick a module to test
- Examine module data in toolkit application
- Play through the module in vanilla engine using saved games or cheat codes to determine expected behaviour
- Launch reone in developer mode and warp to the module from the main menu
- Use console commands, e.g. `info`, `exec`, `listglobals`, `listlocals`