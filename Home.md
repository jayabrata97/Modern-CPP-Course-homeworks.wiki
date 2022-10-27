```
Author: jayabrata97
Branch: homework3
Commit: 207b6532bd0c382cf4b5594f67425c72b062546f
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
|  |  | Guess 1 out of 1 numbers | ❌ |
|  |  | Guess after some searching | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -2,7 +2,8 @@

 Please enter your name:
 Please enter the time of year when you were born:
 (pick from 'spring', 'summer', 'autumn', 'winter')
-Please enter an adjective: 
-Please enter another adjective: 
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

@@ -2,7 +2,8 @@

 Please enter your name:
 Please enter the time of year when you were born:
 (pick from 'spring', 'summer', 'autumn', 'winter')
-Please enter an adjective: 
-Please enter another adjective: 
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


<details><summary><b>Homework 3 | Guessing game | Guess 1 out of 1 numbers</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -2,6 +2,5 @@

 I will generate a number and you will guess it!
 Please provide the smallest number: 
 Please provide the largest number: 
-1
 I've generated a number. Try to guess it!
-Please provide the next guess: You've done it! You guessed the number 1 in 0 guesses!
+Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
1
I've generated a number. Try to guess it!
Please provide the next guess: You've done it! You guessed the number 1 in 0 guesses!

```


--------

</details>


<details><summary><b>Homework 3 | Guessing game | Guess after some searching</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -2,8 +2,7 @@

 I will generate a number and you will guess it!
 Please provide the smallest number: 
 Please provide the largest number: 
-1
 I've generated a number. Try to guess it!
 Please provide the next guess: Your number is too small. Try again!
 Please provide the next guess: Your number is too big. Try again!
-Please provide the next guess: You've done it! You guessed the number 1 in 2 guesses!
+Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
1
I've generated a number. Try to guess it!
Please provide the next guess: Your number is too small. Try again!
Please provide the next guess: Your number is too big. Try again!
Please provide the next guess: You've done it! You guessed the number 1 in 2 guesses!

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
