This class represents a simple "Monom" of shape a*x^b, where a is a real number and b is an integer (summed a none negative).
The class implements function and support simple operations as: construction, value at x, derivative, add and multiply. The fields of the class are: _coefficient: double (a), _power: positive integer (b).
We will explain briefly what every method is:
1. public Monom(double a, int b)
Constructor that gets coefficient (a) and power (b) and initializing a new Monom.
2. public Monom(Monom ot)
Copy Constructor that performs deep copying from Monom ot, and initializing a new Monom.
3. public double get_coefficient()
returns the Monom's coefficient.
4. public int get_power()
returns the Monom's power.
5. public Monom derivative()
Method that returns a new Monom which representing the original Monom's derivative.
6. public double f(double x)
Calculate the value obtained for setting a given x in the Monom - f(x).
7. public boolean isZero()
A boolean method that checks if the Monom represents Zero-Monom.
8. public Monom(String s)
Constructor that initializing new Monom from a given string (s).
-you can use both 'x' and 'X';
-Representation of a power can only be by '^';
9. -you can choose to add '*' between the coefficient to 'x', or not;.
10. public void multipy(Monom d)
Method that multiplies a given Monom (d) with this Monom.
11. public String toString()
Method representing Monom like string: ax^b
when a = Monom's coefficient, b = Monom's power.
12. private void set_coefficient(double a)
Setting the coefficient (a) of the Monom.
13. private void set_power(int p)
Setting the power (p) of the Monom. Must be non-negative value!
14. private static Monom getNewZeroMonom()
Method that return new zero Monom: 0x^0.
15. private void stringBuilder(String s)
A side function that helps the constructor from string.
The method recognizes the Monom's coefficient and power from the given string (s).
The method also decides if the string is legal or not.
In case that the string is illegal, the method will throw an Error.
16. public String toStringToPolynom()
The method creates a string for the Polynom to fix the regular toString that prints a string without '+'.
It returns Monom string with sign like '-' or '+' (to help concatenate the Monoms later).
17. public boolean equals(Object m)
A Boolean method that states if 2 Monoms are equal.
2 Monoms are equal iff both coefficients and powers are equal.