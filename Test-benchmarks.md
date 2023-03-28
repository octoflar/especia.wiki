# Test benchmarks

The following paragraphs list the output of `make test` on different machines. Results are
summarized in the table below.

| Computer | Model | CPU | Cores | OS | Compiler | Math library | Total test time (s) |
|:-------- |:----- |:--- |:----- |:-- |:-------- |:------------ | -------------------:|
| [MacBook Air](https://support.apple.com/kb/SP825)                              | 2020 | Apple | 8 | macOS | Apple Clang | Apple vecLib  | 130 |
| [Mac Studio](https://support.apple.com/kb/SP865)                              | 2022 | Apple | 10 | macOS | Apple Clang | Apple vecLib  | 92 |
| [Mac mini](https://support.apple.com/kb/SP585)                                 | 2010 | x64   | 2 | macOS | Apple Clang | Apple vecLib  | 935 |
| [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) | 2021 | arm64 | 4 | Pi OS | Clang       | LAPACK        | 550 |
| ThinkPad                                                                       | 2020 | x64   | 8 | Linux | Clang       | Intel MKL     | 198 |
| Virtual machine                                                                | -    | x64   | 8 | Linux | Clang       | Intel MKL     | 180 |

## MacBook Air

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.00 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.00 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.54 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.00 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    0.38 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed    5.26 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed   12.14 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  111.99 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 129.77 sec*proc (4 tests)
unit       =   0.55 sec*proc (5 tests)

Total Test time (real) = 130.32 sec
```

## Mac Studio

```
Running tests...
Test project ~/Developer/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.02 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.01 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.57 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.02 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.01 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    0.33 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed    3.67 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed    7.67 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed   79.92 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    =  91.60 sec*proc (4 tests)
unit       =   0.64 sec*proc (5 tests)

Total Test time (real) =  92.24 sec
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
3/9 Test #3: optimizer_test ...................   Passed    2.79 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.01 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    2.21 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed  102.76 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed  215.87 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  611.52 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 932.35 sec*proc (4 tests)
unit       =   2.81 sec*proc (5 tests)

Total Test time (real) = 935.18 sec
```

## Raspberry Pi 4

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.01 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.01 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.22 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.01 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    1.09 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed   31.65 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed   78.23 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  439.04 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 550.00 sec*proc (4 tests)
unit       =   0.25 sec*proc (5 tests)

Total Test time (real) = 550.27 sec
```

## ThinkPad

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.03 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.01 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.13 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.01 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    0.37 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed   11.54 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed   28.33 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  157.09 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 197.33 sec*proc (4 tests)
unit       =   0.18 sec*proc (5 tests)

Total Test time (real) = 197.51 sec
```

## Virtual machine

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
    Start 1: decompose_test
1/9 Test #1: decompose_test ...................   Passed    0.02 sec
    Start 2: integrator_test
2/9 Test #2: integrator_test ..................   Passed    0.01 sec
    Start 3: optimizer_test
3/9 Test #3: optimizer_test ...................   Passed    0.18 sec
    Start 4: profiles_test
4/9 Test #4: profiles_test ....................   Passed    0.02 sec
    Start 5: random_test
5/9 Test #5: random_test ......................   Passed    0.00 sec
    Start 6: curcuma_test
6/9 Test #6: curcuma_test .....................   Passed    0.44 sec
    Start 7: oregano_test
7/9 Test #7: oregano_test .....................   Passed   12.78 sec
    Start 8: pimiento_test
8/9 Test #8: pimiento_test ....................   Passed   25.92 sec
    Start 9: azafran_test
9/9 Test #9: azafran_test .....................   Passed  140.34 sec

100% tests passed, 0 tests failed out of 9

Label Time Summary:
flavour    = 179.48 sec*proc (4 tests)
unit       =   0.24 sec*proc (5 tests)

Total Test time (real) = 179.73 sec
```
