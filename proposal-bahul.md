## Lexical Conventions

### Reserved Keywords

| Name | Function | 
|---------|-----------|


### Data Types

Data Types| Example | Declaration |
----------| --------| ----------- |
num | 42, -42, 4.2, -0.00042 | ``` val a : num = 42; ```
bool | true, false| ``` val isAwesome? : bool = true;```
string | "jsjs", "is", "the", "best", "!!!" | ``` val name : string = "jsjs";```
unit | () | :x: |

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
| Logical OR | `a \|\| b` | bool |
| Logical NOT | `!a` | bool |
| Concat | `a ^ b` | string | 

### Data Structures

#### List 

Operation <br> Name | Syntax | Description
--------- | ------ | -----------
Declaration | ```val names : list string = ["foo", "bar", "baz"];``` <br> ```val nums : list num = [1, 2, 3, 4];``` <br> ``` val friends_list : list list string = [["foo"], ["bar"], ["baz"]]; ``` | ... |
Head | ```val head : string = List.hd([1, 2, 3, 4, 5, 6])``` | Returns the first element of the list | 
Tail | ```val tail : string = List.tl([1, 2, 3, 4, 5, 6])``` | Returns the list without the head of the list |
Length | ```val length : num = List.length([1, 2, 3, 4, 5, 6])``` | Returns the length of the list |

#### Map
Operation | Syntax | Description
--------- | ------ | -----------

#### Reserved Keywords

jsjs has a set of reserved keywords, which cannot be used as identifiers. Superscript
also comes with built­-in functions which generate specific Javascript code when invoked. It also
has a standard library, written in jsjs, which is automatically imported (concatenated into
the beginning of any user ­defined code).

