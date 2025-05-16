# Example Programs
## Iterative Fibonacci Sequence
The following program, when compiled and run, will output the first 10 Fibonacci numbers
```
fun fibonacci(n: Int) -> Int {
  if (n <= 0) {
    return 0;
  }
  if (n == 1) {
    return 1;
  }
  
  let a: Int = 0;
  let b: Int = 1;
  let result: Int = 0;
  
  let i: Int = 2;
  while (i <= n) {
    result = a + b;
    a = b;
    b = result;
    i = i + 1;
  }
  
  return result;
}

let n: Int = 0;
while (n < 10) {
println(fibonacci(n));
n = n + 1;
}
```

## Recursive Fibonacci Sequence
The following program outputs the first 10 Fibonacci numbers when compiled and ran. This time, however, rather than using loops for the calculations as with the previous example, this is achieved via recursive calls

```
fun fibonacci(n: Int) -> Int {
  if (n <= 0) {
    return 0;
  }
  if (n == 1) {
    return 1;
  }
  result = fibonacci(n-1) + fibonacci(n-2);
  return result;
}

let n: Int = 0;
while (n < 10) {
println(fibonacci(n));
n = n + 1;
}
```

## Class and Object Inheritance Example
The following code shows class definition, inheritance, and instantiation, as well as method calls and field access.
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

let rec1: Rectangle = new Rectangle(2,4);
let sqr1: Square = new Square(3);

println("rec1 area:");
println(rec1.area());
println("rec1 perimeter:");
println(rec1.perimeter());
println("rec1 width:");
println(rec1.width);

println("sqr1 area:");
println(sqr1.area());
println("sqr1 perimeter:");
println(sqr1.perimeter());
```