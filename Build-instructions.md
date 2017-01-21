# Building and installing

Building this software requires [CMake](https://cmake.org) and a compiler that implements the ISO/IEC 14882:2011 norm, also known as [C++11](https://en.wikipedia.org/w/index.php?title=C%2B%2B11&oldid=749436298).

To build and test the Especia software `cd` into the project root directory and type:

    mkdir cmake-build-release
    cd cmake-build-release
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make all test

Your build runs fine, if the lines printed to the console read like:

``````
Running tests...
Test project especia/cmake-build-release
    Start 3: stisx
1/3 Test #3: stisx ............................   Passed   38.42 sec
    Start 2: stisv
2/3 Test #2: stisv ............................   Passed   19.89 sec
    Start 1: synth
3/3 Test #1: synth ............................   Passed    1.35 sec

100% tests passed, 0 tests failed out of 3

Total Test time (real) =  59.66 sec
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