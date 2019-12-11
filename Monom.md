### ---------Monom(String s):-----------
1. coefficient part:	
if the coefficient is negative we skip the ' - ' sign and start collect coefficient digits into t`.
once we finished collect coefficient digits we convert it to double with ParseDouble and save the value in coef variable.

2. x part:
this part check if our monom contains an x` if so x' flag equals true.

3. Power part:
if the monom contains ' ^ ' i.e that a number should be follow and start to collect power digits.
else i.e power should be 1 or 0 depend whether an x` exist or not.
at the end we put coef and pow values in the attributes variabls.

### --------boolean equals(Monom m):---------
compare this.toString with m.toString with String class, equals function
 

### -------void add(Monom m)-----
if m.power does not equal to this.power we cannot do the add function therefore throw an exception
add m`s coefficient with our Monom coefficient
if this.coefficient is 0 then the power should be 0 also.

### ------Multiply(Monom m)--------
multiply both coefficients and add the powers by powers rules


### -------String toString()----------
if power equals to 0 return only the coefficient
if power equal to 1 and coefficient equal to 1 return x with coefficient sign ( - / + )
if power equal to 1 and coefficient not equal to 1 return coefficient*x
if power is greater than 1 and coefficient equal to 1 or -1  return ( - / + )coefficient*x^power
if power is greater than 1 and coefficient not equal to 1 or -1 return coefficient*x^power

### -------isPositive(String s)---------
Auxiliary function that checks whether the coefficient is Positive or negative 
return true if positive