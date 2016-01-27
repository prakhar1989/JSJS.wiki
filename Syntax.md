Syntax
===

### Variables
```
let age : num = 10;
let name : string = "foobar";
let ishappy? : bool = false;
```

### Operators
```
## globals
==, !=, >=, <=, >, <

## num
+ , - , / , * , %, 

## string
^ (concat)

## bool
&&, ||, !, 
```

### Lists
```
val friends : list string = ["foo" "bar" "baz"];
val nums : list num = [1 2 3 4];
val lists_of_friends : list list string = [["foo"] ["bar"] ["baz"]];
```

### Map
```
val passwords : string -> num = {
 "foo" : 1245,
 "bar" : 5567,
 "baz" : 5533
};

val students : string -> string -> num = {
  "foo": { "marks": 97 },
  "bar": { "marks": 23 },
  "baz": { "marks": 47 },
}
```

### Control-flow
```
val x = if (x % 2 == 0) then {true;} else {false;}
```

### Function
```
# simple expression
def square (x: num) : num = x * x;

# function multi-line
def cube (x: num): num = {
  val sq = square(x);
  x * sq;
}
```

- types

- data structures
 - list t
 - map(str/number/boolean -> t)
 - array maybe later
- functional programming concepts 
 - functions as first class variables
 - everything is a value: immutability
 - immutable data structures using deep clone
 - map reduce filer and more with syntactic sugar
- control flow
- expression oriented 
- no loops only recursion