This class implements functions interface. 
The class has 2 attributes: 
ArrayList<function> arrayList - represents a collection of all the functions we want to draw. 
static Color[] Colors - array of some colors we'll use in drawing.

## Let's explain the methods: 

1) void initFromFile(String file)
Init a new collection of functions from a file (the function gets the file name).

2) void saveToFile(String file)
The method gets a file name and saves it. 

3) void drawFunctions(int width, int height, Range rx, Range ry, int resolution)
The method gets some parameters like width, heigth, resolution, and draws all the functions in the collection in a GUI window.

4) void drawFunctions(String json_file)
Draws all the functions in the collection in a GUI window using the given JSON file.
json_file parameter contains all the parameters for the GUI window. 
If these parameters are not exist or not readable - we'll use default values.

5) function copy()
Method that does a deep-copying to the function and returns a new one with it's properties.

6) int size()
Method that returns the number of functions in the collection. 

7) boolean isEmpty()
Method that checks if the function collection is empty (i.e. if there are functions or not). 

8) boolean contains(Object o)
Another boolean method that checks if the the collection contains a given object. 

9) boolean add(function function)
Adds a given function to the collection. 

10) boolean remove(Object o)
Removes a given object from the collection. 

11) boolean containsAll(Collection<?> c)
The method is used to check if the collection contains a set of elements or not.

12) boolean addAll(Collection<? extends function> c)
To add a set of elements to the collection. 

13) boolean removeAll(Collection<?> c)
To remove a set of elements from the collection. 

14) boolean retainAll(Collection<?> c)
To remove all the collection's elements that are not contained in the specified collection or retains all matching elements in the current ArrayList instance that match all elements from the Collection list passed as a parameter to the method.

15) void clear()
This method removes all of the elements from this collection list. The list will be empty after this call returns.

16) void drawFunctions()
A default DrawFunction method - where there is no parameters that are given, so we set the parameters ourselves, and sent it to the function.


