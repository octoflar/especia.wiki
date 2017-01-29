# Building and installing [![Build Status](https://travis-ci.org/octoflar/especia.svg?branch=master)](https://travis-ci.org/octoflar/especia)

Building this software requires [CMake](https://cmake.org) and a compiler that implements the ISO/IEC 14882:2011 norm, also known as [C++11](https://en.wikipedia.org/w/index.php?title=C%2B%2B11&oldid=749436298).

To build and test the Especia software `cd` into the project root directory and type:

    mkdir cmake-build-release
    cd cmake-build-release
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make all test

Your build runs fine, if the lines printed to the console read like:

``````
Test project especia/cmake-build-release
    Start 1: virtual-especid
1/4 Test #1: virtual-especid ..................   Passed    1.05 sec
    Start 2: stis-especiv
2/4 Test #2: stis-especiv .....................   Passed   38.56 sec
    Start 3: stis-especix
3/4 Test #3: stis-especix .....................   Passed   87.63 sec
    Start 4: uves-especia
4/4 Test #4: uves-especia .....................   Passed  905.95 sec

100% tests passed, 0 tests failed out of 4

Total Test time (real) = 1033.21 sec
``````

The `make test` command produces several HTML result files. You might want to compare them with the reference result files in the `resources` directory. Small differences in numbers are normal, however.

To complete the build and install process type `make install`. All executable files will be copied to your `$HOME/bin` directory. You may move them, however, to any other location.

Mac OS developers might want to create an [Xcode](https://developer.apple.com/xcode/) project. To create the Xcode project `cd` into the Especia root directory and type: 

    mkdir xcode-build
    cd xcode-build
    cmake -G Xcode ..
 
The Xcode project will be named `especia.xcodeproj`.

# Dependencies

Especia uses the [Linear Algebra Package](http://www.netlib.org/lapack/), which may already be pre-installed on your system as a shared or static library or a framework. CMake will detect it automatically. Consult your system documentation how to install and use the linear algebra library, if CMake does not detect it.

Many compilers support [OpenMP](http://www.openmp.org) directives for parallel programming. If enabled, Especia will run in parallel on multiple processors. CMake automatically enables OpenMP, if feasible.