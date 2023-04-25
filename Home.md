```
Author: ilarioazzollini
Branch: library
Commit: 13017f13661fac88474490ea4756c797d1840c9a
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/build
Test project /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/build
      Start  1: StringSplit.DelimiterNotFound
 1/18 Test  #1: StringSplit.DelimiterNotFound .................   Passed    0.00 sec
      Start  2: StringSplit.DelimiterFound
 2/18 Test  #2: StringSplit.DelimiterFound ....................   Passed    0.00 sec
      Start  3: StringSplit.SpaceDelimiter
 3/18 Test  #3: StringSplit.SpaceDelimiter ....................   Passed    0.00 sec
      Start  4: StringSplit.ApplicationTest
 4/18 Test  #4: StringSplit.ApplicationTest ...................   Passed    0.00 sec
      Start  5: StringSplitWithExtraInput.DelimiterNotFound
 5/18 Test  #5: StringSplitWithExtraInput.DelimiterNotFound ...   Passed    0.00 sec
      Start  6: StringSplitWithExtraInput.DelimiterFound
 6/18 Test  #6: StringSplitWithExtraInput.DelimiterFound ......   Passed    0.00 sec
      Start  7: StringSplitWithExtraInput.SpaceDelimiter
 7/18 Test  #7: StringSplitWithExtraInput.SpaceDelimiter ......   Passed    0.00 sec
      Start  8: StringSplitWithExtraInput.ApplicationTest
 8/18 Test  #8: StringSplitWithExtraInput.ApplicationTest .....   Passed    0.00 sec
      Start  9: StringTrim.LeftTest
 9/18 Test  #9: StringTrim.LeftTest ...........................   Passed    0.00 sec
      Start 10: StringTrim.RightTest
10/18 Test #10: StringTrim.RightTest ..........................   Passed    0.00 sec
      Start 11: StringTrim.ApplicationTest
11/18 Test #11: StringTrim.ApplicationTest ....................   Passed    0.00 sec
      Start 12: SplitValidationTest.SplitDelimeterNotFound
12/18 Test #12: SplitValidationTest.SplitDelimeterNotFound ....   Passed    0.00 sec
      Start 13: SplitValidationTest.SplitTwoWordsOnString
13/18 Test #13: SplitValidationTest.SplitTwoWordsOnString .....   Passed    0.00 sec
      Start 14: SplitValidationTest.SplitMoreWords
14/18 Test #14: SplitValidationTest.SplitMoreWords ............   Passed    0.00 sec
      Start 15: SplitValidationTest.RepeatedString
15/18 Test #15: SplitValidationTest.RepeatedString ............   Passed    0.00 sec
      Start 16: TrimValidationTest.TrimEmpty
16/18 Test #16: TrimValidationTest.TrimEmpty ..................   Passed    0.00 sec
      Start 17: TrimValidationTest.TrimTrivial
17/18 Test #17: TrimValidationTest.TrimTrivial ................   Passed    0.00 sec
      Start 18: TrimValidationTest.TrimCorrect
18/18 Test #18: TrimValidationTest.TrimCorrect ................***Failed    0.00 sec
Running main() from /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = TrimValidationTest.TrimCorrect
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from TrimValidationTest
[ RUN      ] TrimValidationTest.TrimCorrect
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:46: Failure
Expected equality of these values:
  trimmed_both_sides_explicit
    Which is: " hello"
  expected_both_trimmed
    Which is: "hello"
Failed to trim string: '  hello '

/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:49: Failure
Expected equality of these values:
  trimmed_left_side
    Which is: " hello "
  expected_left_trimmed
    Which is: "hello "
Failed to trim string: '  hello '

[  FAILED  ] TrimValidationTest.TrimCorrect (0 ms)
[----------] 1 test from TrimValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] TrimValidationTest.TrimCorrect

 1 FAILED TEST


94% tests passed, 1 tests failed out of 18

Total Test time (real) =   0.05 sec

The following tests FAILED:
	 18 - TrimValidationTest.TrimCorrect (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
