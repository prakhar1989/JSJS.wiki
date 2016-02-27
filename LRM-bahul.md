#Lexical Conventions

##Comments

Only single-line comments are allowed in JSJS. Anything followed by `//` on the line will be considered as a comment and will be ignored by the compiler.

*Grammar*:
```ocaml
rule token =
    parse
    | "//"                      { comment lexbuf; }

and comment =
    parse
    | '\n'                      { token lexbuf }
    | _                         { comment lexbuf }
```

*Example*:
```scala
// This is a comment

......... // This is a comment too
```
##Identifiers

Identifiers are sequences of characters used for naming JSJS entities. All identifiers cannot have the same spelling (character sequence) as a JSJS keyword, JS keyword, or a boolean literals, or a compile-time error occurs. Lowercase letters and uppercase letter are distinct, such as `isEmpty?` and `isempty?` are two different identifiers.

###Value and Function Identifiers
Valid identifier characters for values and functions include ASCII letters, decimal digits, underscore character and the '?' character. The first character must be a small case alphabetic character. The '?' character can only be used as the last character of the identifier.  

*Regular Expression*:
```ocaml
id = ['a'-'z'] ['a'-'z' 'A'-'Z' '0'-'9' '_']* ['?']?
```

*Example*:
```scala
// Valid Identifiers for values and functions
x
age
totalAmount
total_amount
isEmpty?
person1

// Invalid Identifiers for values and functions
X
1person
isEmpt?y
&name
Person
```

###Module Identifiers

Valid identifier characters for modules include only ASCII letters. The first character must be an upper case alphabetic character. 

*Regular Expression*:
```ocaml
module = ['A'-'Z'] ['a'-'z' 'A'-'Z']+
```

*Example*:
```scala
// Valid Identifiers for modules
List
StringMap
HashSet

// Invalid Identifiers for modules
stringMap
hash_set
&list
```

##Keywords

Keywords are special identifiers reserved for use as part of the programming language itself. You cannot use
them for any other purpose. JSJS recognizes the following keywords:

```ocaml
val, if, then, else, num, bool, string, unit, true, false, list
```

##Separators

A separator separates tokens. Separators themselves are simply single-character tokens. 

|Character|Token|
|---------|-----|
| `'('` | `{ LPAREN }`|
| `')'` | `{ RPAREN }`|
| `'{'` | `{ LBRACE }`|
| `'}'` | `{ RBRACE }`|
| `'['` | `{ LSQUARE }`|
| `']'` | `{ RSQUARE }`|
| `';'` | `{ SEMICOLON }`|
| `','` | `{ COMMA }`|
| `'.'` | `{ DOT }`|

##Literals

A literal is a source code representation of a value of a primitive type or a composite type.

### Number Literals

A number literal has the following parts: a whole-number part, an optional decimal point (represented by an ASCII period character), and a following fraction part. The whole number and fraction parts are defined by a single digit 0 or one digit from 1-9 followed by more ASCII digits from 0 to 9.

*Regular Expression*:  
```ocaml
number = digit+ '.'? digit*
```

*Example*:
```scala
// Valid number literals
4
4.5
0.0002
42.

// Invalid number literals
.7
1e+3
```

### Boolean Literals

The boolean type has two values, represented by the boolean literals true and false, formed from ASCII
letters.

`bool = "true" | "false"`

### String Literals

A string literal is represented as a sequence of zero or more ASCII characters enclosed in two double quotes. The following characters are represented with an escape sequence, which consists of a backslash and another character:

- "\\" - backslash
- "\"" - double-quote
- "\n" - new line
- "\r" - carriage return
- "\t" - tab character

*Regular Expression*:
```ocaml
string = ([' '-'!' '#'-'[' ']'-'~'] | '\\' ['\\' '"' 'n' 'r' 't'])*
```

### List Literals

A list literal is represented by comma separated expressions that evaluate to literals of the same type enclosed within square brackets.

*Grammar*: 
```ocaml
| LSQUARE actuals_opt RSQUARE              { ListLit($2) }

actuals_opt:
    | opts = separated_list(COMMA, expr)       { opts }
```

*Example*:
```scala
// Literal for a list of numbers
[1,2,3,4,5,6]

// Literal for a list of strings
["jsjs", "is", "awesome", "!!"]

// Literal for a list of bools
[1 == 1, 2 == 3, 5 <= 4, !true]
```

### Map Literals

A map literal is represented by comma separated key-value pairs that are enclosed within curly braces. A key can only be expressions of number, string or a bool type, while values can be expressions of any type. A key-value pair is written as `<key> : <value>`.

*Grammar*:
```ocaml
 | LBRACE kv_pairs RBRACE                      { MapLit($2) }

kv_pairs:
    | kv = separated_list(COMMA, kv_pair)      { kv }

kv_pair:
    | expr COLON expr                          { $1, $3 }
```

*Example*:
```scala
// A map literal with key as a number and value a string.
{ 1: "One", 2: "Two", 3: "Three", 4: "Four" }

// A map literal with key as a number and value as a list of strings.
{ 1: ["One", "Uno"], 2: ["Two", "Dos"], 3: ["Three", "Tres"] }
```

##Operators

The following operators are reserved lexical elements in the language. See the expression and operators
section for more detail on their defined behavior

|Character|Token|
|---------|-----|
| `'+'` | `{ PLUS }`|
| `'-'` | `{ MINUS }`|
| `'*'` | `{ MULTIPLY }`|
| `'/'` | `{ DIVIDE }`|
| `'%'` | `{ MODULUS }`|
| `'^'` | `{ CARET }`|
| `'<'` | `{ LT }`|
| `'<='` | `{ LTE }`|
| `'>'` | `{ GT }`|
| `'>='` | `{ GTE }`|
| `'=='` | `{ EQUALS }`|
| `'='` | `{ ASSIGN }`|
| `'!'` | `{ NOT }`|
| `'&&'` | `{ AND }`|
| `'||'` | `{ OR }`|