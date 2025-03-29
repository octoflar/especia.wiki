# Test benchmarks

The following paragraphs list the output of `make test` on different machines. Results are
summarized in the table below.

| Computer | Model | CPU | Cores | OS | Compiler | Math library | Total test time (s) |
|:-------- |:----- |:--- |:----- |:-- |:-------- |:------------ | -------------------:|
| [MacBook Air](https://support.apple.com/122209)                                | 2025 | Apple M4 | 10 | macOS | Apple Clang | Apple vecLib  | 106 |
| [Mac Studio](https://support.apple.com/kb/SP865)                               | 2022 | Apple M1 | 10 | macOS | Apple Clang | Apple vecLib  | 151 |
| [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) | 2020 | ARM v8   |  4 | Pi OS | GNU         | Arm PL      | 704 |

## MacBook Air (2025)
```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.00 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.00 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.40 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.00 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.00 sec
      Start  6: curcuma_test
 6/10 Test  #6: curcuma_test .....................   Passed    0.22 sec
      Start  7: oregano_test
 7/10 Test  #7: oregano_test .....................   Passed    2.67 sec
      Start  8: mascada_test
 8/10 Test  #8: mascada_test .....................   Passed    5.53 sec
      Start  9: azafran_test
 9/10 Test  #9: azafran_test .....................   Passed   97.47 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.05 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
feature    =   0.05 sec*proc (1 test)
flavour    = 105.88 sec*proc (4 tests)
unit       =   0.41 sec*proc (5 tests)

Total Test time (real) = 106.35 sec
```

## Mac Studio (2022)

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.01 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.01 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.87 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.00 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.00 sec
      Start  6: curcuma_test
 6/10 Test  #6: curcuma_test .....................   Passed    0.32 sec
      Start  7: oregano_test
 7/10 Test  #7: oregano_test .....................   Passed    3.44 sec
      Start  8: mascada_test
 8/10 Test  #8: mascada_test .....................   Passed    7.01 sec
      Start  9: azafran_test
 9/10 Test  #9: azafran_test .....................   Passed  139.39 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.09 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
feature    =   0.09 sec*proc (1 test)
flavour    = 150.15 sec*proc (4 tests)
unit       =   0.90 sec*proc (5 tests)

Total Test time (real) = 151.15 sec
```

## Raspberry Pi 4
```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.02 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.01 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    8.77 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.01 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.00 sec
      Start  6: curcuma_test
 6/10 Test  #6: curcuma_test .....................   Passed    2.47 sec
      Start  7: oregano_test
 7/10 Test  #7: oregano_test .....................   Passed   54.21 sec
      Start  8: mascada_test
 8/10 Test  #8: mascada_test .....................   Passed  102.67 sec
      Start  9: azafran_test
 9/10 Test  #9: azafran_test .....................   Passed  534.78 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.72 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
feature    =   0.72 sec*proc (1 test)
flavour    = 694.14 sec*proc (4 tests)
unit       =   8.81 sec*proc (5 tests)

Total Test time (real) = 703.68 sec
```
