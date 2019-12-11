# complexFunction class
***

* this class represent an function that defined by Operation(function left, function right)
when ComplexFunction, Polynom and Monom are all functions, i.e left and right functions can be Monom, Polynom or either ComplexFunction.
* ComplexFunction class have a private inner class called CFNode for ComplexFunction Node, each CFNode contains attributes for
function left, function right and Operation Op.
## _constructors_
ComplexFunction have three different constructors:
1. the first one is an empty constructor
2. the second one in a constructor for left function only
3. the third one is a complete constructor for Operation, function left and function right.
## _methods_
### 1. void plus(function f1)
 let the current function be cf for current function, when writing cf.plus(f1) the result will be that now cf=plus(cf,f1)
### 1. void mul(function f1)
 same explanation as plus the only difference is cf=mul(cf,f1)
### 3. void div(function f1)
 same explanation as plus the only difference is cf=div(cf,f1)
### 4. void max(function f1)
 same explanation as plus the only difference is cf=max(cf,f1)
### 5. void min(function f1)
 same explanation as plus the only difference is cf=min(cf,f1)
### 6. void comp(function f1)
 same explanation as plus the only difference is cf=comp(cf,f1)
### 7. function left()
return the left function of the current function\
_notice that left function must not be null _
### 8. function right()
return right function if not null
### 9. double f(double x)
return the current function`s value at x coordinate
### 10. function initFromString(String s)
this fmethod parse s string and return new function object that is the representation of the function is the string
### 11. String toString()
this function is the oppsite of initFromString method i.e returns String that is a representation of the current function.
### 12. function copy()
this method uses initFromString method to return a deep copy of the current function.




