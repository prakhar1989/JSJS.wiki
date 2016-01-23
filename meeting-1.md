Date: 22nd Jan 2016

#Ideas and features for the language
- functional prog
- compile to javascript
- type inference: pubCrawl page 10
- style guide
- standard library functions
- additional libraries eg. d3
- require/import type
- lazy evaluation
- dead code elimination
- unused imports 
- immutability

#General Tips:

###Decision Points
- decide platform, tools etc. common to everyone

######Tokenizer
- is white space significant
- how are string literals and comments delimited

######Lexical Analyzer
- what characters are allowed in variable names
- are there any reserved words
- how to write a decimal literal

######Parser
- What are allowable arguments to a function
- How to apply function to a value
- precedence of different operators

###AST
- Type checking
- Syntax Highlighting
- Optimization
- Linting
- Checkstyle
- Code Completion
- Auto Refactoring
- minification



#1. TED
- Web crawling/scraping language
- Given: web link, pattern and procedures, it finds patterns in the web page given by the link and addresses the procedures associated with it
- Compiles to java and saved as .tedp
- compiles from source file or directly from terminal
- Syntax
  - Comments
  - Operators
  - Primitives
  - Data Structures
  - Flow Contols
    - if else
    - for
    - while
  - Functions
  - Built in functions
    - select
    - attr
    - print
    - head
    - tail
    - range
    - concat
    - append
    - get 
    - close
  - Global Variables

```
//This program would collect the title of the www.nytimes.com website.
//This is how global variables are essentially will be created.
//Page $PAGE=get("www.nytimes.com");
//list $ELMS=wlf.select("a.spf-link")
//print every title to stdout

echo "http://www.nytimes.com" | tedtitle {
  for (Element element in $ELMS){
    print(stdout, "%s", element.attr("text"))
  }
}
```

#2. pubCrawl
- syntactically imperative by functions are side effect free
- distributed (optional) using slaves
- list operations
- first class functions 
- type inference (statically typed and type inferred) using Hindley Milner
- sequence of staements 
- "download" -> downloads the contents of a webpage into a string.
- List utility functions
