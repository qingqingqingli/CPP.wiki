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

**Getters and setters**. The concepts of getters and setters supports the concept of data mining. Because other objects should not directly manipulate data within another object, the getters and setters provide controlled access to an object's data.

Getters and setters are sometimes called accessor methods and mutator methods, respectively

If a user needs access to an attribute, a method is created to return the value of the attribute (```a getter```). If a user then wants to obtain the value of an attribute, a method is called to return its value. In this way, the object that contains the attribute controls access to it. This is of vital importance, especially in security, testing, and maintenance.

If you control the access to the attribute, when a problem arises, you do not have to worry about tracking down every piece of code that might have changed the attribute - it can only be changed in one place (```the setter```).

- **Object hiding**. We only show the interface of the methods, and not the implementation. The following information is all the user needs to know to effectively use the methods:
	- The name of the method
	- The parameters passed to the method
	- The return type of the method

> An example of employee and payroll class

[![class_example](https://github.com/qingqingqingli/CPP/blob/main/images/class_example.png)](https://github.com/qingqingqingli/CPP/wiki/The-OO-Thought-Process0)

- UML (Unified Modeling Language). Visual modeling tools provide a mechanism to create and manipulate class diagrams using the UML.

- Class and objects. A class is a template from which objects are made. When an object is created, we say that the objects are instantiated.

- There is not necessarily a physical copy of each method for each object. Rather, each object points to the same implementation. However, this is an issue left up to the compiler/operation platform. From a conceptual level, you can think of objects as being wholly independent and having their own attributes and methods.

**Access designations**. When a data type or method is defined as ```public```, other objects can directly access it. When a data type or method is defined as ```private```, only that specific object can access it.

**Method**. Methods implement the required behaviour of a class. Every object instantiated from this class has the methods as defined by the class.

Methods may implement behaviours that are called from other objects, or provide the fundamental, internal behaviour of the class. Internal behaviours are private methods that are not accessible by other objects. These methods allow other objects to inspect and change the values of the object's attributes.

In all cases, access to attributes within an object should be controlled by the object itself - no other object should directly change an attribute or another.

**Messages**. Messages are the communication mechanism between objects. When Object A invokes a method of Object B, Object A is sending a message to Object B. Object B's response is defined by its return value. Only the public methods, not the private methods, of an object can be invoked by another object.

**Private data**. For data hiding to work, all attributes should be declared as ```private```. Thus, attributes are never part of the interface. *Only the public methods are part of the class interface.* Declaring an attribute as ```public``` breaks the concept of data hiding.

**Implementation**. Only the public attributes and methods are considered the interface.The user should not see any part of the implementation—interacting with an object solely through class inter-faces. In many cases, there will be methods that also should be hidden and thus not part of the interface.

Continuing the example of the square root from the previous section, the user does not care how the square root is calculated—as long as it is the correct answer.

Thus, **the implementation can change, and it will not affect the user’s code**. For example, the company that produces the calculator can change the algorithm (perhaps because it is more efficient) without affecting the result.

**Inheritance**. One of the most powerful features of OO programming is code reuse. OO design allows you to define relationships between classes that facilitate not only code reuse, but also better overall design, by organizing classes and factoring in commonalties of various classes.

Inheritance is a primary means of providing this functionality. Inheritance allows a class to inherit the attributes and methods of another class. This allows creation of brand new classes by abstracting out common attributes and behaviors.

One of the major design issues in OO programming is to factor out commonality of the various classes.

> An example of inheritance

[![inheritance](https://github.com/qingqingqingli/CPP/blob/main/images/inheritance.png)](https://github.com/qingqingqingli/CPP/wiki/The-OO-Thought-Process0)

```Superclass``` (parent class) contains all the attributes and behaviours that are common to classes that inherit from it.

**Abstraction**. An inheritance tree can grow quite large. The power of inheritance lies in its abstraction and organization techniques. C++ has multiple-inheritance that multiple parents can exist.

> An example of superclass

[![superclass](https://github.com/qingqingqingli/CPP/blob/main/images/superclass.png)](https://github.com/qingqingqingli/CPP/wiki/The-OO-Thought-Process0)

**Polymorphism**. It is the individual object's responsibility.

Page 42
