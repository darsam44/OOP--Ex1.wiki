The Object Polynom represent a simple polynom in the shape:
a*x^b+c*x^d+… (a,c=double numbers, b,d=int numbers) the polynom is a complex of monoms therefore we decided to represent the object polynom from an arraylist of monoms 

### End cases: 
if we will insert the input “3x^2+6+7^2” we will get run time exception , cause the string “7^2” isn’t a monom.

# Notice: 
* we will get an input like "+3x^4-9"
* the input "x^2+-x" will get an exception 
