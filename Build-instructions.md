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
Test project /Users/ralf/Developer/github/especia/cmake-build
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.01 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.00 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    1.01 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.00 sec
    Start 5: supersampling_test
5/9 Test #5: supersampling_test ...............   Passed    0.12 sec
    Start 6: especid_test
6/9 Test #6: especid_test .....................   Passed    0.67 sec
    Start 7: especiv_test
7/9 Test #7: especiv_test .....................   Passed   15.54 sec
    Start 8: especix_test
8/9 Test #8: especix_test .....................   Passed   41.93 sec
    Start 9: especia_test
9/9 Test #9: especia_test .....................   Passed  190.89 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
performance    = 249.03 sec*proc (4 tests)
sanity         =   0.12 sec*proc (1 test)
unit           =   1.02 sec*proc (4 tests)

Total Test time (real) = 250.18 sec
```

Failures may occur because computer architectures, libraries, and software compilers can differ in optimisation and numerics. You may ignore failures of the performance tests 6-9. Your build does definitely not run right, however, if any of the unit and sanity tests 1-5 fails.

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