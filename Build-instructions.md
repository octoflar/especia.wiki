# Building the software

Building this software requires [CMake](https://cmake.org) 3.6 and a compiler that implements the ISO/IEC 14882:2011 norm, also known as [C++11](https://en.wikipedia.org/w/index.php?title=C%2B%2B11&oldid=749436298). In particular, the `<cmath>` header [[must declare|Troubleshooting#the-error-function-stderf]] the error function `std::erf`.

To build and test the Especia software `cd` into the project root directory and type:

    mkdir cmake-build
    cd cmake-build
    cmake ..
    make check

If the last lines printed to the console look like

    [100%] The check is passed, if the next two lines issue the number 1.
    1
    1
    [100%] Built target check

your build runs fine. The `make check` command produces the file `check.html`. Yo may want to compare it with the reference file `resources/synth.html`. Small differences in numerics are normal, however. To complete the build and install process type `make install`. All executable files will be copied to your `$HOME/bin` directory. You may move them, however, to any other location.

Especia uses the [Linear Algebra Package](http://www.netlib.org/lapack/), which may already be pre-installed on your system as a shared or static library or a framework. CMake will detect it automatically. Consult your system documentation how to install and use the linear algebra library, if CMake does not detect it.

Many compilers support [OpenMP](http://www.openmp.org) directives for parallel programming. If enabled, Especia will run in parallel on multiple processors. CMake automatically enables OpenMP, if feasible.

Mac OS users may want to create an [Xcode](https://developer.apple.com/xcode/) project. To create the Xcode project `cd` into the project root directory and type: 

    mkdir xcode-build
    cd xcode-build
    cmake -G Xcode ..
 
The Xcode project will be named `especia.xcodeproj`.
