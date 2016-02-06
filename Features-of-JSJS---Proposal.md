### Features of the Language

* **Strong Type Safety:**<br/>
JavaScript is a very loosely typed language, with no real notion of type safety. A variable in JavaScript can be assigned to data of any type and this assignment can be changed through the course of the program.
JSJS will be a strongly typed language with static type checking, like Ocaml. Types will not be inferred as in Ocaml, so the types must be explicitly stated while declaring values and defining functions.
A strong type system is described as one in which there is no possibility of an unchecked runtime type error and does not permit any implicit type conversion for operations at runtime.
```scala
val x : int  = 42;
val name : string = "Douglas Adams";
``` 

* **Immutable Values**<br/>
One of the hallmarks of functional programming is immutability of all values used in a program. No expression is allowed to change the state of the program. The result of functions do not depend on state, but only on the arguments passed to it, so calling a function f twice with the same value for an argument x will produce the same result f(x) each time. 
Javascript is an imperative language, where state can be changed and variables can be reassigned with new values. JSJS will have no concept of variables and all assignments will be treated as values, thus providing immutability to Javascript code. We have chosen the keyword `val` for assigning values to identifiers to express the concept of all values being immutable more emphatically.

* **Everything is an Expression**<br/>
Every statement in JSJS will be an expression that evaluates to a result of some type, exactly like in OCaml.
We will also provide a Unit type, to allow for side-effects such as printing and logging which don't evaluate to an explicit return type.

* **Immutable Data Structures**<br/>
An immutable or persistent data structure is one in which previous versions of the data structure are preserved when it is modified. Immutable data structures make programs more robust and easy to reason about. Data structures in JavaScript are completely mutable
JSJS will provide immutable implementations for Lists and Maps in the language, with a standard library for functions like `List.head` and `List.tail`, and `Map.get` and `Map.set`. 

* **Polymorphic Types** <br/>
Support for polymorphic types is another fundamental feature of functional programming. This allows functions to take arguments of generic types and perform some operation on them, without the function being required to explicitly know the underlying types of the argument. For eg., we can have a function that takes as an argument a list of any type, and performs some operation on it. This function can work with both lists of numbers and lists of strings. JSJS will support polymorphic types for the built-in `List` and `Map` data structures.

* **Functions as First-Class Objects**<br/>
Functions in JSJS will be first-class citizens. Functions can be passed as arguments to other functions, returned by other functions, and can be assigned to variables. JSJS will also support anonymous functions.
JavaScript has support for functions as first-class objects, so we will be providing some syntactic sugar to make their usage nicer.
