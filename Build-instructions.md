# Prerequisites

Building the Especia software requires [CMake](https://cmake.org) and a compiler that implements the ISO/IEC 14882:2011 norm, also known as [C++11](https://en.wikipedia.org/wiki/C%2B%2B11). If not installed already and not available within your system's package manager, you may use [Homebrew](https://brew.sh) for obtaining the required developer tools. In addition, Especia uses the [Linear Algebra Package](http://www.netlib.org/lapack/), which may already be included with your system's framework (as in macOS) or with your high performance numerical library (like Intel's Math Kernel Library or ATLAS). CMake will detect it automatically. Invoke your system's package manager (or Homebrew) to install the Linear Algebra Package, if CMake did not detect it.

Many compilers support [OpenMP](http://www.openmp.org) directives or C++-11 for parallel programming. Especia will exploit multiple processor cores automatically. The software is tested on various variants of macOS (including Big Sur on Intel and M1 machines) and Linux. 

# Building and installing

To build and test the Especia software `cd` into the project root directory and type:

    mkdir cmake-build-release
    cd cmake-build-release
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make all test

The lines printed to the console eventually read like (here ran on a [MacBook Air M1 2020](https://support.apple.com/kb/SP825),
a [Mac mini 2010](https://support.apple.com/kb/SP585), and a [Raspberry Pi 4 Model B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)):

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.16 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.17 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.70 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.18 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.20 sec
      Start  6: especid_test
 6/10 Test  #6: especid_test .....................   Passed    1.10 sec
      Start  7: especiv_test
 7/10 Test  #7: especiv_test .....................   Passed    5.69 sec
      Start  8: especix_test
 8/10 Test  #8: especix_test .....................   Passed   11.11 sec
      Start  9: especia_test
 9/10 Test  #9: especia_test .....................   Passed  132.83 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.05 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
property    = 150.77 sec*proc (5 tests)
unit        =   1.41 sec*proc (5 tests)

Total Test time (real) = 152.19 sec
```
```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.01 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.01 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    2.81 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.01 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.01 sec
      Start  6: especid_test
 6/10 Test  #6: especid_test .....................   Passed    2.26 sec
      Start  7: especiv_test
 7/10 Test  #7: especiv_test .....................   Passed  101.97 sec
      Start  8: especix_test
 8/10 Test  #8: especix_test .....................   Passed  188.54 sec
      Start  9: especia_test
 9/10 Test  #9: especia_test .....................   Passed  574.62 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.34 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
property    = 867.73 sec*proc (5 tests)
unit        =   2.83 sec*proc (5 tests)

Total Test time (real) = 870.57 sec
```
```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.01 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.01 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.25 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.01 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.01 sec
      Start  6: especid_test
 6/10 Test  #6: especid_test .....................   Passed    1.06 sec
      Start  7: especiv_test
 7/10 Test  #7: especiv_test .....................   Passed   38.42 sec
      Start  8: especix_test
 8/10 Test  #8: especix_test .....................   Passed  105.20 sec
      Start  9: especia_test
 9/10 Test  #9: especia_test .....................   Passed  530.20 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.07 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
property    = 674.96 sec*proc (5 tests)
unit        =   0.28 sec*proc (5 tests)

Total Test time (real) = 675.27 sec
```

Test failures can occur because computer architectures, libraries, and software compilers can differ in optimisation and numerics. The property test 6 is usually passed. You may ignore failures of property tests 7 - 10. Your build does definitely not run right, however, if any of the unit tests 1 - 5 fails. Property tests constitute selected end-to-end tests, each of which might yield an actual result which differs from my reference result, due to subtle differences in computer hardware and compiler software.  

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
