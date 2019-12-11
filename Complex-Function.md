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

### Mathematical operations between this ComplexFunction and a given function

* all the following method receive function

1. plus
adds the function to this ComplexFunction (this ComplexFunction + function).

2. mul
multiplies between the objects (this ComplexFunction * function).

3. div
divides the objects (this ComplexFunction / function).

4. max
Computes the maximum over this ComplexFunction and the given function.

5. min
Computes the minium over this ComplexFunction and the given function.

6. comp
method that wrap the ComplexFunction with this function: this.f(f1(x)).
complex function of type y=g(f1(x), f2(x)), where both f1, f2 are functions (or complex functions), y and x are real numbers and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))).

### get information about the ComplexFunction

1. function left()
method that returns the function representing the left side of the complex function - this side should always exists (should NOT be null).

2. function right()
method that returns the function representing the right side of the complex function - this side might not exists (aka equals null).

3. Operation getOp()
method that returns the ComplexFunction's operation.

### Other methods

1. double f(double x)
this method calculates the value of f(x) - the result of placing x in the complex function. 

2. function copy()
method that does a deep-copying to the Complex function and returns a new one with it's properties. 

3. function initFromString(String s)
method that gets a string representing this complex function, and initilizing a new complex function.

4. String toString()
method that returns a String representing this complex function. 

5. boolean equals(Object obj)
method that checks if this complex function equals to a given object. 
returns true if the answer is yes, false otherwise. 