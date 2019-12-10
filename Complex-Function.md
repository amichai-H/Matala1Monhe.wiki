## Let's go over the methods
### Builders:

1. ComplexFunction(String), you can add String in syntax like that:

    Operation(function,function)

    * Operation's options: Plus, Times, Divid, Max, Min, Comp

    * function's options: Complex Function, Polynom , Monom

2. ComplexFunction(function), build a new ComplexFunction with a pointer to the given function.

3. ComplexFunction(String operation, function, function), initilize a ComplexFunction with two functions and operation. it's look like that: 
operation(function,function)

4. ComplexFunction(String operation, function, ComplexFunction), initilize a ComplexFunction with function, a complex function, and an operation. it's look like that: 
operation(function,complexFunction)

5. ComplexFunction(String operation, ComplexFunction, function), the same as the fourth constructor, but the function and the complex function are given on reverse order. the form:
orepation(complexFunction,function)

*Note*

The order of the objects in the parentheses determines how the operator is enabled.
i.e. operation(object left,object right) means that we first took the left object and do the operator action on it, with the right object. 
