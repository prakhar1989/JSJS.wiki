##Lexical Conventions

###Identifiers

Identifiers are sequences of characters used for naming values and functions. Valid identifier characters include ASCII letters, decimal digits, underscore character and the '?' character. The first character must be a small case alphabetic character. The '?' character can only be used as the last character of the identifier.  
An identifier cannot have the same spelling (character sequence) as a JSJS keyword, JS keyword, or a boolean literals, or a compile-time error occurs. Lowercase letters and uppercase letter are distinct, such that `isEmpty?` and `isempty?` are two different identifiers.

`ID = ['a'-'z'] ['a'-'z' 'A'-'Z' '0'-'9' '_']* ['?']?`

###Keywords

Keywords are special identifiers reserved for use as part of the programming language itself. You cannot use
them for any other purpose. JSJS recognizes the following keywords:

`val, if, then, else, num, bool, string, unit, true, false, list`

### 
