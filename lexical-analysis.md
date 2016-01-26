#Notes

###Function
- Classify program sub-strings (lexemes) to according to their role (token class)
- Communicate the tokens to the parser


###Token Class
- <b>Identifier</b>: string of letters or digits, starting with a letter
- <b>Integer</b>: a non-empty sequence of digits
- <b>Keyword</b>: "else" or "if" or "begin" or...
- <b>White space</b>: a non-empty sequence of blanks, newlines, and tabs

###Regular Language
- <b>Empty String</b>: Epsilon
- <b>Single character strings</b>: 'a', 'b', 'c'....
- <b>Union</b>: A + B
- <b>Concatenate</b>: AB
- <b>Iteration</b>: A*

###Regular Expression
- <b>Integer</b>: 
 - digit = '0'+'1'+'2'...'9'
 - digits = digit.digit* or digit+ (has to have at least 1 digit)
- <b>Identifier</b>:
 - letter = [a-zA-Z] 
 - identifier = letter.(digit + letter)*
- <b>Whitespace</b>: ' '+'\n'+'\t'

###Additional Tips
- sometimes look ahead required