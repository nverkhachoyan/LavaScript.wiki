# Syntax
The syntax of LavaScript is fairly similar to many imperative OOP languages, wherein a program is made up of a collection of variable declarations, function declarations, class declarations, and statements. 

## Variables
Variable declarations take the form:\
`let <VarName>:<Type>;`\
Wherein `<VarName>` represents the desired name of your variable, and `<Type>` represents the desired variable type, being either one of the default types provided by the language or the name of a class.

If so desired, variable declarations can also be immediately followed by assignment by using the form:\
`let <VarName>:<Type> = <Value>;`\
Wherein `<Value>` refers to a value with a type matching that of `<Type>`

### Example Code
The following code snippet shows both ways of declaring variables
```
let var1: Int;
let var2: Int = 5;
```
In the above snippet, both variables are declared. However, only var2 has any actual data assigned to it, in this case being the integer 5, and as such, only var2 can be used at this point.\
Also note, even though a value has not been assigned to var1, its type (Int) _has_ been assigned, and as such any future values held by var1 will be of the same type.
***

## Functions
Function declarations take the form:
```
fun <FunctionName> (<params>) -> <ReturnType> {
    <Statements>
}
```
Wherein `<FunctionName>` is the desired name of the function, `<params>` is the (optional) comma-seperated list of desired parameters for the function with each parameter taking the form `<ParamName>:<Type>`, `<ReturnType>` is the desired return type of the function, being either one of the default types provided by LavaScript or the name of a class, and `<Statements>` is the list of statements which make up the function body.\
In a function where the `<ReturnType>` is anything other than Void, the final statement in the function body must be a return statement of the form `return <Value>;` wherein `<Value>` refers to any value which is of the same type as the function's defined return type.\
Calling a function can be done in the form:\
`<FunctionName>(<params>)`\
Wherein `<params>` is a list of comma-seperated values which correspond directly to the list of parameters provided during function declaration.

### Example Code
The following code snippet shows 2 examples of function declaration, one which returns a value, and another which has the type Void.
```
fun returner(n: Int) -> Int {
    return n;
}
fun incrementer(n: Int) -> Void {
    n = n + 1;
}
```
***

## Classes and Objects
Being an OOPL, the ability to declare and instantiate classes is very important for LavaScript's functionality. Defining a class can take multiple forms, depending on whether or not the user wishes to create a class from scratch or create one as a child of a preexisting class.\
The most basic form of class declaration takes the form:\
```
class <ClassName> {
    <Fields>;
    <Constructor>;
    <Methods>;
}
```
Wherein `<ClassName>` refers to the desired name of the class.\
In the case of a class which inherits from another class, declaration is mostly the same, except for the usage of the `extends` keyword, as well as some differences in the constructor (elaborated upon in the constructor subsection)

```
class <ClassName> extends <SuperClass>{
    <Fields>;
    <Constructor>;
    <Methods>;
}
```

### Class Fields
A class may have an arbitrary amount of fields declared within it.\
Fields in a class are declared very similarly to the way in which [variables](#Variables) are declared using the `let <FieldName>:<Type>;` syntax, except for the fact that fields __cannot__ be assigned during declaration in the way variables can. Instead, any assignments must occur either within the [constructor](#class-Constructor) or within [methods](#class-Methods).\
Fields can be accessed outside a class using the `<ClassName>.<FieldName>` syntax, and can be accessed from within the class using the `this.<FieldName>` syntax.\

### Class Constructor
A class must have one and **only** one constructor within it in order to be considered a valid class.\
The minimal constructor (one which takes no parameters and has no statements) takes the form:\
```
init() {
}
```
A more full-bodied constructor takes the form:\
```
init(<Params>){
    {<Statements>}
}
```
Similarly to both [functions](#functions) and [methods](#class-methods), `<Params>` refers to an (optional) comma separated list of parameters which will be taken by the constructor upon the instantiation of a class, with each taking the form `<ParamName>:<Type>`.\
`<Statements>` refers to the statements which will be executed by the constructor upon class instantiation. It is important to note that the additional brackets surrounding these statements is __not__ optional, and any statements outside of this internal block will be ignored.\

Finally, in the case of a class which inherits from another class, the constructor requires one additional component, and takes the form:\
```
init(<Params>){
    super(<arguments>);
    {<Statements>}
}
```
Save for the new `super()` call, this constructor is identical to the previous one, and functions in much the same way. This call serves to as a call to the superclass's constructor, with `<arguments>` being the comma separated list of values passed to it.

### Class Methods
Methods within in a class are defined almost exactly the same way as [functions](#functions) are, taking the form:\
```
meth <MethodName> (<params>) -> <ReturnType> {
    <Statements>
}
```
The primary way in which methods differ from classes is in how they are called. Outside of their parent class, methods are called using the `<ClassName>.<MethodName>(<params>)` syntax. Within their parent class, they can be called using the `this.<MethodName>(<params>)` syntax.\
In both cases, `<params>` refers to an optional comma separated list of values to be passed to the method, corresponding to the list of parameters used in the method definition.

### Example Code
An example of two classes, a Rectangle class and a Square class which inherits from it is illustrated below:\
```
class Rectangle {
    let width: Int;
    let height: Int;
    init(width: Int, height: Int){
       {this.width = width;
        this.height = height;}
    }
    meth area() -> Int {
        return this.width * this.height;
    }
    meth perimeter() -> Int {
        return 2 * this.width + 2 * this.height;
    }
}

class Square extends Rectangle {
    let side: Int;
    init(side: Int){
        super(side, side);
        {this.side = side;}
    }
}
```
***