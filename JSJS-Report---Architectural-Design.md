## Architectural Design

The JSJS compiler runs an input program through the following major components one after the other.

- **Scanner**
- **Parser**
- **Type Inference and Semantic Checking**
- **Code Generation**

All these components are implemented purely in OCaml. The entry point to the JSJS compiler is `driver.ml`, which reads input from a file and invokes the above components in order.  
The scanner (`scanner.mll`) tokenizes the input, and the parser (`parser.mly`) checks for it syntax errors. If there are no syntax errors, the parser emits an Abstract Syntax Tree (AST) structure, using types defined in `ast.mli`. The AST is then type inferred and semantically checked in `typecheck.ml`. If there are no semantic errors in the program, the inferred AST is passed to code generation (`codegen.ml`), which converts it to Javascript code expression by expression.  

### Scanner:
The scanner takes the raw program file as input, and outputs the tokens present in the program. These include variable identifiers, keywords operators, literals and important symbols. It also removes any additional white spaces and ignores user comments. The scanner gives an error if any unrecognized symbols or incorrect patterns are used in the program.

### Parser:
The parser takes the tokenized program from the scanner and matches it token by token against the grammar defined. If there is any mismatch, the parser raises a syntax error and causes the compiler to exit. If there are no syntax errors, the parser emits an Abstract Syntax Tree for the program. In JSJS, a program is a list of expressions. The types that compose the Abstract Syntax Tree are all defined in `ast.mli`. This AST structure is then passed ahead for semantic analysis.

### Type Inference and Semantic Checking:
The semantic analyzer is the most sophisticated component of the JSJS compiler. The code is implemented in `typecheck.ml`. It takes an AST and executes the following semantic checks on it:
- checks if values are not redefined in the current scope.
- checks if Javascript or JSJS keywords are redefined in the code.
- checks if correct module names and member expressions are referenced in code.
- runs Hindley - Milner Type Inference (Algorithm W) on the AST, to concretely infer types and enforce semantic constraints.

### Hindley - Milner Type Inference
Hindley - Milner Type Inference or Algorithm W is an algorithm which has the ability to deduce the type of a given program AST without the need of any annotations or information provided by the programmer about the types involved.  
The type inference algorithm we have implemented for JSJS infers all types in the AST with the following 4 steps:
- **Annotate**  
In this step, we either annotate each expression and sub-expression in the AST with any type annotations that the programmer provides, or with a new placeholder type to be unified or resolved later.

- **Collect**  
In this step, we enforce all the semantic constraints associated with each type. Each sub-expression within an expression also has to be collected recursively. We impose constraints on the enclosing type first as at any point, it gives the most information about what type its subexpression could possibly have. An example of collect is if we get the AST for the expression `x + y`, we need to enforce that the result of the this operation is of type `num` and the operands `x` and `y` are of type `num`. Constraints are always applied from outwards in.  
If we have 3 placeholder types `C`, `B` and `A` associated with `x + y`, `x` and `y` respectively, then we get constraints in collect of the form `[(A, num), (B, num), (C, num)]`. We do this because the substitution and unification algorithm work from right to left.

Once we have the constraints ready, we pass these list of constraints to the Type Unification Algorithm, which comprises of 2 steps, substitute and unify.

- **Substitute**
In this step we take a substitution rule that tells us to replace all occurrences of type placeholder x with u, in t. We are required to apply this substitution to t recursively, so if t is a composite type that contains multiple occurrences of x then at every position of x, a u is to be substituted. We apply the substitutions at the list of 

- **Unify**





### Codegen: 



