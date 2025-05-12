# Using LavaScript
## Getting Started
To get started with LavaScript, first ensure that you have [Rust](https://www.rust-lang.org/) installed on your computer and have configured your terminal environment such that the `cargo` command is available to you from the command line.\
After this, clone this repository and navigate to it with your terminal. from there, you may compile any LavaScript code held in .lava files using the following command:\
`cargo run -- <path-to-source-file>`\
This will output the resultant compiled code to a .js file with the same path as the source file. If you would like to manually specify the output destination, use the command:\
`cargo run -- <path-to-source-file> <path-to-output-file>` 
***

## Syntax
The syntax of LavaScript is fairly similar to many imperative OOP languages, wherein a program is made up of a collection of variable declarations, function declarations, class declarations, and statements. 

### Variables
Variable declarations take the form:\
`let <VarName>:<Type>;`\
Wherein `<VarName>` represents the desired name of your variable, and `<Type>` represents the desired variable type, being either one of the default types provided by the language or the name of a class.

If so desired, variable declarations can also be immediately followed by assignment by using the form:\
`let <VarName>:<Type> = <Value>;`\
Wherein `<Value>` refers to a value with a type matching that of `<Type>`

### Functions
Function declarations take the form:
```
func <FunctionName> (<params>) -> <ReturnType> {
<Statements>
}
```
Wherein `<FunctionName>` is the desired name of the function, `<params>` is the (optional) comma-seperated list of desired parameters for the function with each parameter taking the form `<ParamName>:<Type>`, `<ReturnType>` is the desired return type of the function, being either one of the default types provided by LavaScript or the name of a class, and `<Statements>` is the list of statements which make up the function body.\
In a function where the `<ReturnType>` is anything other than Void, the final statement in the function body must be a return statement of the form `return <Value>;` wherein `<Value>` refers to any value which is of the same type as the function's defined return type.\
Calling a function can be done in the form:\
`<FunctionName>(<params>)`\
Wherein `<params>` is a list of comma-seperated values which correspond directly to the list of parameters provided during function declaration.

### Classes and Objects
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

#### Class Fields
A class may have an arbitrary amount of fields declared within it.\
Fields in a class are declared very similarly to the way in which [variables](/wiki/usage#Variables) are declared using the `let <FieldName>:<Type>;` syntax, except for the fact that fields __cannot__ be assigned during declaration in the way variables can.\
Instead, any assignments must occur either within the [constructor](/wiki/usage#Constructor) or within [methods](/wiki/usage#Methods).