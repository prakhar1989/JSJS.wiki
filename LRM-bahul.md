##Lexical Conventions

###Identifiers

Identifiers are sequences of characters used for naming values and functions. Valid identifier characters include ASCII letters, decimal digits, underscore character and the '?' character. The first character must be a small case alphabetic character. The '?' character can only be placed as the last character of the identifier.  
asas
An identifier cannot have the same smelling (character sequence) as a JSJS keyword, JS keyword, or a boolean literal, or a compile-time error occurs. Lowercase letters and uppercase letter are distinct, such that `isEmpty?` and `isempty?` are two different identifiers.

`ID = ['a'-'z'] ['a'-'z' 'A'-'Z' '0'-'9' '_']* ['?']?`