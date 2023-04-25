```
Author: ilarioazzollini
Branch: library
Commit: cfbe5c6a3cbade68f255fbe6a0d37a9bd1468c54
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
|  |  | Build code | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Build code</b></summary>


**`Status code`** 42

**`stderr`**
```css
Timeout: command 'cmake --build build -j 2' ran longer than 60 seconds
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

@@ -1,6 +1,3 @@

-'hello '
-' hello'
-'hello'
 Example program that trims strings.
 Please enter a string:
-Your trimmed string: ' hello world  '
+Your trimmed string: 'hello world'

```

**`stdout`**
```
'hello '
' hello'
'hello'
Example program that trims strings.
Please enter a string:
Your trimmed string: ' hello world  '

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
