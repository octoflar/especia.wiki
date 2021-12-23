# Test benchmarks

The following paragraphs list the output of `make test` on different machines. Results are
summarized in the table below.

| Computer | Model | CPU | Cores | Compiler | Math Library | Total Test Time (s) |
|----------|-------|-----|-------|----------|--------------|---------------------|
| [MacBook Air](https://support.apple.com/kb/SP825)                              | 2020 | Apple | 8 | Apple Clang | vecLib | 151 |
| [Mac mini](https://support.apple.com/kb/SP585)                                 | 2010 | Intel | 2 | Apple Clang | vecLib | 868 |
| [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) | B    | ARM   | 4 | GCC         | ATLAS  | 648 |
| ThinkPad                                                                       | 2020 | AMD   | 8 | GCC         | MKL    | 160 |
| Virtual                                                                        | 2020 | AMD   | 8 | GCC         | ATLAS  | 230 |

## MacBook Air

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

## Mac mini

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

## Raspberry Pi 4

```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.05 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.01 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.25 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.01 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.01 sec
      Start  6: especid_test
 6/10 Test  #6: especid_test .....................   Passed    1.08 sec
      Start  7: especiv_test
 7/10 Test  #7: especiv_test .....................   Passed   38.80 sec
      Start  8: especix_test
 8/10 Test  #8: especix_test .....................   Passed  105.70 sec
      Start  9: especia_test
 9/10 Test  #9: especia_test .....................   Passed  501.53 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.08 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
property    = 647.19 sec*proc (5 tests)
unit        =   0.33 sec*proc (5 tests)

Total Test time (real) = 647.55 sec
```

## ThinkPad
 
```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.08 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.00 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.12 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.00 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.00 sec
      Start  6: especid_test
 6/10 Test  #6: especid_test .....................   Passed    0.39 sec
      Start  7: especiv_test
 7/10 Test  #7: especiv_test .....................   Passed   10.50 sec
      Start  8: especix_test
 8/10 Test  #8: especix_test .....................   Passed   24.48 sec
      Start  9: especia_test
 9/10 Test  #9: especia_test .....................   Passed  123.91 sec
      Start 10: doublet_test
10/10 Test #10: doublet_test .....................   Passed    0.07 sec

100% tests passed, 0 tests failed out of 10

Label Time Summary:
property    = 159.36 sec*proc (5 tests)
unit        =   0.21 sec*proc (5 tests)

Total Test time (real) = 159.57 sec
```

## Virtual 
 
```
Running tests...
Test project ~/Developer/github/especia/cmake-build-release
      Start  1: decompose_test
 1/10 Test  #1: decompose_test ...................   Passed    0.00 sec
      Start  2: integrator_test
 2/10 Test  #2: integrator_test ..................   Passed    0.00 sec
      Start  3: optimizer_test
 3/10 Test  #3: optimizer_test ...................   Passed    0.14 sec
      Start  4: profiles_test
 4/10 Test  #4: profiles_test ....................   Passed    0.01 sec
      Start  5: random_test
 5/10 Test  #5: random_test ......................   Passed    0.00 sec
      Start  6: doublet_test
 6/10 Test  #6: doublet_test .....................***Failed    0.04 sec
      Start  7: especid_test
 7/10 Test  #7: especid_test .....................   Passed    0.41 sec
      Start  8: especiv_test
 8/10 Test  #8: especiv_test .....................   Passed   14.09 sec
      Start  9: especix_test
 9/10 Test  #9: especix_test .....................   Passed   38.51 sec
      Start 10: especia_test
10/10 Test #10: especia_test .....................   Passed  176.93 sec

90% tests passed, 1 tests failed out of 10

Label Time Summary:
integration    =   0.04 sec*proc (1 test)
performance    = 229.93 sec*proc (4 tests)
unit           =   0.16 sec*proc (5 tests)

Total Test time (real) = 230.15 sec
```
