### namespaces

* namespaces provides a method for preventing name conflicts in large projects

### stdio streams

* Streams acts as an intermediaries between the programs and the actual IO
devices, in such the way that frees the programmers from handling the actual
devices

### class & instance

* C++ is an object-oriented programming language. An object is created from a
class. Everything in C++ is associated with classes and objects, along with its
attributes(variables) and methods(functions)

* A class is a user-defined data type. It works as an object constructor, or a
blueprint for creating objects

> An example of class ([source link](https://www.w3schools.com/cpp/cpp_classes.asp))

[![class](https://github.com/qingqingqingli/CPP/blob/main/images/class.png)](https://github.com/qingqingqingli/CPP/wiki/Module00)

### member attributes & member functions

* A member function of a class is a function that has its definition or its
prototype within the class definition like any other variable. It operates on
any object of the class of which it is a member, and has access to all the
members of a class for that object.

> An example of class and member functions ([source link](https://www.tutorialspoint.com/cplusplus/cpp_class_member_functions.htm))

[![member_function](https://github.com/qingqingqingli/CPP/blob/main/images/member_function.png)](https://github.com/qingqingqingli/CPP/wiki/Module00)

### this pointer

* In C++, each object gets its own copy of data members and all objects share a
single copy of member functions

* One member function only has one copy and is used by multiple objects, how are
the proper data members accessed and updated? The compiler supplies an implicit
pointer along with the names of the functions as 'this'

### initializer list

* Initializer List is used in initializing the data members of a class. The list
of members to be initialized is indicated with constructor as a comma-separated
list followed by a colon

* const data members must be initialized using Initializer List. No memory is
allocated separately for const data member. It is folded in the symbol table due
to which we need to initialize it. it is also a copy constructor. We don't need
to call the assignment operator which means we are avoiding one extra operation

> An example of initialization of non-static const data member ([source link](https://www.geeksforgeeks.org/when-do-we-use-initializer-list-in-c/))

[![init_list](https://github.com/qingqingqingli/CPP/blob/main/images/init_list.png)](https://github.com/qingqingqingli/CPP/wiki/Module00)

### const

* Variables declared with 'const' added become constants and cannot be altered
by the program

### encapsulation

* In Object Oriented Programming, encapsulation is defined as binding together
the data and the functions that manipulates them.

* Encapsulation also leads to data abstration or hiding.

> An illustration of encapsulation ([source link](https://www.geeksforgeeks.org/encapsulation-in-c/))

[![encapsulation](https://github.com/qingqingqingli/CPP/blob/main/images/encapsulation.png)](https://github.com/qingqingqingli/CPP/wiki/Module00)

### class vs struct

### accessors

### comparisons

### non member attributes & non member functions

### pointers to members

## Resources
* [Stream IO and File IO](https://www3.ntu.edu.sg/home/ehchua/programming/cpp/cp10_IO.html)
* [The C++ 'const' Declaration: Why & How](http://duramecho.com/ComputerInformation/WhyHowCppConst.html)
