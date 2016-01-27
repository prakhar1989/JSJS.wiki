Syntax
===


### Variables
```
let age : num = 10;
let name : string = "foobar";
let ishappy? : bool = false;
```

### Lists
```
let friends : list string = ["foo" "bar" "baz"];
let nums : list num = [1 2 3 4];
let lists_of_friends : list list string = [["foo"] ["bar"] ["baz"]];
```

### Map
```
let passwords : string -> num = {
 "foo" : 1245,
 "bar" : 5567,
 "baz" : 5533
};

let students : string -> string -> num = {
  "foo": { "marks": 97 },
  "bar": { "marks": 23 },
  "baz": { "marks": 47 },
}
```

### Function
```
let square (x: num) : num = x * x
let map (f: num => num) (xs: num list) : (num list) = 
  match xs with
  | [] -> []
  | x :: xs -> (f x) :: map f xs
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