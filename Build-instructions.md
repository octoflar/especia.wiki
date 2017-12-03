# Building and installing [![Build Status](https://travis-ci.org/octoflar/especia.svg?branch=master)](https://travis-ci.org/octoflar/especia)

Building this software requires [CMake](https://cmake.org) and a compiler that implements the ISO/IEC 14882:2011 norm, also known as [C++11](https://en.wikipedia.org/wiki/C%2B%2B11).

To build and test the Especia software `cd` into the project root directory and type:

    mkdir cmake-build-release
    cd cmake-build-release
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make all test

Your build runs fine, if the lines printed to the console read like:

```
Running tests...
Test project /github/especia/cmake-build-release
    Start 1: integrator_test
1/7 Test #1: integrator_test ..................   Passed    0.01 sec
    Start 2: optimizer_test
2/7 Test #2: optimizer_test ...................   Passed    1.77 sec
    Start 3: profiles_test
3/7 Test #3: profiles_test ....................   Passed    0.00 sec
    Start 4: especid_test
4/7 Test #4: especid_test .....................   Passed    1.13 sec
    Start 5: especiv_test
5/7 Test #5: especiv_test .....................   Passed   34.29 sec
    Start 6: especix_test
6/7 Test #6: especix_test .....................   Passed   83.07 sec
    Start 7: especia_test
7/7 Test #7: especia_test .....................   Passed  327.48 sec

100% tests passed, 0 tests failed out of 7

Label Time Summary:
integration    =   1.13 sec (1 test)
system         = 444.84 sec (3 tests)
unit           =   1.78 sec (3 tests)

Total Test time (real) = 447.77 sec
```

Failures may occur because computer architectures, libraries, and software compilers can differ in numerics. Your build does definitely not run right, if any of tests 1-3 or all of tests 4-7 fail.

The `make test` command produces several HTML result files. You might want to compare them with the reference result files in the `resources` folder of the build directory. Small differences in numbers are normal, however.

To complete the build and install process type `make install`. All executable files will be copied to your `$HOME/bin` directory by default. You may install them, however, to any other location by setting the `CMAKE_INSTALL_PREFIX` accordingly:

    mkdir cmake-build-release
    cd cmake-build-release
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=any/other/location ..
    make install

To uninstall Especia type:

    make uninstall

Mac OS developers might want to create an [Xcode](https://developer.apple.com/xcode/) project. To create the Xcode project `cd` into the Especia root directory and type: 

    mkdir xcode-build
    cd xcode-build
    cmake -G Xcode ..
 
The Xcode project will be named `especia.xcodeproj`.

# Dependencies

Especia uses the [Linear Algebra Package](http://www.netlib.org/lapack/), which may already be pre-installed on your system as a shared or static library or a framework. CMake will detect it automatically. Consult your system documentation how to install and use the linear algebra library, if CMake does not detect it.

Many compilers support [OpenMP](http://www.openmp.org) directives or C++-11 for parallel programming. Especia will automatically run in parallel on multiple processors, if feasible.