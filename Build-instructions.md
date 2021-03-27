# Prerequisites

Building the Especia software requires [CMake](https://cmake.org) and a compiler that implements the ISO/IEC 14882:2011 norm, also known as [C++11](https://en.wikipedia.org/wiki/C%2B%2B11). If not installed already and not available within your system's package manager, you may use [Homebrew](https://brew.sh) for obtaining the required developer tools. In addition, Especia uses the [Linear Algebra Package](http://www.netlib.org/lapack/), which may already be included with your system's framework (as in macOS) or with your high performance numerical library (like Intel's Math Kernel Library). CMake will detect it automatically. Invoke your system's package manager (or Homebrew) to install the Linear Algebra Package, if CMake did not detect it.

Many compilers support [OpenMP](http://www.openmp.org) directives or C++-11 for parallel programming. Especia will exploit multiple processor cores automatically. The software is tested on various variants of macOS (including Big Sur on Intel and M1 machines) and Linux. 

# Building and installing [![Build Status](https://travis-ci.org/octoflar/especia.svg?branch=master)](https://travis-ci.org/octoflar/especia)

To build and test the Especia software `cd` into the project root directory and type:

    mkdir cmake-build-release
    cd cmake-build-release
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make all test

The lines printed to the console eventually read like (here ran on a [MacBook Air M1 2020](https://support.apple.com/kb/SP825) and a [Mac mini 2010](https://support.apple.com/kb/SP585) 2.4 GHz Intel Core 2 Duo):

```
Running tests...
Test project Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.46 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.25 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.83 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.28 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.25 sec
      Start  6: doublet_test
 6/10 Test  #6: doublet_test .....................   Passed    1.08 sec
      Start  7: especid_test
 7/10 Test  #7: especid_test .....................   Passed    0.37 sec
      Start  8: especiv_test
 8/10 Test  #8: especiv_test .....................   Passed    5.77 sec
      Start  9: especix_test
 9/10 Test  #9: especix_test .....................   Passed   11.14 sec
      Start 10: especia_test
10/10 Test #10: especia_test .....................   Passed  104.79 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
integration    =   1.46 sec*proc (2 tests)
performance    = 121.69 sec*proc (3 tests)
unit           =   2.06 sec*proc (5 tests)

Total Test time (real) = 125.21 sec
```
```
Running tests...
Test project Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.01 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.01 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    2.85 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.01 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.01 sec
      Start  6: doublet_test
 6/10 Test  #6: doublet_test .....................   Passed    0.31 sec
      Start  7: especid_test
 7/10 Test  #7: especid_test .....................   Passed    2.16 sec
      Start  8: especiv_test
 8/10 Test  #8: especiv_test .....................   Passed  102.40 sec
      Start  9: especix_test
 9/10 Test  #9: especix_test .....................   Passed  189.95 sec
      Start 10: especia_test
10/10 Test #10: especia_test .....................   Passed  571.66 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
integration    =   2.46 sec*proc (2 tests)
performance    = 864.01 sec*proc (3 tests)
unit           =   2.88 sec*proc (5 tests)

Total Test time (real) = 869.37 sec
```

Test failures can occur because computer architectures, libraries, and software compilers can differ in optimisation and numerics. The integration test 6 & 7 are usually passed. You may ignore failures of performance tests 8 - 10. Your build does definitely not run right, however, if any of the unit tests 1 - 5 fails (integration and performance tests constitute selected end-to-end tests, each of which might yield an actual result which differs from the optimal result, due to subtle differences in computer hardware and software numerics).  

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
