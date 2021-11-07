## Unit Testing

In a perfect world, most of the code should be covered by unit tests, except for the low-level stuff (i.e., OpenGL, OpenAL and system calls).

Unit tests are run by GitHub whenever new commits are pushed to the master branch. To manually run them, generate project files with `BUILD_TESTS=ON` and execute `ctest -C RelWithDebInfo` from the build directory.

## Functional Testing

### Limbo

[limbo](https://github.com/seedhartha/reone-limbo) is a barebone game intended for functional testing of reone. Launch reone with limbo as game directory and use console command `warp` to load one of the modules.

|Module|Description|
|-|-|
|m01aa|TBD|