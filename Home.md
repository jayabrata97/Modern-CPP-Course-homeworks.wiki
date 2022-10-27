```
Author: jayabrata97
Branch: homework2
Commit: 6da938ea45c98e11f9ee5c34afd5f18952a60cb7
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build succeeded | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |
|  |  | Fortune telling checks out for me in autumn | ❌ |
| Homework 3 | Guessing game | Build succeeded | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -2,8 +2,8 @@

 Please enter your name:
 Please enter the time of year when you were born:
 (pick from 'spring', 'summer', 'autumn', 'winter')
-Please enter an adjective: 
-Please enter another adjective: 
- 
+Please enter an adjective:
+Please enter another adjective:
+
 Here is your description:
 You, the clever STL guru that eats UB for breakfast

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective: 
Please enter another adjective: 
 
Here is your description:
You, the clever STL guru that eats UB for breakfast

```


--------

</details>


<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for me in autumn</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -2,8 +2,8 @@

 Please enter your name:
 Please enter the time of year when you were born:
 (pick from 'spring', 'summer', 'autumn', 'winter')
-Please enter an adjective: 
-Please enter another adjective: 
- 
+Please enter an adjective:
+Please enter another adjective:
+
 Here is your description:
 I, the clever coding beast that finds errors quicker than the compiler

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective: 
Please enter another adjective: 
 
Here is your description:
I, the clever coding beast that finds errors quicker than the compiler

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
