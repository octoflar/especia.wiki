# Test benchmarks

The following paragraphs list the output of `ctest -C Release` on different machines. Results are
summarized in the table below.

| Computer | Model | CPU | Cores | OS | Compiler | Math library | Total test time (s) |
|:-------- |:----- |:--- |:----- |:-- |:-------- |:------------ | -------------------:|
| [MacBook Air](https://support.apple.com/122209)                                | 2025 | Apple M4 | 10 | macOS | Apple Clang | Apple vecLib  | 71 |
| [Mac Studio](https://support.apple.com/kb/SP865)                               | 2022 | Apple M1 | 10 | macOS | Apple Clang | Apple vecLib  | 136 |
| [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) | 2020 | ARM v8   |  4 | Pi OS | GCC         | Arm PL      | 692 |

## MacBook Air (2025)
```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.01 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.00 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.36 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.00 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.00 sec
      Start  6: curcuma_test
 6/10 Test  #6: curcuma_test .....................   Passed    0.22 sec
      Start  7: oregano_test
 7/10 Test  #7: oregano_test .....................   Passed    2.74 sec
      Start  8: mascada_test
 8/10 Test  #8: mascada_test .....................   Passed    5.81 sec
      Start  9: azafran_test
 9/10 Test  #9: azafran_test .....................   Passed   61.62 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.05 sec

100% tests passed out of 10

Label Time Summary:
functional    =  70.44 sec*proc (5 tests)
unit          =   0.38 sec*proc (5 tests)

Total Test time (real) =  70.82 sec
```

## Mac Studio (2022)

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.01 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.00 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.77 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.00 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.00 sec
      Start  6: curcuma_test
 6/10 Test  #6: curcuma_test .....................   Passed    0.33 sec
      Start  7: oregano_test
 7/10 Test  #7: oregano_test .....................   Passed    3.67 sec
      Start  8: mascada_test
 8/10 Test  #8: mascada_test .....................   Passed    7.02 sec
      Start  9: azafran_test
 9/10 Test  #9: azafran_test .....................   Passed  124.51 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.07 sec

100% tests passed out of 10

Label Time Summary:
functional    = 135.60 sec*proc (5 tests)
unit          =   0.78 sec*proc (5 tests)

Total Test time (real) = 136.39 sec
```

## Raspberry Pi 4
```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.04 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.01 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed   10.39 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.01 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.00 sec
      Start  6: curcuma_test
 6/10 Test  #6: curcuma_test .....................   Passed    2.36 sec
      Start  7: oregano_test
 7/10 Test  #7: oregano_test .....................   Passed   56.07 sec
      Start  8: mascada_test
 8/10 Test  #8: mascada_test .....................   Passed  112.61 sec
      Start  9: azafran_test
 9/10 Test  #9: azafran_test .....................   Passed  509.34 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.98 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
functional    = 681.36 sec*proc (5 tests)
unit          =  10.45 sec*proc (5 tests)

Total Test time (real) = 691.83 sec
```
