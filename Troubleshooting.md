# The error function std::erf

If the `<cmath>`header of your C++ compiler does not declare the error function `std::erf` you will obtain an error message. For instance:

    src/main/cxx/section.cxx: In member function ‘void 
    RQ::section::integrals(double, double, double&, double&) const’:
    src/main/cxx/section.cxx:225:16: error: ‘std::erf’ has not been declared

Consider using a C++11 compliant compiler like [GCC 6](https://gcc.gnu.org/gcc-6/). If this is not feasible, then edit line 225 of section.cxx so that it reads

    222    void
    223    RQ::section::integrals(double x, double fwhm, double& p, double& q) const
    224    {    
    225        using ::erf; // was 'using std::erf; // since C++11'
    226        using std::exp;

and try to build the software again.

Since C99 many C compilers declare the error function in the standard header `math.h`. Though `<cmath>` usually sources `math.h`, the non-compliant C++ compilers often import the error function into the global `::` rather than the standard `std::` namespace.