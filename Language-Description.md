# Language Description

## Design Philosophy
LavaScript was envisioned as a minimal OOPL, featuring objects + methods with class-based inheritance, sub-typing, as well as the ability to ensure that variables are properly initialized before their use, as well as ensuring functions which were declared with return types do in fact return values of those types. <br>
The language/compiler are purposely simple, with no compiler optimizations present during code generation, as the primary purpose of this project was to learn the basics of compilation, as well as gain a better understanding of both the target language, JavaScript, and the language the compiler was written in, Rust.
***

## Structure
As a minimal OOPL, LavaScript features a limited type system, as well as objects and functions.
### Types
The basic included types are:
- Integers (All integers are considered 64 bit integers)
- Strings
- Boolean
- Void 

Other types may be implemented by the user through the use of class declarations.

### Functions
Functions in LavaScript are fairly easy to understand, and work similarly to functions in most imperative OOP languages. LavaScript functions may be defined with any number of parameters, and return either Void or a value of a predefined return type.\
Usage of functions in parameters of functions or as return values is unfortunately not officially supported.

### Classes and Objects
Classes in LavaScript are, likewise, fairly similar to classes in most OOP languages, in that they primarily exist as a way of encapsulating data and associated methods. Being a minimal language, however, class constructors must be explicitly defined by the user, and will not be automatically provided if absent.\
A class may be defined with an arbitrary amount of fields and methods, as well as up to one superclass from which it inherits.\
After a class is defined, it may be instantiated as an object via its constructor.
***