Welcome to the Neeharika wiki!

VALUES AND TYPES
A Value is one the basic things a program works with, like a letter or a number.
The Values we have seen so far are 1, 2, and "Hello, World!"
These Values belong to different types: 2 is an integer, and “Hello, World!” is a string, so called because it contains a “string” of letters. You (and the interpreter) can identify strings because they are enclosed in quotation marks.
The print statement also works for integers. We use the python command to start the interpreter.
>>> type('Hello, World!')
<class 'str'>
>>> type(17)
<class 'int'>

Numbers:-
Python supports 3 types of numbers: Integers, Float and Complex number.
Integers:
In Python 3, there is effectively no limit to how long an integer value can be. Of course, it is constrained by the amount of memory your system has, as are all things, but beyond that an integer can be as long as you need it to be:
Python
>>> print(10)
10
Float:
The float type in Python designates a floating-point number. float values are specified with a decimal point. Optionally, the character e or E followed by a positive or negative integer may be appended to specify scientific notation:
Python
>>> 4.2
4.2
>>> type(4.2)
<class 'float'>
>>> 4.
4.0
>>> .2
0.2
Complex Number:
Complex numbers are specified as <real part>+<imaginary part>j. For example:
Python
>>> 2+3j
(2+3j)
>>> type(2+3j)
<class 'complex'>

Strings:-
Strings are sequences of character data. The string type in Python is called str.
String literals may be delimited using either single or double quotes. All the characters between the opening delimiter and matching closing delimiter are part of the string:
Python
>>> print("I am a string.")
I am a string.
>>> type("I am a string.")
<class 'str'>

>>> print('I am too.')
I am too.
>>> type('I am too.')
<class 'str'>

Lists:-
List is one of the four collection data type that we have in python. When we are choosing a collection type, it is important to understand the functionality and limitations of the collection. Tuple, set and dictionary are the other collection data type is python.
A list is ordered and changeable, unlike strings. We can add duplicate values as well. To declare a list we use the square brackets.
mylist[2:6]
#this will get the values from index 2 until index 6.

Tuples:-
Tuple is a collection which is unchangeable or immutable. It is ordered and the values can be accessed using the index values. A tuple can have duplicate values as well. To declare a tuple we use the round brackets.
mytuple = (10,10,20,30,40,50)
 #to count the number of elements

Dictionary:-
A dictionary is just like any other collection array in python. But they have key value pairs. A dictionary is unordered and changeable. We use the keys to access the items from a dictionary. To declare a dictionary, we use the curly brackets.
mydictionary = { 'python': 'data science', 'machine learning' : 'tensorflow' , 'artificial intelligence': 'keras'}
mydictionary['machine learning']
#this will give the output as 'tensorflow'
mydictionary.get('python')
#this serves the same purpose to access the value.

Sets:
The Collection of Unique items that are not in order is called Set. Braces {} are used to defined set and a comma is used to separate values. One will find that the items are unordered in a set data type.

Duplicates are eliminated in a set and set only keeps unique values. Operations like intersection and union can be performed on two sets. 

Python set will look like this:
>>> a = {4,5,5,6,6,6}
>>> a 
{4, 5, 6}
The slicing operator does not work on set because the set is not a collection of ordered items, and that is why there is no meaning to the indexing of set.

Boolean Type:
There can be only two types of value in the Boolean data type of Python, and that is True or False. 
It can look like this:
>>> type(True)
<class ‘bool’>
>>> type(False)
<class ‘bool’>
The true value in the Boolean context is called “truthy”, and for false value in the Boolean context, it is called “falsy”. Truthy is defined by the objects in Boolean, which is equal to True, and in the same way, Falsy is defined by the objects equal to falsy. One can also evaluate Non-Boolean objects in a Boolean context.




