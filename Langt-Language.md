# Simple Beginnings

> Note: this page relies heavily on the reader knowing the basics of `C`. Beware!

Langt, much like `C`, is a strongly typed language. This means that all variables, functions, and expressions are typed at compile time and produce errors if they cannot be. Unlike `C` though, Langt provides tools to make typing easier, like type inference, simple structure definitions, and function overloading. 

Let us examine a simple "Hello World" program in order to grasp how Langt functions:
```julia
extern printf(text *int8 ...) none

let main() none
{
     printf("Hello World!")
}
```

First, we explicitly import C's `printf`. Until proper library support can be implemented, many of the input and output operations in Langt will be performed through `extern` functions.

Next, we define our main function, and call the printf function. Note that there is no semicolon after the call to printf. Unlike `C`, Langt has no semicolon terminators for statements. Statements are implicitly terminated by line breaks, much like in `python`. This does not mean, however, that you cannot place line breaks inside statements, as there are circumstances (like directly following an opening parenthesis or comma), wherein line breaks are permitted because it is clear that the statement does not end.

It is important to know what the exact syntax for a function declaration is before continuing. Function declarations may only occur at the top level of a program, and are of the form:
```julia
# Langt function
let name(argname argtype) rettype {}

# external function
extern name(argname argtype [...]) rettype
```

These two syntaxes appear above, with types including `none` and `*int8`. These types lead us to the basic types offered by langt:
|Langt Type|Equivalent C type|
|:-:|:-:|
|`none`|`void`|
|`int8`|`char`|
|`int16`|`int16_t`|
|`int32`|`int32_t`|
|`int64`|`int64_t`|
|`real32`|`float`|
|`real64`|`double`|
|`bool`|`bool`|
|`*type`|`type*`|

This means that importing, for instance, `malloc` would look like this:
```julia
extern malloc(size int64) *none
```

> Note: in the future, `*none` will be disallowed in favor of a clearer `raw_ptr` type or similar.

# Literals

You very likely recognized the string literal in the above example. Langt features various literals, each of which has a 'natural' and 'raw' type. The 'natural' type of a literal is the type which is used if type inference occurs (see next section), while the 'raw' type is the type which will be used in all other circumstances. The literals currently supported by langt are:
|Literal|Natural Type|Raw Type|
|-|:-:|:-:|
|integer literal|`int32`|The builtin integer type of minimum size which can store the literal's value|
|floating point literal|`float32`|`float32`|
|`true` or `false`|`bool`|`bool`|
|string literal|`*int8`|`*int8`|

> Note: in the future, floating point literals will likely be able to specify which type they target. 
> The string literal will also likely change to have a natural and raw type corresponding to a standard string type once the standard library is implemented.

# Operators

Much like `C`, Langt uses operators to perform arithmetic, comparison, and logic. These include:
|Operator|C Equivalent|Meaning|
|:-:|:-:|-|
|`+`|`+`|Addition|
|`-`|`-`|Unary negation or subtraction|
|`*`|`*`|Multiplication|
|`/`|`/`|Divison (integer and otherwise)|
|`%`|`%`|Modulus|
|`==`|`==`|Equality|
|`!=`|`!=`|Inequality|
|`>`|`>`|Greater than|
|`>=`|`>=`|Greater than or equal to|
|`<`|`<`|Less than|
|`<=`|`<=`|Less than or equal to|
|`and`|`&&`|Logical and|
|`or`|`\|\|`|Logical or|
|`not`|`!`|Logical not|
|`&`|`&`|Unary address of|

> Note: logical operators currently do not short circuit. This will be added at a later time.
> More operators (especially bitwise and pointer dereference) will be added also at a later time.

# Basic Variable Manipulation

This is all find and dandy, but so far we can only print a string. We need something mutable. Enter variables.
Much like in many other strongly typed languages, variables must be defined with a type. In langt though, this type may be elided. The general syntax for a variable definition looks like this:

```julia
# typed definition
let varname type = something

# implicitly typed definition
let varname = something
```

In order to facilitate faster programming, certain types can be converted implicitly to others. These include integer types to floating point types, as well as integer promotions. This means that the code . . . 
```julia
let zero real64 = 0
```
. . . is allowed despite `0` having a natural type of `int32`.

Variables can be mutated, like in `C`:

```julia
let x = 0   # x is int32
x = 1
```

# 