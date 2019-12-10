This object represents two function (like monom and polynom) that are complex of function left and function right and Op between them. This class include the forwards function :
complexFnction(String op, function left , function right),
ComplexFunction (String s), ComplexFunction (function left), f, initFromString, LocationSplit, copy, plus, mul, div, max, min, comp, left, right, getOp, equals, toString.
The Type of Op that we will get are:
 plus, mul, div, max, comp, none, error.
Notice: 
* the op none is allowed only if we have just left side
* the op error will throws exception 
* if we will get a left function that equals to null we throw an exception

