# Basics of Langt

Langt, much like `C`, is a strongly typed language. This means that all variables, functions, and expressions are typed at compile time and produce errors if they cannot be. Unlike `C` though, Langt provides tools to make typing easier, like type inference, simple structure definitions, and function overloading. 

Let us examine a simple "Hello World" program in order to grasp how Langt functions:
```julia
extern printf(text *int8 ...) none

let main() none
{
     printf("Hello World!")
}
```

