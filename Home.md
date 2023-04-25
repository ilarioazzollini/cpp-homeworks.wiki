```
Author: ilarioazzollini
Branch: library
Commit: da37640ea8a90fbe58f15aa839c958d9e9305d7a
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
|  |  | Inject and build validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:5:28: error: ‘Split’ has not been declared in ‘no_strings_attached’
    5 | using no_strings_attached::Split;
      |                            ^~~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp: In member function ‘virtual void SplitValidationTest_SplitDelimeterNotFound_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:10:31: error: ‘Split’ was not declared in this scope; did you mean ‘no_strings_attached::string_split::Split’?
   10 |   const auto split_on_empty = Split("", " ");
      |                               ^~~~~
      |                               no_strings_attached::string_split::Split
In file included from /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:2:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/no_strings_attached/string_split.h:10:26: note: ‘no_strings_attached::string_split::Split’ declared here
   10 | std::vector<std::string> Split(const std::string &str,
      |                          ^~~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:5:28: error: ‘Side’ has not been declared in ‘no_strings_attached’
    5 | using no_strings_attached::Side;
      |                            ^~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:6:28: error: ‘Trim’ has not been declared in ‘no_strings_attached’
    6 | using no_strings_attached::Trim;
      |                            ^~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp: In member function ‘virtual void SplitValidationTest_SplitTwoWordsOnString_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:25:22: error: ‘Split’ was not declared in this scope; did you mean ‘no_strings_attached::string_split::Split’?
   25 |   const auto split = Split(test_string, " ");
      |                      ^~~~~
      |                      no_strings_attached::string_split::Split
In file included from /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:2:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/no_strings_attached/string_split.h:10:26: note: ‘no_strings_attached::string_split::Split’ declared here
   10 | std::vector<std::string> Split(const std::string &str,
      |                          ^~~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimEmpty_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:11:35: error: ‘Trim’ was not declared in this scope; did you mean ‘no_strings_attached::string_trim::Trim’?
   11 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
      |                                   no_strings_attached::string_trim::Trim
In file included from /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:2:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/no_strings_attached/string_trim.h:10:13: note: ‘no_strings_attached::string_trim::Trim’ declared here
   10 | std::string Trim(const std::string& str);
      |             ^~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp: In member function ‘virtual void SplitValidationTest_SplitMoreWords_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:35:22: error: ‘Split’ was not declared in this scope; did you mean ‘no_strings_attached::string_split::Split’?
   35 |   const auto split = Split(test_string, "__");
      |                      ^~~~~
      |                      no_strings_attached::string_split::Split
In file included from /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:2:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/no_strings_attached/string_split.h:10:26: note: ‘no_strings_attached::string_split::Split’ declared here
   10 | std::vector<std::string> Split(const std::string &str,
      |                          ^~~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimTrivial_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:23:35: error: ‘Trim’ was not declared in this scope; did you mean ‘no_strings_attached::string_trim::Trim’?
   23 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
      |                                   no_strings_attached::string_trim::Trim
In file included from /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:2:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/no_strings_attached/string_trim.h:10:13: note: ‘no_strings_attached::string_trim::Trim’ declared here
   10 | std::string Trim(const std::string& str);
      |             ^~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp: In member function ‘virtual void SplitValidationTest_RepeatedString_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:46:22: error: ‘Split’ was not declared in this scope; did you mean ‘no_strings_attached::string_split::Split’?
   46 |   const auto split = Split(test_string, "_");
      |                      ^~~~~
      |                      no_strings_attached::string_split::Split
In file included from /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_split.cpp:2:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/no_strings_attached/string_split.h:10:26: note: ‘no_strings_attached::string_split::Split’ declared here
   10 | std::vector<std::string> Split(const std::string &str,
      |                          ^~~~~
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimCorrect_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:39:35: error: ‘Trim’ was not declared in this scope; did you mean ‘no_strings_attached::string_trim::Trim’?
   39 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
      |                                   no_strings_attached::string_trim::Trim
In file included from /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/validation_tests/test_string_trim.cpp:2:
/tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/no_strings_attached/string_trim.h:10:13: note: ‘no_strings_attached::string_trim::Trim’ declared here
   10 | std::string Trim(const std::string& str);
      |             ^~~~
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1235: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- Configuring done (0.1s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/no_strings_attached_be01f9bd7e67fdf8eb28ee35431a3dbd/build
[  8%] Built target string_split
[ 17%] Built target gtest
[ 26%] Built target string_trim
[ 34%] Built target split_strings
[ 43%] Built target gmock
[ 52%] Built target gtest_main
[ 60%] Built target trim_strings
[ 69%] Built target gmock_main
[ 78%] Built target test_string_split
[ 86%] Built target test_string_trim
[ 91%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o
[ 95%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Trim string</b></summary>


**`Status code`** 13

**`Input`**
```
echo "  hello world   " | ./build/examples/trim_strings
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,3 +1,3 @@

 Example program that trims strings.
 Please enter a string:
-Your trimmed string: ' hello world  '
+Your trimmed string: 'hello world'

```

**`stdout`**
```
Example program that trims strings.
Please enter a string:
Your trimmed string: ' hello world  '

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
