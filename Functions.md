## Table of Contents
  * Mathematical
    * Arithmetic
      * [ADD](#add)
      * [SUB](#sub)
      * [MUL](#mul)
      * [DIV](#div)
      * [MOD](#mod)
    * Trigonometric
      * [HYPOT](#hypot)
      * [SIN](#sin)
      * [COS](#cos)
      * [TAN](#tan)
    * Other
      * [LOG](#log)
      * [ROUND](#round)
      * [FLOOR](#floor)
      * [CEIL](#ceil)
      * [RAND](#rand)
  * Logical (Unimplemented)
    * [AND](#and)
    * [OR](#or)
    * [NOT](#not)
    * [XOR](#xor)
  * Variables
    * [SET](#set)
  * Input/Output
    * [PRINT](#print)
    * [READ](#read) (Experimental)

# ADD
```Lisp
(ADD n1 n2 n3...)
```
Adds all the following numbers or variables
### Example
```Lisp
(ADD 1 2 3)
=> 6
```
# SUB
```Lisp
(SUB n1 n2 n3...)
```
Subtracts all numbers past the first number from the first number. In the example 25 is the first number while 10 and 2 are the following numbers.
### Example
```Lisp
(SUB 25 10 2)
=> 13
```
# MUL
```Lisp
(MUL n1 n2 n3...)
```
multiplies all following numbers and variables
### Example
```Lisp
(MUL 5 8)
=> 40
```
# DIV
```Lisp
(DIV n1 n2 n3...)
```
Finds the quotient of all following numbers and variables
### Example
```Lisp
(DIV 100 2 5)
=> 10
```
# HYPOT
```Lisp
(HYPOT A B)
```
Finds the hypotenuse given sides A and B. This function takes two arguments only.
### Example
```Lisp
(HYPOT 3 4)
=> 5
```
# SIN
# COS
# TAN
# ROUND
```Lisp
(ROUND n)
```
Rounds a number
### Example
```Lisp
(ROUND 1.23456789)
=> 1
(ROUND 1.789)
=> 2
```
# FLOOR
```Lisp
(FLOOR n)
```
Rounds a number down.
### Example
```Lisp
(FLOOR 1.9)
=> 1
(Floor 2.3)
=> 2
```
# CEIL
```Lisp
(CEIL n)
```
Rounds a number up.
### Example
```Lisp
(CEIL 1.9)
=> 1
(CEIL 2.3)
=> 2
```
# LOG
```Lisp
(LOG N BASE)
```
Return the logarithm of N to the base, BASE. If the base is not given a natural logarithm (base e) is used.  
Note: As of right now if now arguments are given this function will be ignored. This will change in the future!
### Example
```Lisp
(LOG 10 10)
=> 1
(LOG 100 10)
=> 2
(LOG 10)
=> 2.302585092994046
(LOG 5)
=> 1.6094379124341003
```
# RAND
```Lisp
(RAND)
(RAND upper_bound)
(RAND lower_bound upper_bound)
```
Without any arguments RAND returns a random number between 0 and 1. If there is one argument it is used as the upper bound and if there are two the will be used as the lower and upper bounds respectively. All other arguments will be ignored.
### Example
```Lisp
(RAND)
=> 0.32432454357865
(RAND 10)
=> 7
(RAND 50 100)
=> 70
```
# AND
# OR
# NOT
# XOR
# SET
```Lisp
(SET NAME VALUE)
```
Sets a variable, NAME, to the value, VALUE.
### Example
```Lisp
(SET my_variable 10)
(ADD 20 my_variable)
=> 30
(SET my_variable 5)
(ADD my_variable 50)
=>55
```
# PRINT
```Lisp
(PRINT n...)
```
Prints anything passed in to stdout. Variables and embedded expressions can be denoted by the dollar sign syntax ($).
### Example
```Lisp
(PRINT "Hello, World!")
=> Hello, World!
(SET my_variable 10)
(PRINT my variable is $my_variable)
=> my variable is 10
(PRINT $(ADD my_variable 30))
=> 40
```
# READ
Although this is in the program as of right now it should **not** be used.