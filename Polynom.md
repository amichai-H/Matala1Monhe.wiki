This class represents a Polynom, in form of a1x^b1+a2x^b2+…+anx^bn, where: a_1, a_2 ... a_n are real numbers and b_1 b_2.. b_n are none negative integers (naturals).
We choose to represent the Polynom with an ArrayList of Monoms.
The class implements the interface Polynom_able, so contains methods as add Monom or Polynom, multiply Monom or Polynom, it also supports the following:
1. Riemann's Integral
2. Finding a numerical value between two values (currently support root only f(x)=0).
3. Derivative
We will explain briefly what every method is:
1. public Polynom()
A default constructor that initialize a Zero-Polynom (empty polynom, 0 Monoms).
2. public Polynom(String s)
Constructor that initialize Polynom from a given string (s) such as:
{"x", "3+1.4X^3-34x", "15*X+6-18x", "-3x^5"};
the string must be without spaces!
The final initialized Polynom will be without duplicates of Monom's powers, and without 0 Monoms.
3. public double f(double x)
Calculate the value obtained for setting a given x in the Polynom - f(x).
4. public void add(Polynom_able p1)
Method that adds Polynom p1 (is given by the user) to this Polynom.
5. public void add(Monom m1)
Method that adds Monom m1 (is given by the user) to this Polynom.
6. public void substract(Polynom_able p1)
Method that subtracts p1 from this Polynom.
7. public void multiply(Polynom_able p1)
Method that multiplies this Polynom by Polynom p1
*p1 =is Polynom_able type of variable, that is given to multiply.
8. public boolean equals(Polynom_able p1)
A boolean method that checks if a given Polynom p1 equals to this Polynom.
8. public boolean equals(Polynom_able p1)
A boolean method that checks if a given Polynom p1 equals to this Polynom.
9. public boolean isZero()
A boolean method that checks if this Polynom is a zero-Polynom.
10. public double root(double x0, double x1, double eps)
The method finds the root of the Polynom, if exist, in-epsilon accuracy.
If the root does not exist the function throw an Error "Err: root does not exist"
x0 = starting point, x1 = end point
eps is a positive value, representing the epsilon range the solution should be within.
11. public Polynom_able copy()
Method that copies this Polynom and create a new Polynom_able, and returns a new Polynom_able same as the original one.
12. public Polynom copyP()
same as 11, but returns Polynom (not Polynom_able type).
13. public Polynom_able derivative()
Method that calculates and returns the derivative of the Polynom;
14. public double area(double x0, double x1, double eps)
Method that calculate the area of the Polynom by x0 , x1 , epsilon
x0 = the x value of the left point on the Polynom's graph (starting point)
x1 = the x value of the right point on the Polynom's graph (end point)
eps = (positive) The required level of accuracy for the area.
15. public Iterator<Monom> iteretor()
We use the regular Iterator of ArrayList;
16. public void multiply(Monom m1)
Method that multiplies this Polynom by Monom m1
17. private void getRidOf0()
A nice private function that helps to solve a lot of bugs.
It works on the list that representing the Polynom and delete zero Monoms.
If the list is empty (the polynom equals to zero), the function add 1 zero to the list;
in addition, it sorts the list by the Monom Comparator;
18. private void addMonom(String s)
The Method adds a new Monom from a String.
19. private void runOnStringToFindsMonom(String s)
Private method that helps us to initialize a Polynom from a given string (s) by separating it to Monoms.
20. public String toString()
Method that represents the Polynom as a string (using a private method at Monom's class - toStringToPolynom()).
The method returns the Polynom as string: "a1x^b1+a2x^b2+...+anx^bn" (n=num of Monoms in the Polynom).