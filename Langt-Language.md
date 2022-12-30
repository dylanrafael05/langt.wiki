# Simple Beginnings

> Note: this page relies heavily on the reader knowing the basics of `C`, and will also be updated frequently as items on the *roadmap* are completed. Beware! 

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

# external function (... refers to c-like varargs)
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
> Integer division operations will also likely be given their own operator, `//`, meaning that `int32/int32` would return `real32`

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

# Control Flow

Langt supports two control flow statements, `if/else`, and `while`. Unlike in `C`, Langt does not require that these statements wrap their conditional arguments in parentheses:

```julia
extern printf(text *int8 ...) none
extern scanf(text *int8 ...) none

let main() none
{
    let x = 0

    printf("Enter a number: ")
    scanf("%d", &x)

    if x < 0 
    {
        printf("That's negative!")
    }
    else if x < 10
    {
        printf("That number has one digit!")
    }
    else
    {
        printf("That's a cool number!")
    }
}
```

> Note: `break` and `continue` will be added soon to while loops.

# All about functions

Functions in langt can return values. The behaviour of this is identical to that of `C`, and as such will not be discussed here.
What is present in langt that isn't in `C` though is the ability to overload functions with differing signatures:
```julia
# Note: this form of expression body syntax is upcoming! If using the current compiler, use '=' instead
let add(x int32, y int32) int32 => x + y
let add(x int64, y int64) int64 => x + y
```

You cannot overload a function with a signature that is identical or differs only in return type:
```julia
let add(x int32, y int32) int32 => x + y
let add(x int32, y int32) int64 => x + y # error! Duplicate overload of 'add' with parameters 'int32', 'int32'
```

Which overload is called depends on the types of the arguments provided.

# Structure Types, Alias Types, and Casting

Langt's typing system is comparable with that of `C`, and is only growing! Langt currently supports `C`-like structures, alias types, and modernized casting between compatible types:

```julia
# Simple struct declaration (no annoying typedefs!)
struct PointI64
{
    x int64, # fields provided as though they were arguments to a function
    y int64
}

# Structs can be used anywhere a normal type can
let print(p Point) none
{
    # Field accesses using '.'
    printf("{%d, %d}", p.x, p.y)
}

# Struct construction as easy as a function call!
let newpoint(x int64, y int64) Point 
{
    return Point {x, y}
}

# Alias types are thin wrappers around a given type
alias guid = int32

let test() none
{
    # To create an instance of an alias type, use the 'as' casting keyword!
    let my_guid = 0 as guid # type guid is distinct from int32!
    
    # This same syntax is also used to demote integers and convert from floating point to integer
    let my_int = 0.1 as int32
}

# Alias types cannot be implicitly converted to their base type:
let print_guid (g guid)  {printf("%d", g as int32)}
let print_int32(i int32) {printf("%d", i)}

print_guid (0)         # error! Cannot implictly convert from int32 to guid (an explicit conversion exists)
print_int32(0 as guid) # error! Cannot implictly convert from guid to int32 (an explicit conversion exists)
```

> Note: syntax changes inbound soon!

# Namespaces and `using`

Code organization is annoying in `C`. Name clashes are inevitable unless you prefix your functions with tedious-to-type names like `LLVM_` or `GL_` or `olive_c_`. Langt borrows from `C#` in order to make this easier by means of namespaces:

```julia
# Point.lgt
namespace mycode
struct Point {x int64, y int64}

# Main.lgt
using mycode
let print_p(p Point) none # . . .
```

Splitting code into namespaces implicitly gets rid of that pesky prefix, while allowing coders to disambiguate with explicit mention of it if necessary:
```julia
let p mycode.Point = # . . .
# is equivalent to (assuming mycode is imported with 'using mycode')
let p Point = # . . .
```

Langt even allows nested namespaces for better clarity:
```julia
namespace sys.internal
# . . . internal stuff you shouldn't see here
```

> Note: namespace accesses will soon be changed to use `::` both for sake of ease in compiling and sake of clarity when programming.