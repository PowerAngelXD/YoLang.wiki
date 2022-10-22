[Back to Contents](content.md)

In this chapter, you will learn how variables and constants are declared and used in Yolang

# Variables

In general, variables or constants are declared (and possibly initialized) in Yolang in the following way.

> To declare a constant, replace `var` with `const` in the statement

```go
var c: string;
var b = "world";
var a: string = "hello";
```

## Three types of declarations

In the first line, the variable is not initialized, but the type of the variable is specified, and yovm will initialize the identifier with the initial value of that type

In the second line, the variable is initialized, but the type of the variable is not specified. yovm then performs automatic type derivation for the value to the right of the equal sign (rvalue, i.e., the right value) to derive the type that the identifier should get and initialize it

The third line, which initializes the variable and specifies the variable type, is the clearest way to let people know what you are doing (the first two are of course also very easy to write, but may not be as readable as this)

> __Note__ 
> 1. If you use the third method of declaration, then your right value type must be the same as the type you specify, otherwise Yolang will generate an error when parsing the line
> 2. If you declare a variable that already exists, yovm will also report an error at runtime (duplicate identifiers are not allowed)

Let's now look at another way of initialization, which belongs to the first one, but is meaningless: the

```go
var n;
```

This line will run, but it is meaningless, because it initializes a variable of type ``null'' by default.

and in Yolang, the default type of the default unmodified variable declaration is ``static``. In this mode, the right value when performing the assignment operation cannot be different from the declared type, otherwise an error will be reported (we will explain this in detail in chapter 3).

And because of this mechanism, the type of the variable will always be `null`, and you will get an error if you assign any type of value to the variable (except `null`, but the only way to express a value of type `null` is `null` itself)

## Variable manipulation

For variables, the value of a variable can be changed as follows

```go
var test: string = "hello world";
test = "this is a test";
```

You only need to use the assignment operator: `=` to perform the assignment, but be aware of the `static` problem we mentioned above

In Yolang, variables can also be cleared from the current scope (we will explain the scope in Chapter 4).

This is written as follows

```go
var will_be_deleted = "help!!!!" ;
delete will_be_deleted;
```

As you can see, the variable is doing its best to save itself, but it still can't escape the fact that it was deleted `(;´д｀)`

As you can see from the above example, this operation is irreversible, but of course you are deleting an identifier that already exists, if it is a non-existent identifier, yovm will give you an error at runtime `\\(￣￣￣*\\\))`


# Constants

For constants, such an operation is illegal

```go
const a: integer = 12;
a = 45; 
```

because the value of a constant cannot be changed

In addition, constants cannot be modified by the ``dynamic`` or ``static`` modifiers, as in the following example, which Yolang reports as an error at the beginning of parsing.

```go
dynamic const b: integer = 927;
static const c: string = "im";
```

We'll explain the reasons in detail in Chapter 3
Although constants cannot be reassigned, they can still be deleted, as in the following example.

```go
const s: string = "hello world!";
delete s;
```
The above code works, and after execution, the identifier `s` will cease to exist along with the value it is bound to