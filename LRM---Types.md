Introduction
===

JSJS is a strongly typed language for the web. Taking inspiration from languages such as OCaml, Scala and TypeScript, JSJS aims to be a pragmatic and a powerful language that can be used to build real-world applications. Since JSJS compiles down to Javascript, it can run both in the browser and on the server (Node.js). While designing the syntax and semantics of the language our goal has been the following - 

- Minimal number of keywords
- Approachable to Javascript users
- Familiar to functional programmers
- Explicit is better than implicit

### Types

Types are at the forefront of JSJS. Every value declaration, functions, and even compound literals need an explicit type definition. This section elaborates more on the different types of data that JSJS supports.

#### Primitive Types
There are four fundamental types or *primitive* types in JSJS.

##### Number
The `num` or the `number` type in JSJS corresponds to the [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures) type in Javascript.

According to the ECMAScript standard, there is only one number type: the double-precision 64-bit binary format IEEE 754 value (number between -(253 -1) and 253 -1). There is no specific type for integers and hence the same type is used to represent floating-point numbers.

##### String
The `string` type in JSJS is used to represent textual data and corresponds to the [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) type in Javascript. It is a set of "elements" of 16-bit unsigned integer values. Each element in the String occupies a position in the String. The first element is at index 0, the next at index 1, and so on. The length of a String is the number of elements in it. 

##### Boolean
The `bool` type in JSJS represents a logical entity and can have two values: `true`, and `false`.

##### Unit
Unit, written `unit`, is a built-in type that has only one value. It is mostly used for functions that causes side effects and have no useful return value.

Unit is also used for interopability with functions in Go that has no return value at all. For example, the JSJS expression below would have the type `string -> unit` in JSJS. 
```scala
val nothing = /\(x: string): unit => print(x)
```
The literal `unit` has the type `unit`.

#### Composite Types
There are two primary composite types in JSJS

##### Lists
Like other functional programming languages, Lists are the fundamental data structures in JSJS. They serve as the primary basis of storing more than one related values together. The type signature of a list is `list T` where `T` is one of the other types - either primitive or composite. Here are a few examples of defining list types -
- `list num`
- `list string`
- `list list bool`

#### Generic Types

#### Function Types
