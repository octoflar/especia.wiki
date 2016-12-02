# Building the software

Building this software requires [CMake](https://cmake.org) 3.6 and a compiler that implements the ISO/IEC 14882:2011 norm, also known as [C++11](https://en.wikipedia.org/w/index.php?title=C%2B%2B11&oldid=749436298). In particular, the `<cmath>` header [[must declare|Troubleshooting#the-error-function-stderf]] the error function `std::erf`.

To build and test the Especia software `cd` into the project root directory and type:

    mkdir cmake-build
    cd cmake-build
    cmake ..
    make check

Especia uses the [Linear Algebra Package](http://www.netlib.org/lapack/), which may already be pre-installed on your system as a shared or static library or a framework. CMake will detect it automatically. Consult your system documentation how to install and use the linear algebra library, if CMake does not detect it.

Many compilers support [OpenMP](http://www.openmp.org) directives for parallel programming. If enabled, Especia will run in parallel on multiple processors. CMake automatically enables OpenMP, if feasible.

Error statements issued by `make check` and caused by small differences in numerics between the reference system (my notebook with Xcode compiler) and the target system (your supercomputer with Intel compiler) are normal. Open the `check.html` file created by `make check` in a new window of your web browser.

    Section     Start Wavelength (Å)    End Wavelength (Å)  ...  Data Points    Cost      Cost per Data Point
    C_I_1560    3355.00                 3359.00             ...  321            159.77    0.50
    C_I_1656    3562.01                 3567.00             ...  400            171.89    0.43

Then compare the upper table that has three rows, one of which is the table header as shown above, with the corresponding table in the original `resources/synth.html`. If the numbers in the cost column are the same in both tables, your installation is OK.

To complete the build and install process type `make install`. This will copy all executable files to your `$HOME/bin` directory. You may move them, however, to any other location.

Mac OS users may want to create an [Xcode](https://developer.apple.com/xcode/) project. To create the Xcode project `cd` into the project root directory and type: 

    mkdir xcode-build
    cd xcode-build
    cmake -G Xcode ..
 
The Xcode project will be named `especia.xcodeproj`.