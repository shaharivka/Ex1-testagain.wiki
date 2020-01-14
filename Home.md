This project represent some  tipe of functions: Polynom Monom Complex-Function, and drawing them.
Our project contains Junit test for all of our classes and a java doc
Monom (implements function):
In our Monom's class, we have defined monom by the following features:
The coefficient of X can only be a decimal number (can also be without a coefficient) 
It possession should be an integer
The power represented by :^
this class has three constructor: copy,String, and Default(gets cofficent and power). 
The followig functions of Monom:
1) Monom(string)-The function obtains a string that represents a monom, our function checks whether the string actually is a monom format and, if so, builds a monom by properties that represent monom.
2)add-The function receives a monum and if its power equal to our holding activated Monom (this) we can connect between the Monomes.
3)derivative-A function that calculates the monom derivative- by the matematic roles.
4)f(x)- Calculates the function value at a point(x)- by the matematic roles.
5)Multiply- Gets a Monom and multiplies the Monom coefficient and holds it in the activated monom (this). 
6)Equals- A function that receives a Monom and compares it with the activated Monom- checks if this Monom's power and cofficent are the same as the receive Monom's power and cofficent.
7)init from String(String s)- receives a String and built a type of function from this string.
8)to String()-retuns this Monom as a String
9)copy-Copy (this) Monom and returns it as a function type-deap copy
10)copy- Copy (this) Monom and returns it.


Polynom (implements function):
this class has three constructor: String, and Default(we decided it will be Monom-zero). 
1)Polynom(String)- The function gets a string representing a polynomial and works by the recursion method:
The function will look for a central + or - action and when you find one- send it to itself until the +/- and from then on. 
For example, our function receives a string, the function runs until you find a + or - action, save all the word until the action and send it to built Monom, and the rest of the word to the end, call itself recursively (for that recursion method we built helpPolynom)
2)f(x) - Calculates the function value at a point(x)- sends each Monom to Monom.f(x) function.
3)add(Monom)- The function goes over our linked list and checks each monom whether it is equivalent to the monum that we want to add, if so we connect the Monom, if not , we add the Monom to the end of the list and send it to the sort function we built.
3)add- Connecting Polynomials: Using an iterator, we go over the polynom able and each time we send the monom to the add function with monom. 
4)multiply(Monom m1)-Each monom in the polynomial we sent to the multiply function of monom.
5)-multiply(Polynom_able p1) Multiplication of Polynomials: We took the polynomial on which the action was called and  we copied by the copy function, so that the polynomial does not change at runtime. We used the itinerary on a polynom able to multiplied each time a Monom with the copied polynom. And so we avoided the problem that multiplication would change the monom and not reach the real result. We saved all the duplicates we made in a new polynomial, which we added to the original polynomial and then subtracted what was in the polynomial before multiplication. 
6)substract(Polynom_able p1)- Substract Polynomials: Sends the function to multiply by minos 1 And the answer is sents to the add function.
7)equals(Object p1)- Comparison of Polynomials: With an iterator we go over the polynomable and at the same time using "place" on the activated polynomial, In each iteration, we will check whether the monomers are equal and do place++ If we have finished and the polynomial sizes are not equal, we will return false, Otherwise we will return true.
8+9)root(double x0, double x1, double eps)- We built a function (roothelp) that works in recursion, the function will only send to the roothelp function if the x0 x1 marks are opposite symbols(-,+).
roothelp - we created a middle variable that represents the middle of the segment between x0 and x1, if the value of the middle in the f function is 0, we will return the middle, otherwise you will recursively recalculate the middle with the x with the opposite symbols. Our stopping conditions - if one value of x0 x1 is equal to zero we will return them otherwise we will continue to split until we will get to x whose function value is close to 0 – close by epsilon and return it.
10)derivative()- We will go over with an iterator on the activated polynomial and each monom is sent to the monom derivative function.
11)area- According to the Math condisions, the calculation of the integral area is by division into small sections up to Epsilon And connecting all areas together. We split the section from x0 to x1 into small sections and returned the area connection.
12)sort()- We sorted by the compare function in the Comparator class to sort by power.
13)toString()- returns a string that represent our Polynom: In this function we had to handle some problems such as: 
- If the prefix is non-minus then before adding the monom to the string representing the answer, we will add a plus before, 
- if the prefix is minus we will add the monom as is.
- If the coefficient of the monom is 0, the function will not add it to the answer stirng. 
14)gather ()-Colection all the same Powers as one Monom.First we will do the sort function and then we move on Monom Monom and check if its power is equal to the the Monom afterwards, if so,we use the add function and reset the monum.
15)init from string-gets a string and returns a Polynom.
16)Iterator-go over this Polynom- by Iterator of Monom.
17)copy-creates a deap copy of this Polynom.

ComplexFunction (implements function):This class represents a ComplexFunction
This class has some constructor: (function f),(op,f1,f1),(String,f1,f2)(f1, op, f2), each function that not represented this way, is not a CF and thorows Excepsion, for Example (PLus,Null,f2); 
 - this class will create CF that are contains Operation and a function.
 - a function can be: Polynom , Monom or a CF.
1)f(x)-Calculates the function value at a point-using Polynom.f(x). Using the Operation we will activate the Operation on the two f(x), if the Operation is div, we wil not let to divid (f1) by zero (f2)- throws Exception.If the Operation is None, and we get two function, we will activate the Op only on f1.
2)Comp-Comp on this function with the receiving function-take this and make it as the left f1, update the Operation to Comp and updating the right function to the receiving function.
3)copy()-Copy this CF and returns it.
4)div-Divid between this function and the receiving function-take this and make it as the left f1, update the Operation to div and updating the right function to the receiving function.
5)equals(Object f) - checking if this Cf and the receiving Object are equals- checks if the Object is instance of CF,is so, we will check f(x) between 100 Point, if the this.f(x)==receive.f(x) is equals in this Points,then they are equals.
6)initFromString(String s) -receives a String and built a type of function from this string, we uses helpinitfromstring function to check it recursivly. We went over the string and puled out the operation, then we sended recursivly (to helpinitfromstring function) the Operations's-left and right.
7)max(function f1) - Max between this function and the receiving function-take this and make it as the left f1, update the Operation to Max and updating the right function to the receiving function.
8)min(function f1) Min between this function and the receiving function-take this and make it as the left f1, update the Operation to Min and updating the right function to the receiving function.
9)mul(function f1) - Mul between this function and the receiving function-take this and make it as the left f1, update the Operation to Mul and updating the right function to the receiving function.
10)plus(function f1) - Plus between this function and the receiving function-take this and make it as the left f1, update the Operation to Plus and updating the right function to the receiving function.
11)toString() - return a String representing this complex function.

function Gui (implements functions)- This class helps us to draw our functions, to read functions from file and draw them,read from file and build a collection of function, and to save our collection of fuctions into a file.
we use several function: 
1)initFromFile - Init a new collection of functions from a file (each function in a row use toString()).
2)saveToFileB - Save all the functions in the collection to given file (each function in a row use initFromString).
3)drawFunctions (int width, int height, Range rx, Range ry, int resolution)- function that draws all the functions in the collection in a GUI window using the given parameters for the GUI window and the range & resolution.
4)drawFunctions - gets String 'json_file', function that draws all the functions in the collection in a GUI window using the given JSON file.
