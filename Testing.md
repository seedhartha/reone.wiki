## Unit Testing

In a perfect world, most of the code should be covered by unit tests, except for the low-level stuff (i.e., OpenGL, OpenAL and system calls).

Unit tests are run by GitHub whenever new commits are pushed to the master branch. To manually run them, generate project files with `BUILD_TESTS=ON` and execute `ctest -C RelWithDebInfo` from the build directory.

## Functional Testing

Single best way to test reone is to test it against original games. Use [scripts/extract.py](https://raw.githubusercontent.com/seedhartha/reone/master/scripts/extract.py) to extract and convert game resources to human-readable formats, then analyze these resources to determine expected behavior.