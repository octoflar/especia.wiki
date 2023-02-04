# Test benchmarks

The following paragraphs list the output of `make test` on different machines. Results are
summarized in the table below.

| Computer | Model | CPU | Cores | OS | Compiler | Math library | Total test time (s) |
|:-------- |:----- |:--- |:----- |:-- |:-------- |:------------ | -------------------:|
| [MacBook Air](https://support.apple.com/kb/SP825)                              | 2020 | Apple | 8 | macOS | Apple Clang | Apple vecLib  | 130 |
| [Mac mini](https://support.apple.com/kb/SP585)                                 | 2010 | x64   | 2 | macOS | Apple Clang | Apple vecLib  | 963 |
| [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) | 2021 | arm64 | 4 | Pi OS | GCC         | ATLAS         | 760 |
| Virtual machine                                                                | -    | x64   | 8 | Linux | Clang       | Intel MKL     | 262 |

## MacBook Air

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.00 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.00 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.55 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.00 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    0.39 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed    5.30 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed   11.43 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  112.58 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 129.71 sec*proc (4 tests)
unit       =   0.56 sec*proc (5 tests)

Total Test time (real) = 130.27 sec
```

## Mac mini

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.01 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.00 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    2.81 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.01 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    2.11 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed  102.81 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed  195.40 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  660.04 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 960.37 sec*proc (4 tests)
unit       =   2.83 sec*proc (5 tests)

Total Test time (real) = 963.21 sec
```

## Raspberry Pi 4

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
Test project /home/pi/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.01 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.01 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.21 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.01 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.01 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    1.02 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed   30.05 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed   88.35 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  639.89 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 759.30 sec*proc (4 tests)
unit       =   0.25 sec*proc (5 tests)

Total Test time (real) = 759.60 sec
```

## Virtual machine

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.01 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.01 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.13 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.04 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    0.43 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed   14.62 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed   28.75 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  218.16 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 261.96 sec*proc (4 tests)
unit       =   0.19 sec*proc (5 tests)

Total Test time (real) = 262.16 sec
```
