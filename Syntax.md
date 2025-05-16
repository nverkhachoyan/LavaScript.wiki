# Syntax
The syntax of LavaScript is fairly similar to many imperative OOP languages, wherein a program is made up of a collection of expressions, function declarations, class declarations, and statements.

## Expressions
As with many languages, one of the fundamental building blocks of LavaScript are expressions. There are a variety of different expressions available to the user which each build upon each other to form the expression system as a whole.\

### Basic Expressions
These expressions form the base of the expression system, and therefore understanding the ones available to the user is very important for writing code in LavaScript.

#### Integer Literals
Any and all integer literals are primary expressions, and can be used anywhere an expression is called for, so long as the type is valid. To use an integer literal in your code, simply type the number out in the code with no additional necessary syntax.

#### String Literals
String literals are primary expressions used for storing textual data, and can be utilized anywhere an expression of the type Str is needed. String literals are formed by enclosing a series of characters within two `"` characters. For instance, to create a string which holds the phrase Hello World, it would be written as `"Hello World"`.\
In addition to ordinary alphanumeric characters, there are a variety of escaped characters which can be used for formatting. These can be accessed by typing '\' followed by one of the following special characters:
- `\`: This allows for the typing of the `\` character within a string. For instance, `"Hello\\World"` will display as `Hello\World`
- `"`: This allows for the typing of the `"` character within a string without termination. For instance, `"\"Hello World\""` will display as `"Hello World"`
- `'`: This allows for the typing of the `'` character within a string. For instance, `"\'Hello World\'"` will display as `'Hello World'`
- `t`: This represents a "tab", and allows for additional spacing. For instance, `"Hello\tWorld"` will display as `Hello	World`
- `n`: This represents the newline character, and allows for the splitting of a string across lines. for instance, `"Hello\nWorld"` will display as
    ```
    Hello
    World
    ```
- 'r': This represents the carriage return character which, in most cases, functions equivalently to the newline character.

#### Variable Names
The name of any variable is itself an expression, and can be used wherever an expression of the same type as the variable is used.

#### Boolean Values
The two boolean values `true` and `false` are themselves expressions, and can be used whenever a boolean value is required.

#### Function Calls
Function calls are themselves expressions, and as such can be used in any place an expression would be used. When called, the function will evaluate to its return value. For more information on function calls, please see the section on [function syntax](#functions).

#### Object Instantiation
Instantiating an object is an expression, and will return the relevant object upon instantiation. This takes the form of `new <ClassName>(<params>)`, where `<ClassName>` refers to the class you wish to instantiate, and `<params>` refers to the parameters required by the class's constructor. For more information on Object instantiation, please see the section on [class and object syntax](#classes-and-objects).

#### Method Calls
Much like how function calls are expressions, method calls are also expressions, and function in much the same way as function calls. For more information, please see the section on [methods](#class-methods).

#### Object Fields
Object fields operate much the same way that basic variable expressions do, in that they immediately return their stored values. For more information, please see the section on [class fields](#class-fields).


### Operator Expressions
The LavaScript language provides many built-in operators for use with expressions which themselves are expressions, returning values upon evaluation.

#### Unary Operators
There are three unary operators available for use in the LavaScript language, all with the format `<operator><exp>`:
- `-`: The negation operator can be used on expressions of the Int type to negate them. Mathematically, this is equivalent to multiplication by -1, and as such, `-x` and `-1 * x` are equivalent
- `+`: The unary plus operator can be used on expressions of any type to attempt to coerce them into the type Int. This relies on JavaScript type coercion rules, and will not be elaborated upon here
- `!`: The unary NOT operator is used for negation of boolean expressions, and will return the logical inverse of its operand. For instance, `!true` is equivalent to `false`

#### Binary Operators
There are several binary operators available for use in the LavaScript language, all of which take the form `<exp1><operator><exp2>`, wherein `<exp1>` and `<exp2>` are of the same type:
- `+`: The binary plus operator's behavior depends on the types of its operands, and both must be of the same type
  - In the case where `<exp1>` and `<exp2>` are both of type Int, the binary plus operator performs arithmetic addition on the operands and returns the result. In this case, the operator is both commutative and associative. For instance, `1 + 2 + 3`, `3 + 2 + 1`, and `1 + (2 + 3)` are equivalent and all evaluate to `6`
  - In the case where `<exp1>` and `<exp2>` are both of type Str, the binary plus operator performs string concatenation on the expressions and returns the result. In this case, the operator is associative, but _not_ commutative. For instance, `("Hello" + " ") + "World"` and `"Hello" + (" " + "World")` are equivalent and both evaluate to `"Hello World"`, however neither is equivalent to `"World" + " " + "Hello"`.
- `-`: The binary subtraction operator only works on operands of type Int. Upon evaluation, it performs arithmetic subtraction on its operands, subracting the value of `<exp2>` from `<exp1>`. 
  - Please note this operator is neither associative nor commutative. For instance, `(3 - 2) - 1` evaluates to `0`, however `3 - (2 - 1)` evaluates to `2` and `3 - (1 - 2)` evaluates to `4`
- `*`: The multiplication operator only works on operands of type Int. Upon evaluation, it performs arithmetic multiplication on its operands, and is both associative and commutative. As such, `(2 * 3) * 4`, `2 * (3 * 4)`, and `2 * (4 * 3)` are all equivalent, and all evaluate to `24`
- `/`: The division operator only works on operands of type Int. Upon evaluation, it performs arithmetic division on its operands, and is neither associative nor commutative. For instance, `(12 / 3) / 4` evaluates to `1`, however `12 / (3 / 4)` evaluates to `16` and `12 / (4 / 3)` is equivalent to `9`
  - Do note, despite LavaScript syntactically only supporting integer numbers, its target language, JavaScript, has no functional distinction between integers and floats when performing calculations, and as such, during execution, `3/4` will be evaluated to `0.75`. This is the only way in which non-integer numbers can be utilized in LavaScript
- The comparators all produce boolean outputs as the result of performing comparisons on their operands. Due to producing boolean values no matter the type of the operand, chaining these values is not officially supported
  - `<`: The less-than operator returns whether or not `<exp1>` is strictly less than `<exp2>`. For operands of type Int, this is via simple numerical value. For operands of type Str, this is done via lexicographic sorting
    - For instance, `1 < 2` and `"a" < "b"` both return `true`, while `2 < 1` and `"b" < "a"` both return `false`
  - `>`: The greater-than operator returns whether or not `<exp1>` is strictly greater than `<exp2>`. For operands of type Int, this is via simple numerical value. For operands of type Str, this is done via lexicographic sorting
    - For instance, `2 > 1` and `"b" > "a"` both return `true`, while `1 > 2` and `"a" > "b"` both return `false`
  - `<=`: The less-than or equal to operator functions in much the same way as the less-than operator, with the additional qualifier that, in cases where `<exp1>` and `<exp2>` hold the same value, it returns `true`.
  - `>=`: The greater-than or equal to operator functions in much the same way as the greater-than operator, with the additional qualifier that, in cases where `<exp1>` and `<exp2>` hold the same value, it returns `true`.
  - `==`: The equivalency operator returns `true` if `<exp1>` and `<exp2>` hold the same value, and returns `false` otherwise
  - `!=`: The non-equivalency operator returns `false` if `<exp1>` and `<exp2>` hold the same value, and returns `true` otherwise
- The boolean operators exclusively take in operands of type boolean, and are both commutative and associative. There are two such operators in LavaScript:
  - `&&`: The logical AND operator returns `true` if __both__ operands are `true`, and returns `false` in all other cases
  - `||`: the logical OR operator returns `true` if either operand is `true`, and returns `false` only if both operands are `false`

***
## Statements
As with most languages built under an imperative/OOP paradigm, the bulk of computation in LavaScript is achieved through the usage of statements. These take a variety of forms, and are primarily used as a means of controlling the flow of the program, as well as managing state. Note: LavaScript as a language ignores whitespace formatting, and only uses terminating semicolons to mark the end of statements.


### Variable Statements
One of the most basic types of statements in LavaScript are statements used to control variables within the program. This includes variable declaration statements, as well as variable assignment statements.\
Variable declarations take the form:\
`let <VarName>:<Type>;`\
Wherein `<VarName>` represents the desired name of your variable, and `<Type>` represents the desired variable type, being either one of the default types provided by the language or the name of a class.

Variable assignment is used to store a value in a variable, either to store a value in an otherwise uninitialized variable or change the currently stored value of the variable (variables in LavaScript are mutable). These assignments take the form:\
`<VarName> = <exp>;`\
Wherein `<VarName>` refers to an already existing variable, and `<exp>` refers to any expression which evaluates to the same type as the variable.

If so desired, variable declarations can also be immediately followed by assignment by using the form:\
`let <VarName>:<Type> = <Value>;`\
Wherein `<Value>` refers to a value with a type matching that of `<Type>`

#### Example Code
The following code snippet shows both ways of declaring variables
```
let var1: Int;
let var2: Int = 5;
```
In the above snippet, both variables are declared. However, only var2 has any actual data assigned to it, in this case being the integer 5, and as such, only var2 can be used at this point.\
Also note, even though a value has not been assigned to var1, its type (Int) _has_ been assigned, and as such any future values held by var1 will be of the same type.

### While Loops
Being an imperative language, LavaScript relies on loops in order to handle repetition, and as such, the `while` loop is an extremely important tool for users of the language to understand. The while loop takes the following form:
```
while(<expr>){
  <stmts>
}
```
In the above syntax, `<expr>` refers to a boolean expression used to control the length of the loop, usually a composition of the boolean operators and comparators. So long as `<expr>` evaluates to `true`, the `<stmts>` inside the loop will continue to execute. Once `<expr>` evaluates to false, the loop will terminate, and execution will continue through the rest of the program.

#### Break
The `break` statement is a unique statement, in that it can only be used in the body of a `while` loop. Upon execution, the `break` statement immediately terminates the loop it resides in, and forces program execution to jump to after the loop. This is useful in cases wherein the user would like to end a loop before it reaches the end.

#### Example Code
The following snippet shows a `while` loop being used to execute a print statement 10 times:
```
let i: Int = 0;
while(i < 10) {
  println(i);
  i = i + 1
}
```
The following snippet shows a `while` loop with a break statement inside it. This one will only print once:
```
let i: Int = 0;
while(i < 10) {
  println(i);
  i = i + 1
  break;
}
```

### If Statements
`if` statements allow for conditional code execution, greatly increasing the versatility of the programs which can be written in LavaScript. `if` statements take the following form:\
```
if(<expr>){
  <stmts>
}
```
In the above syntax, `<expr>` refers to a boolean expression, usually a composition of boolean operators and comparators, and is used to determine whether or not the `<stmts>` inside the body execute. In the case that `<expr>` evaluates to `true`, the body of the `if` statement is executed, otherwise, the body is skipped over entirely program execution continues immediately after the end of the statement.

#### Else Statements
If the user wishes for an alternative body of code to be executed in the event that the condition of the `if` statement fails, the `else` statement can be used. This statement immediately follows the `if` statement, as shown below:
```
if(<expr>){
  <ifstmts>
}
else {
  <elsestmts>
}
```
In this code, the `<elsestmts>` will only execute if `<expr>` evaluates to false and the `<ifstmts>` do not execute.

#### Example Code
The following example code will only print an output if `i` is less than 5. Assume that `i` has been previously initialized to a value
```
if(i < 5){
  print("true");
}
```
The following example code will print the output string "true" if `i` is less than 5, and "false" otherwise
```
if(i < 5) {
  print("true");
}
else {
  print("false");
}
```

### Return Statements
The `return` statement is a special type of statement only usable within the bodies of [functions](#functions) and [methods](#class-methods). This statement is used to determine the value that function/method returns upon execution. For more information, please see the sections on [functions](#functions) and [methods](#class-methods).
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

### Block Statements
Block statements are merely an encapsulation of other statements, and are used when you need to group multiple statements into a single functional block. They are formed as so:
```
{
  <stmts>
}
```

### Print Statements
`print()` and `println()` statements are used to provide visible output to the user by means of outputting text to the command line. They can be used as follows:
```
print(<expr>);
println(<expr>);
```
In both cases, the string representation of the expression `<expr>` will be outputted to the command line.
- Note that for expressions which hold values of a type other than Int, Str, or Boolean, the string representation of the value may not be intuitive. This is an effect of how objects are held in memory.
- Also note that, due to the way JavaScript handles printing to the console, both `print()` and `println()` will print their results on a new line, making them functionally interchangeable.
- Also note that, despite being functionally statements in that they produce no result of their own and instead are used only for their side-effects, `print()` and `println()` are internally classified as expressions. This may lead to the compiler allowing the user to use these in places which do not make sense, and as such, users are heavily encouraged to not do this.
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
Fields in a class are declared very similarly to the way in which [variables](#Variable-statements) are declared using the `let <FieldName>:<Type>;` syntax, except for the fact that fields __cannot__ be assigned during declaration in the way variables can. Instead, any assignments must occur either within the [constructor](#class-Constructor) or within [methods](#class-Methods).\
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