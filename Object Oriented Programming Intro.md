## Programming styles
- Procedural oriented programming (C)

- Object oriented programming (C++, Java, Python, Ruby, C#)

- Functional programming (Javascript, Clojure, Haskell). It focuses on pure
mathematical functions and immutable data

- Logical programming

- Database programming (SQL)

## What Object Oriented Programming (OOP) is

* OOP bundles data & the functions which act on it together

* It can aid conceptualising a program, because in calling a member function,
one if effectively telling the data what to do to itself. In some situations,
it is closer to reality than giving the data to a command to process

* **Data hiding**. Just like functions can have local variables not visible to
the rest of the program, so can objects. This is for storing data that is not
revealed or set directly but only via methods (```member functions```).

* **Automatic initialisation**. A class can have a method (```a 'constructor'```)
which is automatically called whenever a new object of that class comes into
being.

- This like having a default value for a variable type that a variable is
initialized to when it is created prior to being set. However, as objects have
member functions (```methods```) as well as member variables, this has
been generalised into a method call that can do a lot more than just set a
default value.

- There is a corresponding method (```a 'destructor'```) which is
called when an object is disposed of and is typically used for clearing up.

* **Same name, different function**. Different functions can have the same name
provided they are distinguished by their parameter types. This is useful in
procedural languages but is almost vital in OOP languages.

- Classes may come with functions that take objects of the class as parameters
(```as well as member functions embedded in the class```). It's likely that
there will be a duplication of popular function names between classes from
different programmers.

- In OOP, this ability to have multiple functions with the same name is called
'overloading'.

* **Derived classes**. If one requires a class which like a class one already
has but requires extra features then one can derive a class from an existing
class.

- The derived class has all the externally visible methods & member variables the
base class it was derived from had (```and, optionally, some of the hidden ones```)
plus whatever extras are put in.

## Resources
* [What is Object Oriented Programming? (Without the Hype)](http://duramecho.com/ComputerInformation/WhatIsObjectOrientedProgramming.html)
