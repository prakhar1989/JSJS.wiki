## Literals
| JS | JSJS |
|----|------|
| 3 | 3 |
| 3.1415 | 3.1415 |
| "Hello World!" | "Hello World!" |
| 'Hello world!' | Cannot use single quotes for strings |
| true | true |
| [1,2,3] | [1,2,3]|
| { "foo" : "1", "bar" : "2" } | { "foo" : "1", "bar" : "2" } |

## Functions
| JS | JSJS |
|----|------|
| function(x,y) { return x + y; } | def a (x : num , y : num) : num { return x + y; } |
| function(x,y) { return x + y; } | /\\(x,y) => x+y; |
| List.map(function(x) { return x*x; }, [1, 2, 3, 4]); | List.map(( /\\(x) => x * x ), [1, 2, 3, 4]); | 
| Math.max(3, 4) | Math.max(3, 4) |

## Control Flow
| JS | JSJS |
|----|------|
| if(x > y) { return x; } | NA |
| if(x > y) { return x; } else { return y; } | if(x > y) then { return x; } else { return y; } |