# Prerequisites

Building the Especia software requires [CMake](https://cmake.org) and a compiler that implements the ISO/IEC 14882:2011 norm, also known as [C++11](https://en.wikipedia.org/wiki/C%2B%2B11). If not installed already and not available within your system's package manager, you may use [Homebrew](https://brew.sh) for obtaining the required developer tools. In addition, Especia uses the [Linear Algebra Package](http://www.netlib.org/lapack/), which may already be included with your system's framework (as in macOS) or with your high performance numerical library (like Intel's Math Kernel Library or ATLAS). CMake will detect it automatically. Invoke your system's package manager (or Homebrew) to install the Linear Algebra Package, if CMake did not detect it.

Many compilers support [OpenMP](http://www.openmp.org) directives or C++-11 for parallel programming. Especia will exploit multiple processor cores automatically. The software is tested on various variants of macOS (including Big Sur on Intel and M1 machines) and Linux. 

# Building and installing

To build and test the Especia software `cd` into the project root directory and type:

    mkdir cmake-build-release
    cd cmake-build-release
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make all test

The lines printed to the console eventually read like:

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.00 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.00 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.55 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.00 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    0.39 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed    5.30 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed   11.43 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  112.58 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 129.71 sec*proc (4 tests)
unit       =   0.56 sec*proc (5 tests)

Total Test time (real) = 130.27 sec
```

Test failures can occur because computer architectures, libraries, and software compilers can differ in optimisation and numerics. The flavour test 6 is usually passed. You may ignore failures of flavour tests 7 - 9. Your build does definitely not run right, however, if any of the unit tests 1 - 5 fails. Flavour tests constitute selected end-to-end tests, each of which might yield an actual result which differs from my reference result, due to subtle differences in computer hardware and compiler software.  

The `make test` command produces several HTML result files. You might want to compare them with the reference result files in the `resources` folder of the build directory. Differences in numbers are normal, however, due to differences in computer numerics.

To complete the build and install process type `make install`. All executable files will be copied to your `$HOME/bin` directory by default. You may install them, however, to any other location by setting the `CMAKE_INSTALL_PREFIX` accordingly:

    mkdir cmake-build-release
    cd cmake-build-release
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=any/other/location ..
    make install

To uninstall Especia type:

    make uninstall

Developers using macOS might want to create an [Xcode](https://developer.apple.com/xcode/) project. To create the Xcode project `cd` into the Especia root directory and type: 

    mkdir xcode-build
    cd xcode-build
    cmake -G Xcode ..
 
The Xcode project will be named `especia.xcodeproj`.
