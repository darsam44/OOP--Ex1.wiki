This object represents two function (like monom and polynom) that are complex of function left and function right and Op between them. This class include the forwards function :
complexFnction(String op, function left , function right), complexFnction(Operation op, function left , function right)
ComplexFunction (String s), ComplexFunction (function left), f, initFromString, LocationSplit, copy, plus, mul, div, max, min, comp, left, right, getOp, equals, toString.

The Type of Op that we will get are:
 plus, mul, div, max, comp, none, error.

Equals function:
The equals function should compare between object and complex function, we find an issue in this function because if we will get an input like:  f1=plus(x,2x)  , f2=none(3x,0) 
We will have a problem cause the function are equals but if we will compare it like 2 instance of complex function (compare left with left , right with right and op with op ). The solution that we find for this issue is to posting a numbers in the function in range of numbers and compare them.  




