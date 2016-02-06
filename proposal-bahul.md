## Lexical Conventions

### Reserved Keywords

| Name | Function | 
|---------|-----------|


### Primitive Data Types

Data Types| Example | Declaration |
----------| --------| ----------- |
num | `42, -42, 4.2, -0.00042` | ``` val a : num = 42; ```
bool | `true, false` | ``` val isAwesome? : bool = true;```
string | `"jsjs", "is", "the", "best", "!!!\n"` | ``` val name : string = "jsjs";```
unit | `unit` | ```val dontcare : unit = println("Hello World!!!") |

### Operators 

| Operator Name | Syntax | Applicable Data Types|
|--------------|--------|----------------------|
| Assignment | `a = b` | num, bool, string |
| Integer Arithmetic | `a + b, a - b, a * b, a / b` | num |
| Modulo | `a % b` | num |
| Equal to | `a == b` | num, bool, string |
| Not Equal to | `a != b` | num, bool, string |
| Comparison | `a <= b, a < b, a >= b, a > b` | num, bool, string | 
| Logical AND | `a && b`  | bool |
| Logical OR | `a || b` | bool |
| Logical NOT | `!a` | bool |
| Concat | `a ^ b` | string | 

### Non-Primitive Data Types

#### List 

##### List Type Declaration
- The **list** keyword is used to declare a list
- The type of a variable containing a list is written as: `list : <type of the element of the list>`

##### List Declaration
```scala
// List of strings
val names : list string = ["foo", "bar", "baz"];

// List of nums
val nums : list num = [1, 2, 3, 4];

// List of lists of string
val friends_list : list list string = [["foo"], ["bar"], ["baz"]];
```

##### List Functions
```scala
// Returns the first element of the list
val head : num = List.hd([1, 2, 3, 4, 5, 6])

// Returns the list without the head of the list
val tail : list num = List.tl([1, 2, 3, 4, 5, 6])

// Returns the length of the list
val length : num = List.length([1, 2, 3, 4, 5, 6])
```
#### Map

##### Map Type Declaration
- The **<>** construct is used to declare a map
- The type of a variable containing a list is written as: `*variable name* : list *type of the element of the list*`


#####Map Declaration
```scala
// creates a map with key of string type and value of num type.
val passwords : <string: num> = {
 "foo" : 1245,
 "bar" : 5567,
 "baz" : 5533
};

// creates a map of key string type and value being another map 
// that has key of string type and value of num type.
val students : <string: <string: num>> = {
  "foo": { "marks": 97 },
  "bar": { "marks": 23 },
  "baz": { "marks": 47 },
};
```

#####Map Functions
```scala
// Returns value associated with key = "foo" in map named passwords
val foo = Map.get(passwords, "foo");

// Sets the value of field "foo" as 12345 in map named passwords
val foo = Map.set(passwords, "foo", 12345); 
```

#### Reserved Keywords

jsjs has a set of reserved keywords, which cannot be used as identifiers. Superscript
also comes with built­-in functions which generate specific Javascript code when invoked. It also
has a standard library, written in jsjs, which is automatically imported (concatenated into
the beginning of any user ­defined code).

