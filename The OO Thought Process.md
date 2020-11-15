## Introduction

An *object* is an entity that contains *both* data and behaviour. The word *both* is the key difference between OO programming and other programming methodologies.

**In structured programming the data is often separated from the procedures**, and sometimes the data is global, so it is easy to modify data that is outside the scope of your code.

This means that access to data is uncontrolled and unpredictable, as multiple functions may have access to the global data. As you have no control over who has access to the data, testing and debugging are much more difficult. **Object address these problems by combining data and behaviour into a nice, complete package**

In an object, methods are used to perform operations on the data as well as other actions. Perhaps more importantly, you can control access to members of an object (both attributes and methods). This means that some members, both attributes and methods, can be hidden from other objects.

**Data hiding**. In OO terminology, data is referred to as attributes, and behaviour are referred to as methods. Restricting access to certain attributes and/or methods is called data hiding.

**Encapsulation**. By combining the attributes and methods in the same entity, which in OO parlance is called encapsulation.

It is normally better to build some objects with specific tasks rather than build large objects that perform many.

## Moving from Procedural to Object-Oriented Development

**Procedural programming**

- Procedural programming normally separates the data of a system from the operations that manipulate the data

**OO programming**

- The fundamental advantage of OO programming is that the data and the operations that manipulate the data (the code) are both encapsulated in the object
- For example when an object is transported across a network, the entire object (including the data and behaviour) goes with it
- One of the most interesting and powerful advantages of using objects is that the data is part of the package - it is not separated from the code

## Key concepts

- Object data (attributes)
- Object behaviour
	- The behaviour of an object is what the object can do
- Getters and setters
	- The concepts of getters and setters supports the concept of data mining. Because other objects should not directly manipulate data within another object, the getters and setters provide controlled access to an object's data.
	- Getters and setters are sometimes called accessor methods and mutator methods, respectively
- Object hiding. We only show the interface of the methods, and not the implementation. The following information is all the user needs to know to effectively use the methods:
	- The name of the method
	- The parameters passed to the method
	- The return type of the method

> An example of employee and payroll class

[![class_example](https://github.com/qingqingqingli/CPP/blob/main/images/class_example.png)](https://github.com/qingqingqingli/CPP/wiki/The-OO-Thought-Process0)
